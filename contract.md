# Data Pipeline Family Contract — Diagnosis CSV Schema

本檔是 `data-cleansing-advisor` 產出、`data-cleansing-executor` 消化的診斷 CSV **single source of truth**。advisor 與 executor 的個別 reference 文件都引用本檔,不可各自定義 schema。

---

## 版本

- v1.0(2026-05-15):首版。把 advisor 端中文短語與 executor 端 enum 動作名合流為「6 欄 + evidence JSON」設計。

---

## Schema 總覽

固定 6 欄,順序固定:

| # | 欄位 | 型別 | 必填 | 寫入端 | 讀取端 |
|---|---|---|---|---|---|
| 1 | `row_id` | int | ✅ | advisor | executor + 報告 |
| 2 | `field` | string | ✅ | advisor | executor + 報告 |
| 3 | `issue_type` | enum(3) | ✅ | advisor | executor + 報告 |
| 4 | `severity` | enum(4) | ✅ | advisor | executor + 報告 |
| 5 | `suggested_action` | enum(8) | ✅ | advisor | **executor 唯一機器讀欄** |
| 6 | `evidence` | JSON string | ✅ | advisor | **報告專用,executor 不解析** |

**核心設計**:executor 只讀 1-5 欄做 sanity 掃描與執行;evidence 整欄當 opaque blob,人讀資訊(中文短語、subtype 細類、原始數值)全部塞 JSON 進去。這樣 executor 的 enum sanity 紀律不被破壞,advisor 的人讀體裁也不丟失。

---

## 欄位定義

### `row_id` (int, 必填)

- 從 0 起算(CSV 第一筆資料 = row 0)
- header 不算 row
- row level 問題(整 row 重複、缺整 row)填**主 row** 的 id,相關 row 在 evidence.raw 寫
- 跨多 row 的問題(例如「整欄稀疏」):寫該欄第一個出問題的 row id,evidence.raw 註明「整欄問題」

### `field` (string, 必填)

- 用原 CSV header 的欄名(保留大小寫、空格、特殊字元)
- row level 問題(重複 row、缺整 row)寫 `<ROW>`
- 整欄問題(稀疏、整欄型別不一致)寫該欄名,row_id 用第一個案例

**注意**:本欄名稱在 v1.0 前的 advisor 舊版叫 `column_name`,現一律改為 `field`,與 executor 對齊。

### `issue_type` (enum, 必填)

三大類,**一筆只標一個**。同一格資料同時是 missing 和 error,寫兩筆:

| 值 | 對應維度 | 對應 evidence.subtype 候選值 |
|---|---|---|
| `missing` | 維度 2(缺漏) | `null` / `sparse_column` / `missing_row` |
| `similar` | 維度 3(相似) | `duplicate` / `near_duplicate` / `case_variant` / `whitespace_variant` |
| `error` | 維度 4(錯誤) | `type_mismatch` / `out_of_range` / `format` / `inconsistent` |

advisor 必須在 evidence.subtype 寫細類;executor **不消化 subtype**,只用主類。

### `severity` (enum, 必填)

| 值 | 語義 | executor 行為 |
|---|---|---|
| `high` | 必須處理,影響資料可信度核心 | 全執行模式 / high-only 模式都會跑 |
| `medium` | 應該處理,影響部分下游 | 全執行模式跑,high-only 跳過 |
| `low` | 可選處理,影響邊緣 | 全執行模式跑,high-only 跳過 |
| `needs_human` | 需人工判讀,executor 不執行 | 永遠跳過,只列在報告 |

判準細節見 `data-cleansing-advisor/references/diagnostic-rules.md`。

### `suggested_action` (enum, 必填)

**只允許以下 8 個值**。executor sanity 掃描遇到未列值即拒絕執行。

| 值 | 可逆性 | 語義摘要 |
|---|---|---|
| `delete_row` | ⚠️ 不可逆 | 刪除整列 |
| `fill_null` | ✅ 可逆 | 填補空值 |
| `dedup` | ⚠️ 不可逆 | 去除重複 |
| `cast_type` | ✅/⚠️ | 型別轉換(int↔str 含 leading zero、float→int、str→datetime 不可逆) |
| `trim_str` | ✅ 可逆 | 去除字串前後空白 |
| `normalize_case` | ✅ 可逆 | 大小寫標準化 |
| `replace_value` | ✅/⚠️ | 值替換(影響 ≥ 5% row 視為不可逆) |
| `mark_needs_human` | 🙋 不執行 | 標記人工處理 |

每個動作的執行細節、確認紀律、邊界條件見 `data-cleansing-executor/references/action-vocabulary.md`。

**禁止**:寫 `null` / 空白 / 「無建議」 / 中文短語 / 自然語言。advisor 真的不知道該怎麼建議,該筆改 `mark_needs_human`,或乾脆不要報。

### `evidence` (JSON string, 必填)

JSON 物件,固定 3 個 key:

```json
{
  "subtype": "<細類>",
  "human": "<中文短語,給人讀>",
  "raw": "<事實證據,給多人 review 看>"
}
```

| key | 必填 | 內容 |
|---|---|---|
| `subtype` | ✅ | issue_type 的細類(見 `issue_type` 段對應表) |
| `human` | ✅ | advisor 給人讀的中文短語,例:「合併到 row 42」「砍除(疑似測試資料)」「修正為 2026-04-29(推測月份打錯)」 |
| `raw` | ✅ | 數值/事實證據,例:「空值率 78%」「與 row 42 編輯距離 1」「月份 13 與日 45 越界」 |

**advisor 必須寫齊 3 個 key**(即使 raw 空也要寫 `""`,不可省 key)。

**禁止語義詮釋**:raw 段不寫「這應該是客戶名稱所以該唯一」這種猜測——詮釋是 schema skill 的事。

---

## CSV 編碼規範

advisor 產 CSV 時:

- 用 `csv.QUOTE_ALL` 或 pandas `to_csv(quoting=csv.QUOTE_NONNUMERIC)`
- evidence 內含雙引號要正確跳脫(CSV 標準:雙引號變兩個雙引號)
- encoding 用 UTF-8 with BOM(讓 Excel 能直接開中文 evidence)
- 換行統一 `\n`(避免 Windows `\r\n` 污染 evidence JSON)

executor 讀 CSV 時:

- `pd.read_csv(path, dtype=str)` 全當字串,讀完再依本契約轉型
- evidence 整欄保持字串,**不做 `json.loads`**(executor 沒理由解析 evidence)
- 報告產生器(B/C 交付物產出端)才做 `json.loads(row.evidence)`

---

## 範例

假設原 CSV 有 100 row,發現:

- row 5 的 customer_email 欄是空的
- row 12 的 birth_date 是 "2026-13-45"
- row 23 跟 row 24 完全重複
- row 30 的 customer_name 跟 row 31 編輯距離 1("陳小明" vs "陳曉明")
- 整欄 `optional_note` 空值率 78%

診斷 CSV(QUOTE_ALL,以下為示意排版):

```csv
"row_id","field","issue_type","severity","suggested_action","evidence"
"5","customer_email","missing","high","mark_needs_human","{""subtype"":""null"",""human"":""人工確認後補上(疑似 key 欄)"",""raw"":""依欄名為 email 推斷應必填""}"
"12","birth_date","error","high","cast_type","{""subtype"":""out_of_range"",""human"":""修正為合法日期"",""raw"":""月份 13 與日 45 越界""}"
"23","<ROW>","similar","high","dedup","{""subtype"":""duplicate"",""human"":""合併到 row 24"",""raw"":""整 row 完全相同""}"
"30","customer_name","similar","medium","mark_needs_human","{""subtype"":""near_duplicate"",""human"":""人工確認(可能是同名不同人)"",""raw"":""與 row 31 編輯距離 1(相似度 0.67)""}"
"0","optional_note","missing","low","mark_needs_human","{""subtype"":""sparse_column"",""human"":""保留(推測為 optional 欄位)"",""raw"":""整欄空值率 78%""}"
```

注意:

- row 5 的 email 空值 advisor 標 `mark_needs_human` 而非 `fill_null`,因為不知道填什麼(沒給 fill value 不安全)
- row 23 是整 row 重複,field 寫 `<ROW>`,suggested_action 是 `dedup`(批次動作)
- 整欄稀疏(optional_note)用 `mark_needs_human` 表達「不該自動補,讓人決定」

---

## 檔名與存放

advisor 產出:

- 檔名:`diagnosis-<原檔名 base>-<YYYYMMDD-HHMM>.csv`
- 位置:`/home/claude/diagnosis-<原檔名>-<timestamp>.csv`
- 用 `present_files` 提供下載

executor 接收:

- 主路徑:advisor 直接傳路徑
- 後門路徑:使用者上傳符合本契約的 CSV(executor 走 sanity 掃描)

---

## 違規處理

### advisor 違規

- 寫了中文短語在 `suggested_action` → executor 拒絕(sanity 掃描第 3 條)
- 寫了清單外的動作名 → executor 拒絕
- `field` 寫成 `column_name`(舊欄名)→ executor 拒絕(欄位缺失)
- evidence 寫成自由字串而非 JSON → executor 不會拒絕(opaque blob),但報告端會壞掉
- evidence JSON 缺 key → 報告端產出醜陋(空字串顯示),不會拒絕執行

### executor 違規

- 嘗試解析 evidence 並依 evidence.human 內容變更執行行為 → 違反本契約,executor 不可越界
- 接受清單外的 `suggested_action` → 違反本契約
- 嘗試「猜」未知動作的意圖 → 違反本契約(action-vocabulary G 段已明示)

---

## 演進

新欄位、新動作要加進本契約需要兩個條件:

1. **advisor 端有對應的判準**(不是 executor 自己發明)
2. **明確標明可逆性 / 機器讀 vs 人讀分工**

修本檔需同步修:

- `data-cleansing-advisor/references/output-csv-schema.md`(改成「引用本檔」)
- `data-cleansing-executor/references/action-vocabulary.md`(改成「引用本檔」)
- `data-cleansing-executor/SKILL.md` Step -1 sanity 段

---

## P0 acceptance demo

驗證契約對齊的最小 demo 見 `p0-acceptance-demo.md`。
