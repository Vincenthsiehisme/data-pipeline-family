# Data Pipeline Family — 總覽

本目錄是 data pipeline 5 個 skill 的 **family-level 共享文件**,**不是一個 skill**(無 SKILL.md、不應被觸發)。當這 5 個 skill 之間有跨 skill 契約、共享紀律、或階段定位需要集中說明時,文件放這裡。

家族成員(5 個 skill):

| 階段 | Skill | 角色 |
|---|---|---|
| 1 | `data-cleansing-advisor` | 診斷(只給建議,不執行) |
| 2 | `data-cleansing-executor` | 清整執行(消化 advisor 診斷 CSV) |
| 3 | `data-lens-proposer` | 催生分析 intent(凍結 lens) |
| 4 | `data-shaping-advisor` | 整形諮詢(SQL + pandas 雙語草稿) |
| 5 | `data-insight-advisor` | 統計檢定洞察(三層報告) |

本目錄目前的檔案:

- `README.md`(本檔)— family 總覽
- `contract.md` — diagnosis CSV schema single source of truth(P0 產出)
- `p0-acceptance-demo.md` — advisor → executor 契約走得通的文件級驗收

---

## 一、階段定位

```
使用者帶資料
     │
     ├─→ 階段 1:診斷    可選(條件強制:資料疑似髒)
     │   data-cleansing-advisor → 產診斷 CSV
     │       ↓
     ├─→ 階段 2:清整執行  可選(advisor 跑完且使用者要動手)
     │   data-cleansing-executor → 4 道閘執行 → 產 cleansed CSV
     │       ↓
     ├─→ 階段 3:催生 intent  **強制**
     │   data-lens-proposer → 凍結 lens-proposal.md
     │       ↓
     ├─→ 階段 4:整形    強制(除非 lens 不需 join/pivot 整形)
     │   data-shaping-advisor → 雙語草稿 + dry-run
     │       ↓ (使用者拿草稿到自己環境跑全表)
     │       ↓
     └─→ 階段 5:檢定洞察  視 lens 而定(描述性 lens 不需檢定)
         data-insight-advisor → 三層報告 + 4 件套 + 6 條
```

**可跳階段:**

- 從階段 3 進場合法:lens-proposer Step -1 自帶 readiness check,若資料髒會自動導回階段 1-2
- 跳過階段 3 走階段 4-5:走「口頭 mini-lens」B 分支救濟,但有警告 + 配額紀律(見 `data-lens-proposer` 附錄)
- 從階段 4 進場驗證自己的 plan:走 shaping B 分支

**不可跳階段:**

- 階段 2(executor)強制要有階段 1(advisor)的診斷 CSV 才執行(主路徑)
  - 例外:後門路徑可接外部 plan,但要過 schema 驗證 + sanity 掃描

---

## 二、Family DNA(5 個 skill 共享的設計指紋)

### DNA 1:每個 skill 都有 Step -1 readiness check

5 個 skill 進場第一動作都是「先驗證上游聲明可疑時下游有機會攔截」:

| Skill | Step -1 內容 |
|---|---|
| cleansing-advisor | 不適用(它是上游起點) |
| cleansing-executor | 路徑判斷 + Schema 驗證 + Sanity 掃描 + 原檔檢查(4 步) |
| lens-proposer | 資料就緒度檢查(髒則導回 cleansing) |
| shaping-advisor | Lens 來源檢查 + 輸入格式檢查 + Cleansing 狀態檢查(B 分支才跑) |
| insight-advisor | Tidy data 檢查 + Lens 來源檢查 + 樣本量檢查 + 拒絕清單 |

**為什麼是 family DNA**:Trust but verify 是 family 的標準姿態,使用者宣稱「我跑過 X」不能被信任,每個 skill 自己負責守進場關。

### DNA 2:核心紀律標籤(catchy 命名)

每個 skill 都有「**數量 + 名詞**」格式的核心紀律標籤,讓使用者一聽就記得住:

| Skill | 核心紀律標籤 |
|---|---|
| cleansing-advisor | **4 維度診斷 + 3 交付物** |
| cleansing-executor | **4 道閘**(dry-run → 顯式確認 → 寫新檔 → diff + changelog) |
| lens-proposer | **5 條 DS 啟發式 + 1 凍結機制** |
| shaping-advisor | **4 個動作類型 + Sanity check** |
| insight-advisor | **強制三層報告 + 4 件套 + 6 條** |

### DNA 3:三層交付物(機器讀 / 人讀快 / 全景報告)

多數 skill 都有 A / B / C 三交付物切分:

| Skill | A(機器讀) | B(人讀快) | C(全景報告) |
|---|---|---|---|
| cleansing-advisor | 診斷 CSV(family contract 6 欄) | 對話摘要 | 全景報告 markdown |
| cleansing-executor | cleansed CSV | 對話摘要 | 執行 log markdown |
| lens-proposer | lens-proposal.md(下游 spec) | (無獨立 B) | 提案報告 markdown |
| shaping-advisor | **刻意不產**(family 紀律) | 對話摘要 | shaping 報告 markdown |
| insight-advisor | insight CSV(14 欄) | 對話摘要 | 洞察報告 markdown |

**設計核心**:A 給機器消化(下游 skill 讀)、B 給當前 session 30 秒掃讀、C 給多人 review / schema 級判斷。三者用途互不取代。

### DNA 4:不可逆風險獨立成 callout

不可逆操作 / 不可逆風險在 family 內統一標 🔴 並獨立成 callout,不跟描述性說明混講:

| Skill | 不可逆風險來源 |
|---|---|
| cleansing-executor | `delete_row` / `dedup` / 大批 `replace_value`(動作) |
| insight-advisor | 6 條中第 2 條 rollout 賺賠、第 5 條樣本選擇偏誤、第 6 條 SRM 失敗作廢 |

其他 skill(advisor / lens-proposer / shaping)目前無不可逆動作,但若引入新功能涉及不可逆,應沿用本 DNA 標 🔴。

### DNA 5:口頭 mini-lens 救濟條款

下游 skill(shaping / insight)允許使用者跳過完整 lens 流程,以「口頭目標描述」進場 B 分支,但**契約由 lens-proposer 集中定義**(見 `data-lens-proposer` SKILL.md 尾段附錄):

- 合法 mini-lens 必須含 5 項:業務目標 + ≥1 dim + ≥1 measure + ≥1 排除維度 + 排除理由
- 下游接 mini-lens 時強制標警告
- 累積 ≥ 3 次後主動建議升級走完整 lens-proposer

---

## 三、跨 skill 契約清單

### 契約 1:Diagnosis CSV Schema(P0 凍結)

- **檔案**:`contract.md`
- **影響範圍**:cleansing-advisor(產出方)+ cleansing-executor(消費方)
- **內容**:6 欄 schema(`row_id` / `field` / `issue_type` / `severity` / `suggested_action` / `evidence`),evidence 是 JSON 3 key
- **執行驗收**:`p0-acceptance-demo.md`
- **改契約需同步**:`data-cleansing-advisor/references/output-csv-schema.md` + `data-cleansing-executor/references/action-vocabulary.md` + executor SKILL.md Step -1 sanity 段

### 契約 2:lens-proposal.md Schema

- **檔案**:`data-lens-proposer/references/lens-proposal-schema.md`(權威定義)
- **影響範圍**:lens-proposer(產出)+ shaping-advisor(讀 dimensions/measures/required_sources/excluded_dimensions_with_reason)+ insight-advisor(同樣讀 4 欄)
- **內容**:7 欄(lens_id / dimensions / measures / time_window / why_worth_looking / required_sources / excluded_dimensions_with_reason)
- **下游必讀紀律**:`excluded_dimensions_with_reason` 必讀(P1-2 強化,違反視為 family 紀律違反)

### 契約 3:口頭 mini-lens

- **檔案**:`data-lens-proposer/SKILL.md` 附錄(集中定義)
- **影響範圍**:lens-proposer(定義方)+ shaping-advisor(B 分支引用)+ insight-advisor(B 分支引用)
- **內容**:5 項必含 + 下游 3 條紀律(強制警告 / 寫對話歷史 / ≥ 3 次提醒升級)
- **改契約需同步**:本附錄 + 3 個下游 skill 的 mini-lens 引用點

### 契約 4:階段命名

- **範圍**:5 個 SKILL.md 都用「階段 1-5」而非「第二棒 / 1.5 / 三棒 / 四棒」
- **改階段命名需同步**:5 個 SKILL.md 的 description + 定位段 + 本 README + 所有「不確定走哪個 skill?」決策表

---

## 四、Family 紀律違反的處理

任何違反以下行為應在 `claude-evolve` log 累積,由 `skill-evolve` 診斷:

- advisor 產的診斷 CSV 不符合 family contract(欄名 / enum / JSON 形態)
- executor 嘗試解析 evidence(違反 opaque blob 紀律)
- shaping / insight 沒讀 lens-proposal.md 的 `excluded_dimensions_with_reason`
- shaping / insight 接受沒有排除維度的「我隨便看看」當 mini-lens
- shaping / insight 的 mini-lens 報告沒標警告
- 任一 skill 的 Step -1 readiness check 被跳過

---

## 五、未來演進

### 已知 v2 候選

- **`data-shaping-executor`**(對稱開):shaping advisor 給草稿,executor 寫檔執行。實戰累積使用者要求寫檔 ≥ 3 次後評估
- **跨多檔 FK 一致性比對**:advisor 端 v2 範圍
- **因果推斷**:insight-advisor v2 範圍(DID / RDD / IV / 合成控制)

### 未來不做

- production DB 寫入(不在 family scope,屬於 ETL / 維運)
- 即時串流 / 大數據規模(Spark / Dask)
- ML 預測模型(永遠不做)
- 概念教學(另開對話)

---

## 六、變更歷史

| 日期 | 動作 | 影響 |
|---|---|---|
| 2026-05-15 | P0:建 family-level contract、advisor + executor schema 對齊 v1.0 | 5 個 skill |
| 2026-05-15 | P1:階段命名統一(1-5)、lens-proposal.md 契約強化、mini-lens 集中化、shaping 體質修補、executor 缺檔補齊 | 5 個 skill + 4 個新 reference |
| 2026-05-15 | P2-2:5 個 SKILL.md 加「不確定走哪個 skill?」決策表 | 5 個 skill |
| 2026-05-15 | P3-1:lens-proposer + cleansing-advisor 加 catchy 紀律標籤 | 2 個 skill |
| 2026-05-15 | P3-2:insight 6 條「不能說的話」按不可逆性分層 | 1 個 skill |
| 2026-05-15 | P3-3:5 個 SKILL.md Open Questions 段格式統一(狀態 / 傾向 / 驗證條件) | 5 個 skill |
| 2026-05-15 | P2-1:建 family README(本檔) | family-level |
