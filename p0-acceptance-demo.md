# P0 Acceptance Demo — advisor → executor 契約走得通驗證

本檔證明 v1.0 schema 下,advisor 端產出的診斷 CSV 能成功通過 executor 的 Step -1 sanity 掃描。

**驗證範圍**:文件級別(walk-through),非實跑。

---

## 場景

原 CSV `customers.csv`,有 100 row,advisor 跑完維度 1-4 掃描,發現 5 個問題。

## advisor 產出的 v1.0 診斷 CSV

`diagnosis-customers-20260515-1430.csv`:

```csv
"row_id","field","issue_type","severity","suggested_action","evidence"
"5","customer_email","missing","high","mark_needs_human","{""subtype"":""null"",""human"":""人工確認後補上(疑似 key 欄)"",""raw"":""依欄名為 email 推斷應必填""}"
"12","birth_date","error","high","cast_type","{""subtype"":""out_of_range"",""human"":""修正為合法日期"",""raw"":""月份 13 與日 45 越界""}"
"23","<ROW>","similar","high","dedup","{""subtype"":""duplicate"",""human"":""合併到 row 24"",""raw"":""整 row 完全相同""}"
"30","customer_name","similar","medium","mark_needs_human","{""subtype"":""near_duplicate"",""human"":""人工確認(可能是同名不同人)"",""raw"":""與 row 31 編輯距離 1 相似度 0.67""}"
"0","optional_note","missing","low","mark_needs_human","{""subtype"":""sparse_column"",""human"":""保留(推測為 optional 欄位)"",""raw"":""整欄空值率 78%""}"
```

---

## executor Step -1 走法

### 1. 路徑判斷

- 檔名 `diagnosis-customers-20260515-1430.csv` 開頭是 `diagnosis-`
- 6 欄都在,順序對
- → **主路徑**,靜默通過進 Step 0

✅ 通過。

### 2. (後門路徑跳過,主路徑不跑 schema 驗證)

僅當使用者上傳的不是 `diagnosis-*` 檔名、是手寫 plan 時才跑。本次跳過。

但為了驗證契約,假設使用者把這份 CSV 改檔名上傳當「外部 plan」,executor 仍要能通過:

| 必要欄位 | 型別檢查 | 本次結果 |
|---|---|---|
| `row_id` | int 或可轉 int | ✅ `5`, `12`, `23`, `30`, `0` 都可轉 int |
| `field` | str 非空 | ✅ `customer_email`, `birth_date`, `<ROW>`, `customer_name`, `optional_note` |
| `issue_type` | 在 3 大類內 | ✅ `missing`, `error`, `similar`, `similar`, `missing` 全在 |
| `severity` | 在 4 級內 | ✅ `high`, `high`, `high`, `medium`, `low` 全在 |
| `suggested_action` | 在 8 enum 內 | ✅ `mark_needs_human`, `cast_type`, `dedup`, `mark_needs_human`, `mark_needs_human` 全在 |
| `evidence` | 字串非空 | ✅ 都是非空 JSON 字串 |

✅ schema 驗證通過。

### 3. 後門路徑 Sanity 掃描(走 schema 驗證才會跑)

| 掃描項 | 判準 | 本次結果 |
|---|---|---|
| `row_id` 對得上 | 原檔 100 row,index 0-99 | ✅ row_id `5, 12, 23, 30, 0` 都在 [0, 99] |
| `field` 在當前 schema | 假設原檔有 `customer_email`, `birth_date`, `customer_name`, `optional_note` 四欄 + `<ROW>` 是特殊值 | ✅ 全對 |
| `suggested_action` 是已知動作 | 8 enum 清單 | ✅ 全在(`mark_needs_human` x3, `cast_type` x1, `dedup` x1) |

✅ Sanity 掃描通過。

### 4. 原檔檢查

- 假設 `customers.csv` 可讀、UTF-8、無 BOM 問題
- → 通過

✅ 通過。

---

## executor Step 0 動作分組

讀完診斷 CSV,按 `suggested_action` 分組:

| 動作 | 筆數 | 不可逆? | 需二次確認? |
|---|---|---|---|
| `mark_needs_human` | 3 | 不執行 | N/A |
| `cast_type` | 1 | ⚠️ 視情況 | 視情況(本次是 `str → datetime`,可能產 NaT,需要二次確認) |
| `dedup` | 1 | ✅ 不可逆 | 永遠需要 |

執行計畫摘要:
- 總筆數:5
- 跳過(needs_human):3
- 實際會跑:2
- 不可逆:1(`dedup`)
- 需二次確認:2(`cast_type` + `dedup`)

✅ executor 對 v1.0 schema 完全 capable。

---

## 反面驗證:舊 schema 為何會被拒

如果 advisor 還用 v0.x 舊 schema 產出:

```csv
"row_id","column_name","issue_type","severity","suggested_action","evidence"
"5","customer_email","missing","high","人工確認後補上(疑似 key 欄)","依欄名為 email 推斷應必填"
```

executor Step -1 會這樣失敗:

1. `column_name` 不在必要欄位清單(該叫 `field`)→ **schema 驗證拒絕,回報「缺欄位 `field`」**
2. (即使欄名僥倖通過)`suggested_action` 值「人工確認後補上(疑似 key 欄)」不在 8 enum 內 → **sanity 掃描第 3 條拒絕,告知「不認識動作『人工確認後補上(疑似 key 欄)』」**

→ 主路徑直接斷裂,符合 review 報告的破口 1 預測。v1.0 schema 修復後不再發生。

---

## 對 evidence JSON 的解析責任歸屬

executor **不解析** evidence:

```python
# executor 端讀法(正確)
df = pd.read_csv("diagnosis-customers-20260515-1430.csv", dtype=str)
for _, row in df.iterrows():
    action = row['suggested_action']  # 只讀這欄做機器決策
    # 不做 json.loads(row['evidence'])
```

報告產生器(B/C 交付物)**才**解析 evidence:

```python
# B 對話摘要 / C 報告產生器端讀法
import json
for _, row in df.iterrows():
    ev = json.loads(row['evidence'])
    print(f"row {row['row_id']}: {ev['human']}")  # 給人讀的中文短語
    # ev['subtype'] 給細類統計用
    # ev['raw'] 給多人 review 看
```

executor 看 evidence 等於開了反向耦合,違反 family 紀律。

---

## 結論

✅ v1.0 schema 下,advisor 產出的標準診斷 CSV **能通過 executor 主路徑與後門路徑全部 Step -1 檢查**。

✅ 反面驗證確認:舊 schema 在新 executor 下會被正確拒絕,不會誤觸發。

P0 銜接破口已修復。

---

## 後續驗證

實跑驗證(寫一段假 customers.csv + 跑 executor)留到 P1 完成、5 個 SKILL.md 階段命名統一後一併做。本檔是文件級 acceptance,夠驗證契約是否對齊。

如未來修 contract.md 任何欄位定義,**必須回頭更新本檔**,確認新欄位的 demo 仍可走通。
