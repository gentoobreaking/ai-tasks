---
github_issue: N/A
title: Telegram Gate 安全機制接線（白名單、一次性 HMAC token、webhook secret）
type: fix
priority: high
status: pending
depends_on:
- T305-human-gate-bot
- T415-project-structure-refactor
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T420 - Telegram Gate 安全機制接線

## 目標
把目前已存在但未接線的 Gate 安全機制真正接到 Telegram Notifier：目的地 chat_id 白名單、callback_data 一次性簽章與過期檢查、webhook secret 驗證。確保未授權或重放的核准／駁回請求一律被拒絕。

## 現狀分析
- `control_plane/telegram_bot.py:99-102` 的 `_is_allowed()` 無條件回傳 `True`，白名單形同虛設。
- `control_plane/telegram_bot.py:143-146` 的 `verify_callback_signature()` 只檢查 `action|request_id` 格式，沒有 HMAC、沒有 TTL、沒有一次性。
- `control_plane/token.py` 的 `TokenManager` 已具備 HMAC、24 小時 TTL、一次性檢查，但全專案沒有任何引用，覆蓋率 0%。
- `engine/run.py:117-130` 建立 Notifier 時傳入 `webhook_secret=""`、`allowed_chat_ids=set()`，且未讀取 `TELEGRAM_WEBHOOK_SECRET`。
- `control_plane/notifier.py` 的 `GateMessage` 沒有 chat_id/user_id；白名單只能檢查 Notifier 設定的目的地 chat_id。

## 實作計畫
1. 在 `control_plane/telegram_bot.py` 將 `_is_allowed()` 改為檢查 `self._chat_id` 是否在 `allowed_chat_ids`；白名單為空時拒絕送出並回傳明確錯誤（安全預設）。
2. 讓 `_build_keyboard()` 使用 `TokenManager.issue_token()` 產生 callback_data；同時遵守 Telegram callback_data ≤64 bytes：
   - 若 HMAC token 過長，改用短隨機 opaque token（建議 16 bytes base64url）加伺服器端對照表，查表後仍驗證 TTL 與一次性。
   - 不得只把 request_id/action 明文當 token。
3. `verify_callback_signature()` 改為呼叫 `TokenManager.verify_token()`；拒絕過期、簽章錯誤、重複使用、格式錯誤。
4. 新增 `control_plane/notifier_factory.py`（或等價模組）的 `build_notifier_from_env()`：
   - 讀取 `TELEGRAM_BOT_TOKEN`、`TELEGRAM_CHAT_ID`、`TELEGRAM_WEBHOOK_SECRET`、`TELEGRAM_ALLOWED_CHAT_IDS`（逗號分隔）。
   - 憑證或白名單缺失時回傳 `None`，不可建立「假成功」的 Notifier。
   - `engine/run.py` 改呼叫此 factory，移除空 secret／空白名單。
5. `verify_webhook_secret()` 保持 constant-time 比較；補上 webhook 收到 update 時必須先驗證 secret 的介面與測試（若尚無 handler，至少提供可測的純函式）。

## 驗收標準
- [ ] `TelegramNotifier` 在 `allowed_chat_ids` 不含目的地 chat_id 時，`send_gate_request` 回傳 `ok=False`，且不發出 HTTP 請求。
- [ ] `allowed_chat_ids` 為空集合時，預設拒絕送出（不再預設允許）。
- [ ] `verify_callback_signature` 對正確 token 回傳 `True`；對錯誤簽章、過期 token、已使用 token、缺少欄位皆回傳 `False`。
- [ ] callback_data 長度 ≤64 bytes，且有測試斷言。
- [ ] `build_notifier_from_env()` 在缺少 token/chat_id/白名單時回傳 `None`；完整設定時回傳的 Notifier 帶入正確 secret 與白名單。
- [ ] 負面測試至少涵蓋：白名單外 chat_id、重放 token、過期 token、錯誤 webhook secret。
- [ ] `uv run pytest -q`：0 failed、0 error；`uv run ruff check .` 與 `ruff format --check .` 通過。

## 備註
- 若採伺服器端 opaque token 對照表，重啟後未使用 token 會失效；需在 `docs/known_gaps.md` 註明此限制，或改存 DB（本任務不强制）。
- 與 T421（KPI alert）、T422（event P0 推播）、T425（簡報推播）共用 factory；本任務需先定義介面。
- 對應 `docs/PHASE3_TASKS.md` T-305 的「白名單 chat_id/user_id、webhook secret」與「一次性 token」要求。
