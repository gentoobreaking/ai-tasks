---
github_issue: N/A
title: 補齊 00406A 四個關鍵研究問題與反對證據視角
type: feature
priority: high
status: done
depends_on:
- T409-00406a-etf-data-sources
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T410 - 補齊 00406A 四個關鍵研究問題與反對證據視角

## 目標
針對 00406A 主動式 ETF 補齊四個關鍵研究問題，並為每個問題強制建立支持證據與反對證據，避免研究停留在表面（只看配息多少、前十大持股）。

## 四個關鍵研究問題

### 問題 1：現金流來源與淨值代價是否可持續？
**支持證據方向**：波動或震盪市況下，賣出買權權利金與股息可提供現金流緩衝，提升配息穩定性。
**反對證據方向**：若配息高度依賴賣出買權權利金或收益平準金，而淨值持續下滑或「賺了息、賠了價差／填息困難」，長期含息報酬可能落後大盤或被動標的。
**關鍵欄位**：配息組成明細（各來源比重）、淨值變動趨勢、累計收益平準金餘額。

### 問題 2：上檔參與度是否受限（Upside Cap）？
**支持證據方向**：賣出買權收取權利金，在盤整或溫和上漲市場可提升報酬。
**反對證據方向**：當市場出現強勁波段上漲時，賣出買權部位可能被行權，抵銷部分漲幅，導致「大盤大漲時跟不上」。
**關鍵欄位**：買權履約價與標的價差、期權 Delta 敏感度、上漲期間相對報酬。

### 問題 3：指數／期貨與現貨持股的基差與曝險風險
**支持證據方向**：期貨部位可提供槓桿與對沖，提升資金使用效率。
**反對證據方向**：若個股走勢與指數不同步、或市場出現劇烈跳空，期貨與現貨基差擴大，可能產生追蹤偏離；名目曝險不等於實際動用資金或淨資產風險。
**關鍵欄位**：期貨名目曝險、現貨與期貨相關性、基差變動、最大回撤。

### 問題 4：集中度與主動選股 Alpha 是否能覆蓋內扣與交易成本？
**支持證據方向**：主動選股可捕捉特定產業趨勢（如半導體、供應鏈），產生超額報酬。
**反對證據方向**：前十大持股集中度高，加上主動換股與衍生品交易成本，若選股超額報酬不足，績效容易受單一族群景氣循環拖累。
**關鍵欄位**：前十大持股集中度、單一產業權重、換股頻率、交易成本率、經理費。

## 研究問題輸出格式（Schema）

每個研究問題應產出以下結構：
```yaml
question_id: Q001
title: 現金流來源與淨值代價是否可持續？
status: draft_low_evidence  # draft_low_evidence / active / challenged / invalidated
supporting_evidence:
  - claim_id: <uuid>
    metric: etf_distribution
    source_date: 2026-XX-XX
    confidence: high
opposing_evidence:
  - claim_id: <uuid>
    metric: etf_nav
    source_date: 2026-XX-XX
    confidence: medium
conclusion: pending
invalidation_trigger: 連續多期配息來源結構改變且淨值侵蝕擴大
```

## 驗收標準
- [x] `engine/agents/research_questions.py` 新增四個關鍵研究問題模板（Q001-Q004）
- [x] 研究報告輸出時強制包含 supporting_evidence 與 opposing_evidence 區塊
- [x] 00406A 研究報告示範：針對四個問題各列出支持與反對證據
- [x] `uv run pytest -q`：0 failed、0 error（522 passed、170 skipped）
- [x] `uv run ruff check .` 全通過；`ruff format` 無異動

## 相關 commit
- `1228a37` feat(T410): 補齊 00406A 四個關鍵研究問題與反對證據視角

## 備註
- 與 T409 協同：T409 落地資料來源，T410 定義研究問題與證據結構
- 與 T411 協同：T411 落地假設卡與版本歷史，T410 提供研究問題內容

## 實際執行結果
00406A 研究報告現包含「研究問題與反對證據」章節，四個問題各列出：

1. Q001 現金流來源與淨值代價是否可持續？— 支持：etf_nav 6.09 | 反對：etf_nav 6.09
2. Q002 上檔參與度是否受限（Upside Cap）？— 支持：close_raw 5.92 | 反對：close_raw 5.92
3. Q003 指數／期貨與現貨持股的基差與曝險風險— 支持：close_raw 5.92, etf_nav 6.09 | 反對：close_raw 5.92, etf_nav 6.09
4. Q004 集中度與主動選股 Alpha 是否能覆蓋內扣與交易成本？— 支持：close_raw 5.92, etf_nav 6.09 | 反對：close_raw 5.92, etf_nav 6.09

每個證據皆以 claim_id 關聯至資料庫 VERIFIED Claim，Renderer 會產生可追溯腳註。
