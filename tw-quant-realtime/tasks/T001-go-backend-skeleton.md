---
github_issue: N/A
title: Go 後端骨架與 config 載入
type: chore
priority: high
status: done
depends_on: []
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-15
---

# T001 - Go 後端骨架與 config 載入

## 目標
建立 `tw-quant-realtime` 的 Go 後端骨架：Go module、`cmd/` 入口、設定檔載入（config.yaml）、結構化日誌、HTTP server 與 graceful shutdown。所有後續任務依賴此骨架的目錄結構與設定結構。模組路徑：`internal/config`、`cmd/server`。

## 驗收標準
- [ ] `go mod init` 完成，`go build ./...` 與 `go run ./cmd/server` 可執行
- [ ] config 結構與 YAML 載入可讀入：`server.host/port`、`db.path`、`fugle.api_key`、`telegram.bot_token`、`telegram.chat_id`、`alert.cooldown_min`
- [ ] 設定檔不存在時使用安全預設值（port 8080、db.path 預設路徑），並在 log 印出使用的設定檔路徑
- [ ] `GET /healthz` 回傳 `{"status":"ok"}` 200
- [ ] HTTP server 監聽 config 指定 host:port；收到 SIGINT/SIGTERM 時 graceful shutdown（等待 in-flight 請求完成）
- [ ] 日誌輸出到 stdout，含 timestamp 與 level

## 備註
- 單一 binary 部署為本機 App（127.0.0.1）
- 建議採 Go 標準庫 `net/http` + `gopkg.in/yaml.v3`，避免過度依賴框架
- Provider 介面（T003）、DB（T002）後續擴充，本任務只搭空殼與可運行的 server