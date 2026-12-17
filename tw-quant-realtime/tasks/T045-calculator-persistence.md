---
github_issue: N/A
title: ETF 計算機／持股組合 localStorage 持久化
type: feat
priority: medium
status: done
depends_on:
- T042-etf-calculator
- T043-my-holdings
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17

## 結案紀錄（2026-12-17）
- ETF 計算機 localStorage（tqr.calc.v1）完成；持股本存伺服器 DB 已持久化。
---

# T045 - 重整後保留組合（localStorage）

## 需求
ETF 計算機與自有持股的組合，重整頁面後仍保留。

## 驗收標準
- [ ] ETF 計算機：自訂清單、每檔金額、一併設定值寫入 localStorage，重載後還原
- [ ] 自有持股：持倉本即存伺服器 DB（已持久化）；本任務確認並在 UI 明示
      「持股資料存放於本機資料庫」；如採前端快取僅作顯示加速
- [ ] 版本鍵（如 tqr.calc.v1）避免舊格式殘留；JSON 解析失敗自動清空不阻斷
- [ ] 測試：node --change + 手動驗證（重整後清單/金額仍在）