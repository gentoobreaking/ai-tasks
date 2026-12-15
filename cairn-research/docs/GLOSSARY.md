# GLOSSARY.md — Cairn Research 名詞與狀態對照(v0.1)

## 1. 「缺資料」的四種說法(各層用詞固定,不得混用)

| 層級 | 用詞 | 意義 |
|------|------|------|
| 資料取得(Gateway) | `GAP` | 來源鏈全部失敗,寫入 `data_gap` 紀錄 |
| 事實(Claim、備忘錄、簡報) | `INSUFFICIENT_DATA` | 缺資料,輸出此標記,不得推測補齊 |
| 規則(Anomaly、Market、ETF 規則) | `NOT_EVALUABLE` | 缺少必要輸入,無法判定是否觸發;**不等於未觸發** |
| 條件評估(Thesis 條件 DSL) | `UNKNOWN` | 缺資料,無法判定條件成立與否 |
| 結論傾向(stance) | `資料不足` | 資料不足項超過門檻,不給方向 |

**傳遞關係:** `GAP` → 對應 Claim 為 `INSUFFICIENT_DATA` → 規則 `NOT_EVALUABLE` → 條件 `UNKNOWN` → stance `資料不足`;簡報的「資料缺口」段落列出全部。

**`UNKNOWN` 的邏輯(三值,Kleene):**
- `all_of`:有任一子條件為 false → false;否則有任一為 UNKNOWN → UNKNOWN;否則 true
- `any_of`:有任一為 true → true;否則有任一為 UNKNOWN → UNKNOWN;否則 false
- `not UNKNOWN` = UNKNOWN
- 狀態轉換前提(如 → SUPPORTED)要求條件為 true,UNKNOWN 不通過。

## 2. 來源等級
`T0` 官方結構化;`T1` 官方文件;`TD` 免費開放資料(降級來源);`T2` 可靠媒體;`T3` 其他。偏好順序 T0 > T1 > TD > T2 > T3。數值 Claim 來源為 T0/T1/TD。

## 3. 時間
- `period_start/period_end`:資料所屬期間(事件時間)
- `published_at`:來源公開時間(無法取得時取保守較晚者並標 estimated)
- `retrieved_at`:系統取得時間
- `as_of`:查詢視角;所有讀取必帶
- `trading_date`:台北交易日(以 `trading_calendar` 為準)

## 4. 實體
| 名詞 | 意義 |
|------|------|
| Evidence | 原始文件快照(或 derived-only 紀錄)與其來源、時間、雜湊 |
| Claim | 從 Evidence 擷取的原子主張 |
| Thesis | 長期投資假設帳本中的假設(有狀態、信心、版本) |
| Explanation candidate(候選解釋) | 任務層的暫時性解釋,用來指引單次研究;**不是 Thesis** |
| Signal | 規則偵測到的異常線索 |
| Gap(知識缺口) | Gap Analysis 找出的缺口;**不同於**資料缺口 `GAP` |
| Task | 研究任務(`research_task`) |
| Research Version | 某標的研究結論的版本快照 |
| Briefing | 時點簡報(盤前/盤後),與 Research Version 分開 |
| Stance | 結論傾向(偏多/中性/偏空/資料不足),由程式計分 |
| Prediction | 事前登記的預測(含 stance 的前向追蹤) |

## 5. 觸發類型(`research_task.trigger`)
- `scheduled`:排程;`event`:事件;`hypothesis`:知識缺口或假設驅動(沿用原名,語意為 gap-driven);`anomaly_rule:<id>`:規則線索。

## 6. 狀態
- Claim:`PROPOSED / VERIFIED / REJECTED / SUPERSEDED / INSUFFICIENT_DATA`
- 來源健康:`HEALTHY / DEGRADED / UNAVAILABLE`;來源模式:`shadow / active`
- Thesis:`UNVERIFIED / UNDER_REVIEW / SUPPORTED / CHALLENGED / INVALIDATED`
- 任務:`QUEUED / LEASED / RUNNING / VALIDATING / DONE / FAILED / ABANDONED / CANCELLED`
- Gate:`PENDING / APPROVED / REJECTED / EXPIRED`
