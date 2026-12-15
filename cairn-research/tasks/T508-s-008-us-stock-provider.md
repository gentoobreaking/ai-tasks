---
github_issue: N/A
title: 美股 provider(僅免費來源;未決前以介面 + 假資料開發)
type: feat
priority: medium
status: done
updated: 2026-11-27
updated: 2026-11-27
depends_on:
- T502-s-002-data-sources
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T508 - 美股 provider(僅免費來源)

## 目標
實作美股 provider（僅限免費來源；未決前以介面 + 假資料開發）。美股主要指數隔夜變動、匯率用於盤前簡報與 MarketContext M06–M07。

依據 SCOPE_v0.2_MULTI_ASSET.md §3.3、§4(M06–M07)、§11(S-008)、ROADMAP.md、DATA_SOURCES_SPEC §5(美股指數來源)。

## 驗收標準
- [ ] 美股 provider 介面與 placeholder 實作（未決前以假資料開發，不進入主鏈）
- [ ] 若無可靠免費自動化來源，盤前簡報的美股區塊僅標示資料缺口，不停工
- [ ] 不得以未授權抓取取代官方來源；授權限制 `[待決]` 由使用者確認
- [ ] Provider 遵守來源模組架構（manifest、provider、parser、fixtures、conformance 測試）
- [ ] `cost: free` 必填且只能是 free；免費額度由 Gateway 強制遵守
- [ ] 測試：介面可載入；假資料路徑不觸及真實網路；無可靠來源時輸出 INSUFFICIENT_DATA 並列為缺口
- [ ] `make check` 全綠

## 備註
規格：SCOPE_v0.2 §3.3(美股指數/個股行情，授權 `[待決]`)、§4(M06–M07)、§11(S-008)、DATA_SOURCES_SPEC §5(美股指數無已知官方免費自動化來源)。S-008 依賴 S-002(資料來源調查)。免費來源常見限制為延遲、額度與歷史範圍，需實測。
