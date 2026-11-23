---
github_issue: N/A
title: Human Gate 與通知 Bot(Telegram,Notifier 介面,一次性 token)
type: feat
priority: medium
status: pending
depends_on:
- T201-thesis-fsm
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T305 - Human Gate 與通知 Bot

## 目標
推播摘要與證據連結到手機，按鈕核准/駁回，一次性 token，逾時駁回。先實作 Telegram，通道以 `Notifier` 介面抽象，LINE 作為第二個實作。交付 `/control-plane/` 的 Bot webhook 與推播模組。

## 驗收標準
- [ ] 通道決議：先實作 Telegram（Bot API、按鈕回呼成熟）；通道以 `Notifier` 介面抽象，LINE 之後再補；Bot token/密鑰僅存 Control Plane
- [ ] 流程：Engine 建立 `gate_request(PENDING)`；Control Plane 輪詢/訂閱後推播
- [ ] 訊息內容（上限約 1000 字元）：類型、標的、Thesis 名稱、舊狀態→新狀態、原因摘要（程式從 `reason` 截取）、前 3 個關鍵 Claim（metric、期間、格式化值、tier）、備忘錄/diff 連結（若無對外網址，附本機 CLI 指令）
- [ ] 按鈕：`核准`/`駁回`/`稍後提醒`；`callback_data` 含 `request_id` 與 HMAC 簽章的一次性 token（密鑰僅存 Control Plane；24 小時有效）
- [ ] 安全：白名單 chat_id/user_id；webhook secret；token 一次性且綁定 request_id；重放或過期 → 拒絕並記 `audit_log`；Bot 不接受自由文字作為核准指令
- [ ] 結果：核准 → 呼叫 engine 套用轉換（經 FSM apply，仍會重新檢查規則）；駁回 → 狀態不變、記錄 `decision_note`；全部寫 `audit_log`
- [ ] 逾時：預設 72 小時 → `EXPIRED` 視為駁回並維持原狀態；24/48 小時各提醒一次（與 Phase 2 決議一致）
- [ ] 其他通知：預算 80% 警示、來源失敗/格式變更、P0 Signal（摘要）、完整性任務失敗
- [ ] 測試：token 簽發/驗證/過期/重放；非白名單使用者；冪等（重複點擊）；核准後 FSM 仍檢查規則（嘗試核准一個不合法轉換 → 被 FSM 拒絕）；逾時流程
- [ ] 驗收：以 Bot 測試環境完成「提案 → 推播 → 核准 → 狀態轉換 → 稽核紀錄」完整流程

## 備註
規格：RESEARCH_LOOP §13、PHASE3 T-305 與決議。負面測試（重放攻擊、非白名單、不合法轉換的核准嘗試）為驗收必要項。Gate 核准請求須帶 `thesis_id`、版本 diff、關鍵 Claim 清單（§5.1 衍生要求）。