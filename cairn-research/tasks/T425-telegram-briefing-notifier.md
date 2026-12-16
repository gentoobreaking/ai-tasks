---
github_issue: N/A
title: Telegram 簡報推播真實化（移除假成功 stub，補 Bot API 與錯誤處理）
type: fix
priority: high
status: pending
depends_on:
- T420-telegram-gate-security-wiring
- T513-s-012-telegram-briefing-push
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T425 - Telegram 簡報推播真實化

## 目標
將 `control_plane/briefing_notifier.py::TelegramBriefingNotifier.send_briefing` 從回傳假成功的 stub 改為真正呼叫 Telegram Bot API，並在失敗時回傳明確錯誤；同時修正 T513「已 done 但實作仍是 stub」的驗收落差。

## 現狀分析
- `control_plane/briefing_notifier.py:49-57` 的 `send_briefing` 直接回傳 `NotifierResult(ok=True, message_id=f"tg:briefing:...")`，完全沒有 HTTP 呼叫。
- 註解明寫「簡化：回傳成功（實際部署時需接入 httpx/aiohttp 與 webhook）」。
- `_format_briefing_message` 已有格式與 1000 字元截斷，但沒有測試實際送出的 payload。
- T513 任務書 `status: done`，但驗收標準中的 Telegram 推播從未真正實作。
- `engine/run.py` 目前沒有任何建立 `TelegramBriefingNotifier` 的 factory；簡報推播沒有生產入口。

## 實作計畫
1. `TelegramBriefingNotifier` 建構子補 `transport: httpx.AsyncBaseTransport | None`、`timeout_seconds`，與 `TelegramNotifier` 一致，方便測試注入。
2. `send_briefing`：
   - POST `{base_url}/bot{token}/sendMessage`，payload 含 `chat_id`、`text`、`disable_web_page_preview=True`。
   - 解析 response JSON；HTTP >=400 或 `ok != true` 回傳 `ok=False` 與 `error`（含 Telegram description）。
   - 網路例外回傳 `ok=False`，不得拋出未捕捉例外。
   - 成功時回傳 Telegram `message_id`，不可再用假字串。
3. 新增 `build_briefing_notifier_from_env()`：
   - 讀 `TELEGRAM_BOT_TOKEN` 與 `TELEGRAM_BRIEFING_CHAT_ID`（fallback `TELEGRAM_CHAT_ID`）。
   - 未設定時回傳 `None`；與 Gate 分開頻道/標籤，符合 S-012。
4. 補測試 `tests/unit/test_briefing_notifier.py`：
   - 成功案例：`httpx.MockTransport` 回傳 `{"ok": true, "result": {"message_id": 123}}`，斷言 payload chat_id/text 與回傳 message_id。
   - 失敗案例：HTTP 400、`ok:false`、連線例外。
   - 格式案例：gaps 超過 5 筆只列前 5、總長度 ≤1000。
   - factory：缺 token/chat_id 回傳 None；有設定時頻道正確。
5. 更新 `~/tasks/cairn-research/tasks/T513-s-012-telegram-briefing-push.md`：將未完成項目改回未勾選、`status` 改為 `in-progress` 或 `pending`，並註明由 T425 補完。

## 驗收標準
- [ ] `send_briefing` 成功時確實發出一次 HTTP POST，且回傳的 `message_id` 來自 Telegram response，不是組字串。
- [ ] HTTP 400 / `ok:false` / 連線失敗三種情境皆回傳 `ok=False` 與非空 `error`，且不拋例外。
- [ ] `_format_briefing_message` 輸出 ≤1000 字元，gaps 最多列 5 筆。
- [ ] `build_briefing_notifier_from_env()` 缺憑證回傳 None；設定 `TELEGRAM_BRIEFING_CHAT_ID` 時使用該頻道。
- [ ] 測試使用 `httpx.MockTransport`，不發真實網路請求。
- [ ] T513 任務書狀態與驗收勾選已依實況修正。
- [ ] `uv run pytest -q`：0 failed、0 error；`ruff check .` 與 `ruff format --check .` 通過。

## 備註
- 不在本任務實作 webhook 或按鈕；簡報是一般通知，不需核准。
- 若 `TELEGRAM_BRIEFING_CHAT_ID` 未設定，fallback 到 `TELEGRAM_CHAT_ID` 是為了向後相容；文件需在 T435 補上。
- 對應 `SCOPE_v0.2_MULTI_ASSET.md §11(S-012)` 與 T513。
