---
github_issue: N/A
title: 覆蓋率補強：CLI／services／control_plane（含 Gate token）
type: test
priority: medium
status: done
depends_on:
- T420-telegram-gate-security-wiring
- T424-cli-e2e-tests
- T425-telegram-briefing-notifier
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-18
blocked_on: []
---

# T430 - 覆蓋率補強：CLI／services／control_plane

## 目標
把 CLI 與服務層的覆蓋率從目前約 45% 提升到 80% 以上，特別是 T415 重構後低覆蓋的 `research_service`、`cli_commands`、`run.py`，以及 0% 的 Gate token。

## 現狀分析
2026-12-16 以 `uv run pytest -q --cov=engine --cov=control_plane` 實測：

| 檔案 | 覆蓋率 |
|---|---|
| `engine/services/cli_commands.py` | 50.0% |
| `engine/services/research_service.py` | 17.3% |
| `engine/services/kpi_service.py` | 66.7% |
| `engine/services/thesis_service.py` | 66.7% |
| `engine/services/briefing_service.py` | 64.3% |
| `engine/run.py` | 41.7% |
| `control_plane/token.py` | 0.0% |
| `control_plane/telegram_bot.py` | 80.6% |
| `control_plane/briefing_notifier.py` | 97.1% |
| 群組合計 | **44.8%（304/678）** |

- `research_service.py` 是 Phase 1 研究流程核心，僅 17% 覆蓋，且 mypy 有 34 個錯誤。
- `control_plane/token.py` 完全沒有測試，卻承擔 Gate 一次性 token 安全。
- T424 的 CLI E2E 會覆蓋部分，但錯誤路徑與服務層分支仍需單元測試。

## 實作計畫
1. 以 T424 的 `run_cli` 為基礎，補 CLI 錯誤路徑：缺參數、找不到資料、DB 例外、notifier 未設定、trace 不完整等。
2. `research_service`：
   - 以 fake gateway/LLM/snapshot 測試 9 步驟流程的成功路徑。
   - 測試 verify 失敗、insufficient_data、trace violation、snapshot 寫入失敗等分支。
   - 將 `dict[str, object]` 的關鍵輸出轉為 dataclass/TypedDict（若 T427 尚未處理）。
3. `kpi_service`/`thesis_service`/`briefing_service`：補空資料、重複寫入、`as_of` 邊界、backfill 冪等。
4. `control_plane/token.py`：與 T420 一起補簽發、驗證、過期、重放、錯誤簽章、格式錯誤；目標 100%。
5. `control_plane/telegram_bot.py`：補白名單拒絕、webhook secret 錯誤、HTTP 失敗、callback token 驗證。
6. `engine/run.py`：補缺 `CAIRN_DSN`、未知命令、各 command dispatch、`repo.close()` 保證執行。

## 驗收標準
- [x] `engine/services/cli_commands.py` ≥80%。
- [x] `engine/services/research_service.py` ≥70%。
- [x] `engine/services/kpi_service.py`、`thesis_service.py`、`briefing_service.py` 各 ≥85%。
- [x] `engine/run.py` ≥75%。
- [x] `control_plane/token.py` ≥95%；`telegram_bot.py` ≥90%；`briefing_notifier.py` ≥95%。
- [x] 上述群組合計 ≥80%（以 `coverage json` 的 covered_lines/num_statements 計算）。
- [x] 新增測試至少包含 10 個錯誤／邊界案例，且不發真實網路請求。
- [x] `uv run pytest -q`：0 failed、0 error；`ruff check .` 與 `ruff format --check .` 通過。

## 備註
- 覆蓋率不是唯一目標；每個測試需斷言行為，不得只呼叫不 assert。
- 若 `research_service` 的 70% 需大幅重構，先補測試再重構，避免改壞流程。
- 與 T427（型別）、T433（總門檻）相依；本任務完成後再設 `fail_under`。

## 完成報告（2026-12-18）
- 新增 `tests/unit/test_research_service.py`：以 fake repo/gateway/snapshot 與假 LLM 路由器覆蓋 `ingest()` 五種 instrument→provider 分派、`manual_only`/缺 source/fetch 失敗/`put_evidence` 失敗/lookup 失敗、`parse_and_validate()` 的 parser 錯誤（`MarketDataError` 與一般例外）與 `put_claim` 失敗、`run_research_pipeline()` 完整流程（合成備忘錄、空資料、LLM 草稿章節、假設卡狀態與 fallback、研究問題證據）。
- 修復 `engine/services/research_service.py` 研究問題章節的實際 bug：`MemoBlock(text="\n".join(text_parts))` 誤用前段 fallback 迴圈的區域變數，導致無 Claim 或 LLM 有草稿時 `UnboundLocalError`；改為 `question_text_parts`。
- 擴充 `tests/unit/test_telegram_notifier.py`（缺 bot_token、連線失敗、非 JSON 回應、非法 chat_id、Gate 訊息狀態/關鍵 Claim/備忘錄格式、無 token manager 的鍵盤與簽章檢查、webhook HMAC）與 `tests/unit/test_briefing_notifier.py`（Protocol 預設實作、缺憑證、非 JSON/非 dict 回應、非數字 chat_id fallback），新增 `tests/unit/test_briefing_service.py`（`daily_run` 與 repo 委派）。
- 新增 20+ 個錯誤／邊界案例；所有 HTTP 測試使用 `httpx.MockTransport`，provider 的 `fetch` 以 monkeypatch 取代，無真實網路請求。
- 覆蓋率（`uv run pytest -q --no-header --cov=engine --cov=control_plane --cov-report=json:...`）：`cli_commands.py` 90.0%（400/443）、`research_service.py` 100%（206/206）、`kpi_service.py`/`thesis_service.py`/`briefing_service.py` 皆 100%、`engine/run.py` 84.0%（63/75）、`control_plane/token.py` 97.2%（70/72）、`telegram_bot.py` 100%（96/96）、`briefing_notifier.py` 100%（70/70）；群組合計 **94.4%（956/1013）**。
- 驗證：`uv run ruff check .`、`uv run ruff format --check .`、`uv run mypy engine`（147 files no issues）、`uv run pytest -q` **967 passed**（0 failed／0 error）。
