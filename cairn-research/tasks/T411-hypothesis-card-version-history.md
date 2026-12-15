---
github_issue: N/A
title: 落地假設卡（Hypothesis Card）與版本歷史機制（Scope v0.2）
type: feature
priority: high
status: pending
depends_on:
- T410-00406a-research-questions
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T411 - 落地假設卡（Hypothesis Card）與版本歷史機制（Scope v0.2）

## 目標
在系統架構層面落地假設卡、版本歷史與研究結論輸出模板，讓系統在「資料仍不完整」時也能產出高品質、可追溯的研究結論。特別是針對 00406A 這類冷啟動、歷史數據短的主動式 ETF，能明確標示證據不足與失效條件。

## 假設卡（Hypothesis Card）Schema

每個核心假設應產出以下結構：

```yaml
thesis_id: <uuid>
status: draft_low_evidence  # draft_low_evidence / active / challenged / invalidated
evidence_balance:
  supporting_evidence:
    - claim_id: <uuid>
      source_date: 2026-XX-XX
      confidence: high
  opposing_evidence:
    - claim_id: <uuid>
      source_date: 2026-XX-XX
      confidence: medium
title: 現金流來源與淨值代價是否可持續？
conclusion: pending
invalidation_trigger: 連續多期配息來源結構改變且淨值侵蝕擴大
```

### 狀態定義
| 狀態 | 說明 |
|------|------|
| draft_low_evidence | 證據不足草稿，尚無足夠一手資料成立判斷 |
| active | 成立檢驗中，支持與反對證據均在可接受範圍 |
| challenged | 反對證據升溫，假設可信度下降 |
| invalidated | 已觸發失效條件，假設判定失效 |

## 版本歷史（Version History）機制

### 觸發條件
每次發生以下情況時，建立新版本並保留變更原因（Diff），避免覆蓋舊判斷：
1. 新增一手公告／部位揭露（如每日持股、配息公告）
2. 配息組成出現結構變化
3. 支持／反對證據改變假設可信度（active → challenged → invalidated）

### 版本欄位
| 欄位 | 說明 |
|------|------|
| version | 版本號（遞增） |
| state | 假設狀態（draft_low_evidence / active / challenged / invalidated） |
| change_reason | 變更原因（如：新增 Q3 配息公告，支持證據增加） |
| as_of | 資料截止時間 |
| prev_hash | 上一版本 hash（鏈式結構） |
| row_hash | 當前版本 hash |
| evidence_snapshot | 當前支持／反對證據快照 |

## 研究結論輸出模板

研究報告輸出時應包含以下區塊：

### 1. 目前研究狀態與證據完整度
明確指出目前缺哪些資料（例如：最新一期配息明細、期貨／選擇權部位變動、較長週期含息對照）。

### 2. 核心假設與附帶條件（If / When）
寫明在何種市場結構（如溫和震盪、特定產業趨勢）下，該研究假設較具解釋力。

### 3. 失效條件（Invalidation Triggers）
寫明出現哪些客觀訊號時，原假設應判定失效或降級，例如：
- 連續多期配息來源結構改變且淨值侵蝕擴大
- 含息報酬持續顯著落後基準且反對證據累積
- 核心曝險／策略邏輯發生重大調整

## 系統架構變更

| 組件 | 變更內容 |
|------|---------|
| `engine/thesis/fsm.py` | 新增 `draft_low_evidence` 狀態與 `challenged` 轉換邏輯 |
| `engine/thesis/reassess.py` | 支援證據平衡評估（supporting vs opposing） |
| `engine/store/repository.py` | `thesis_version` 新增 `evidence_balance` 欄位；新增 `hypothesis_card` 表 |
| `engine/run.py` | 研究報告輸出模板新增「研究狀態與證據完整度」、「核心假設與條件」、「失效條件」區塊 |

## 驗收標準
- [ ] `engine/thesis/fsm.py` 新增 `draft_low_evidence` / `challenged` 狀態轉換
- [ ] `engine/store/repository.py` 新增假設卡與版本歷史相關欄位與方法
- [ ] `engine/run.py` 研究報告輸出包含研究狀態、證據完整度、失效條件區塊
- [ ] 00406A 研究報告示範：包含假設卡、版本歷史、失效條件
- [ ] `uv run pytest -q`：0 failed、0 error
- [ ] `uv run ruff check .` 全通過；`ruff format` 無異動

## 相關 commit
（待 Git Commit 後填入）

## 備註
- 與 T410 協同：T410 定義四個研究問題，T411 落地假設卡與版本歷史機制
- 冷啟動原則：掛牌未滿一年的標的，系統應標註 `sample_maturity: short_history`，降低單一區間回測權重
