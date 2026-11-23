---
github_issue: N/A
title: 專案骨架與開發環境建立(engine/db/tests/docker-compose/Makefile)
type: chore
priority: high
status: done
depends_on: []
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T000 - 專案骨架與開發環境建立

## 目標
建立 PHASE0_TASKS.md §0.3 的 repo 骨架，讓後續所有任務有一致的構建/測試/migration 入口。交付模組：`/engine/`（pyproject.toml；gateway/ store/ parsers/ metrics/ eval/；gateway/providers/）、`/db/migrations/`、`/docs/`（放入現行規格）、`/tests/{unit,integration,fixtures}/`、`docker-compose.yml`（PostgreSQL ≥15 + MinIO S3 相容）、`Makefile`。

## 驗收標準
- [x] `engine/pyproject.toml` 以 uv 或 pip-tools 鎖定版本；Python ≥ 3.11
- [x] `ruff` 與 `mypy --strict` 設定就位（設定檔入版控）
- [x] `docker-compose.yml` 可啟動 PostgreSQL 15 與 MinIO；`make up` 一鍵完成
- [x] `Makefile` 至少提供 `make up`、`make migrate`、`make test`、`make lint`、`make check`（= lint + mypy + test）
- [x] 測試目錄結構存在且 pytest 可收集；DB 測試以實際 PostgreSQL 執行，不使用 SQLite 替代
- [x] `.env.example` 或等價設定樣本（DB 連線、MinIO、LLM key 佔位）；密鑰不入版控
- [x] `/docs/` 放入四份核心規格（ARCHITECTURE / DATA_MODEL / IMPLEMENTATION_PLAN / RESEARCH_LOOP）與 PHASE0–3_TASKS.md（複製，不改內容；以 symlink 指向 ~/tasks/cairn-research/docs）
- [x] DB 存取選定 `psycopg` v3 + 手寫 SQL、不使用 ORM（D-3 決策），於 pyproject 繫結

## 備註
規格：PHASE0_TASKS.md §0.2–0.3。後續每個 PR 的 Definition of Done 見 PHASE0 §0.4（`make check` 全綠、對應不變條件有測試、PR 說明格式固定）。

**實作差異記錄（2026-11-22,commit f175136）**：
- pyproject.toml 置於 repo 根目錄而非 `/engine/` 內：規格全文以 `python -m engine.xxx` 引用模組，`engine` 必須是 repo 根可 import 的 package；置於根目錄才能同時滿足模組路徑與 uv/ruff/mypy/pytest 運作。
- 測試用真實 PostgreSQL 採 `pgserver`（內建真實 PG 二進位）而非 docker compose：本機 Docker daemon 未啟動；docker-compose.yml 仍提供 postgres+minio 供 CI/正式環境。測試資料庫仍為真實 PostgreSQL，未使用 SQLite 替代。
- `docs/` 與 `tasks/` 為指向 `~/tasks/cairn-research/` 的 symlink（版面由使用者維護於 git repo 外）。