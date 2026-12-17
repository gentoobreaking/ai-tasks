---
github_issue: N/A
title: 配息頁小數精度修正＋全庫配息稽核
type: fix
priority: high
status: done
depends_on:
- T039-high-dividend-freq-group-and-sort
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17
---

# T052 - 配息值精度

## 需求
詳情頁配息 tab 現金股利顯示 0.14（應 0.138）；檢查其他 ETF/個股是否同問題。

## 驗收標準
- [ ] 定位：前端 toFixed(2) 截斷（db 值為準確三位）
- [ ] 配息頁/摘要改用三位小數（fmtDiv 規則）
- [ ] 抽驗 5–10 檔（ETF＋個股）DB 原始值 vs 頁面顯示一致
- [ ] 測試/實測報告

## 結案紀錄（2026-12-17）
- 配息三位小數（276a6f5）：DB/API 本就精確，前端 fmtDiv 修正 toFixed(2) 截斷；全庫 1713 筆受影響。
