---
id: T060-makefile-binary-and-readme-usage
title: Makefile 產出 binary（固定路徑/名稱）＋ README 補建置與使用方式
status: done
depends_on:
- T020-docs-deployment
- T057-settings-retention-watch-defaults
- T058-alert-manual-delete
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17
---

## 問題（使用者原話）
「README.md 包含 build binary 及使用方式。目前有 Makefile，但 README.md 卻是寫
`go build -o tw-quant-realtime ./cmd/server`？為何不是使用 `make build`？然後修改
Makefile 來達成產出 binary 的路徑及名稱」。

實情：Makefile 的 `build` 其實是 `go build ./...`（只做編譯檢查、不留產物），
README 寫的又是另一套指令，兩者不一致。

## 修法
- Makefile 重建：
  - `BIN ?= bin/tw-quant-realtime`、`CMD ?= ./cmd/server`（可 `make build BIN=...` 覆寫）
  - `build`／`all`：`go build -trimpath -o $(BIN) $(CMD)`（真正的產物）
  - `build-all`：保留原本 `go build ./...` 的編譯檢查語意（CI 同款）
  - 新增 `run`（建置後執行）與 `clean`（移除 bin/）；vet/test/check/lint/fmt 不變
- README 三語同步：安裝改 `make build`、快速開始改「建置後執行 binary」＋保留
  `go run` 作為開發路徑、Build 段列出全部 make 目標與交叉編譯範例、部署段改用
  `./bin/tw-quant-realtime &`；刪除與 Makefile 不一致的舊指令。
- 同批順帶更新 T057/T058 的文件脫節：API 表補 `retention_days`/`watch_*_pct`/
  `DELETE /api/alerts/{id}`/`POST /api/alerts/delete`；限制段的水位公式改為可設定 %。

## 驗收
- [x] `make build` → `bin/tw-quant-realtime`（`bin/` 已於 .gitignore 排除）
- [x] `make build BIN=./tqr`、`make build CMD=./cmd/import` 可覆寫
- [x] `make build-all` / `run` / `clean` / `check` 全部可跑
- [x] README 三語的建置/使用段落一致、無殘留舊指令
- [x] README 連結無破鏈；CI 不受影響（ci.yml 仍用 `go build ./...`）

## 結案紀錄（2026-12-17）
- Makefile 與 README 已對齊；binary 固定產出 bin/tw-quant-realtime。