---
github_issue: N/A
title: 資料來源調查與可用性矩陣
type: feat
priority: high
status: done
updated: 2026-11-27
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T502 - 資料來源調查與可用性矩陣

## 目標
執行各資料集的來源調查（調查先行；無法連線或條款不明的來源標 UNAVAILABLE 並降級，不停工），產出 `docs/data_sources/*.md` 與「資料可用性矩陣」（每個指標：來源、頻率、延遲、歷史範圍、授權、取得方式）。

涵蓋：TWSE/TPEx（指數、ETF 淨值/折溢價/單位數）、TAIFEX（夜盤、部位）、投信揭露（7 檔 ETF 涉及的各家）、美股、主力集中度/買賣家數。

依據 SCOPE_v0.2_MULTI_ASSET.md §3.3、§11(S-002)、DATA_SOURCES_SPEC §3.9、§5。

## 驗收標準
- [ ] `docs/data_sources/*.md` 完成：TWSE/TPEx 指數、ETF 淨值/折溢價/單位數、TAIFEX 夜盤與部位、投信揭露（各家）、美股、主力集中度/買賣家數；每份含端點、回應欄位、單位、更新時點、授權、限速、已知不穩定處、爬取禮節
- [ ] 資料可用性矩陣完成：每個指標的來源、頻率、延遲、歷史範圍、授權、取得方式；T0/T1/TD/T2/T3 分級
- [ ] 無法連線或條款不明的來源標 UNAVAILABLE，降級來源記錄於 `docs/data_sources/`，流程不停工
- [ ] 每個新來源的 fixture（實測回應樣本）存於 `engine/gateway/providers/<name>/FIXTURES/`
- [ ] `source` 表註記更新（tier、授權、限速、history_range、license_note）
- [ ] 測試：每份 `docs/data_sources/*.md` 對應的端點皆已實測（非猜測）；403/安全頁時模組回報 UNAVAILABLE，不重試繞過

## 備註
規格：SCOPE_v0.2 §3.3、§11(S-002)、DATA_SOURCES_SPEC §3.9(新增來源流程)、§5(資料集初始來源鏈)。S-002 依賴 T-004（Gateway 框架），但調查文件本身可獨立完成。
