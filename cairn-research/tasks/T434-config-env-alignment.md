---
github_issue: N/A
title: 設定載入統一與依賴對齊（CAIRN_DSN/.env、Garage S3、boto3）
type: fix
priority: high
status: done
depends_on:
- T420-telegram-gate-security-wiring
- T425-telegram-briefing-notifier
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-18
blocked_on: []
---

# T434 - 設定載入統一與依賴對齊

## 目標
建立單一設定載入入口，讓 CLI、Worker、Thesis/Version 入口、Notifier 與 Snapshot Store 使用一致的環境變數與 `.env` 載入規則；同時修正 `.env.example`、docker-compose（Garage）與 `boto3` 依賴不一致。

## 現狀分析
- `.env.example` 只有 `CAIRN_DB_HOST/PORT/NAME/USER/PASSWORD`，沒有 `CAIRN_DSN`；但 `engine/run.py:69`、`engine/versions/run.py:70`、`engine/thesis/run.py:172`、`engine/worker/run.py:37` 都要求 `CAIRN_DSN`。
- 專案沒有載入 `.env` 的程式碼（無 dotenv）；README 說「複製 .env 後填入」，照做不會生效。
- `docker-compose.yml` 的物件儲存是 **Garage**（S3 API port 3900），但 `.env.example` 與 README 寫 MinIO `localhost:9000`。
- `engine/gateway/snapshot.py:49` 的 `S3SnapshotStore` 延遲匯入 `boto3`，但 `pyproject.toml` 沒有宣告 `boto3`；目前 `engine/run.py` 固定使用 `FilesystemSnapshotStore`，S3 實作實際未接線。
- Telegram 相關變數（`TELEGRAM_WEBHOOK_SECRET`、`TELEGRAM_ALLOWED_CHAT_IDS`、`TELEGRAM_BRIEFING_CHAT_ID`）未列入 `.env.example`。

## 實作計畫
1. 新增 `engine/config.py`（或 `engine/settings.py`）：
   - `Settings` dataclass：`dsn`、`telegram_bot_token`、`telegram_chat_id`、`telegram_webhook_secret`、`telegram_allowed_chat_ids`、`telegram_briefing_chat_id`、`s3_endpoint`、`s3_access_key`、`s3_secret_key`、`s3_bucket`、`artifacts_dir`。
   - `load_settings()`：先讀真實環境變數，再讀 `.env`（使用 `python-dotenv`，新增依賴）；`CAIRN_DSN` 優先，否則以 `CAIRN_DB_*` 組 DSN。
   - 缺必要設定時回傳明確錯誤，不在 import 時爆炸。
2. 四個 CLI 入口改用 `load_settings().dsn`；移除重複的 `os.environ.get("CAIRN_DSN")`。
3. `.env.example`：
   - 新增 `CAIRN_DSN` 範例與「或用 CAIRN_DB_* 組成」說明。
   - S3 endpoint 改 `http://localhost:3900`，註明 Garage；補 Telegram 變數與 `CAIRN_ARTIFACTS_DIR`。
4. `S3SnapshotStore`：
   - `pyproject.toml` 新增 optional extra `s3 = ["boto3>=1.34"]`。
   - 匯入失敗時拋出可讀錯誤，提示 `uv sync --extra s3`。
   - 在 `engine/run.py` 可依 `CAIRN_SNAPSHOT_STORE=s3|filesystem` 選擇；預設 filesystem。若不做選擇，需在文件明確標示 S3 尚未接線。
5. 補測試：
   - `load_settings` 的 env > .env 優先序、DSN 組成、缺值錯誤。
   - `S3SnapshotStore` 在無 boto3 時給出正確錯誤（monkeypatch import）。
   - `.env.example` 與 README 的變數名稱一致（可用簡單文字測試）。

## 驗收標準
- [x] 只設定 `.env`（不 export）時，`engine.run` 能載入 `CAIRN_DSN` 或由 `CAIRN_DB_*` 組成 DSN。
- [x] 真實環境變數優先於 `.env`，有測試斷言。
- [x] 四個 CLI 入口不再各自讀 `os.environ["CAIRN_DSN"]`。
- [x] `.env.example` 的 S3 endpoint 為 Garage 3900，且含 Telegram 與 artifacts 變數。
- [x] `boto3` 已宣告為 optional extra；未安裝時 `S3SnapshotStore` 的錯誤訊息包含安裝指令，不是裸 `ModuleNotFoundError`。
- [x] README 的「Start infrastructure」與實際 docker-compose（PostgreSQL + Garage）一致（文件細節由 T435 收尾）。
- [x] `uv lock --check` 通過；`uv run pytest -q` 0 failed、0 error；ruff 通過。

## 備註
- 若選擇不接線 S3，仍需宣告 optional extra 並在 known_gaps 註明；不可保留「import 了但沒依賴」的狀態。
- `.env` 不進版控；測試用 `tmp_path` 建臨時 `.env`。
- 與 T420/T425 的環境變數命名需一致，避免兩套設定。

## 完成報告（2026-12-18）
- 新增 `engine/config.py`：`Settings`、`SettingsError`、`load_settings()`；真實環境變數優先於 `.env`（`python-dotenv`、`override=False`），`.env` 由 `CAIRN_ENV_FILE` 可覆寫；`CAIRN_DSN` 優先，缺時由 `CAIRN_DB_*` 組成 conninfo（與 migrate 預設一致）。
- `engine/run.py`、`engine/versions/run.py`、`engine/thesis/run.py`、`engine/worker/run.py` 改用 `load_settings()`；`engine/run.py` 支援 `CAIRN_SNAPSHOT_STORE=filesystem|s3` 與 `CAIRN_ARTIFACTS_DIR`，設定錯誤回傳明確訊息。
- `pyproject.toml` 新增 `python-dotenv>=1.0` 與 optional extra `s3 = ["boto3>=1.34"]`，`uv.lock` 已更新；`S3SnapshotStore` 未安裝 boto3 時拋 `SnapshotStoreError` 並提示 `uv sync --extra s3`。
- `.env.example`：補 `CAIRN_DSN`、Garage endpoint `http://localhost:3900`、`CAIRN_SNAPSHOT_STORE`、`CAIRN_ARTIFACTS_DIR`、五個 Telegram 變數；README Configuration/Start infrastructure/Requirements/Structure 同步為 PostgreSQL + Garage（移除 MinIO 與 9000 描述）。
- 測試：新增 `tests/unit/test_config.py`（env > .env、DSN 組成、缺值/無效值、`.env` 供 Notifier 使用、四個 CLI 缺 DSN 訊息、boto3 缺失提示、S3 選擇、`.env.example`/README 一致性）；更新 `test_cli_entrypoint.py` 隔離本機 `.env`。
- 驗證：`uv lock --check`、`ruff check .`、`ruff format --check .`、`uv run mypy engine` 通過；`uv run pytest -q` 930 passed / 0 skipped。
