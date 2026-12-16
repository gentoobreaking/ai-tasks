---
github_issue: N/A
title: 前端 — 首頁與分類入口
type: feat
priority: medium
status: done
depends_on:
- T006-api-assets-categories
- T011-sse-stream
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T012 - 前端 — 首頁與分類入口

## 目標
建立首頁：大盤指數、自選股看板、分類入口（含每項標檔數）。模組路徑：`web/`（Vanilla JS + HTMX，隨 Go 內嵌提供）。

## 驗收標準
- [ ] 路由 `/` 呈現首頁；版面含大盤、自選股看板、分類入口區塊
- [ ] 分類入口列出四維度選項，每項後顯示檔數（呼叫 `GET /api/categories`）
- [ ] 點分類選項 → 跳轉 `/category/:dimension/:value`（hash 或 history 路由）
- [ ] 自選股看板列出 `/api/watchlist` 各檔即時價（以 SSE 更新）
- [ ] 無障碼可開：以 `go run ./cmd/server` 後開 `http://127.0.0.1:8080` 正常渲染
- [ ] 無建置步驟（純 Vanilla JS），可直接內嵌於 Go binary

## 備註
- 對應 plan.txt §十前端路由「/ 首頁」
- 建議採單一 `index.html` + hash 路由（#/,#/category/..,#/detail/..,#/watchlist,#/settings），規模小最省事
- 靜態檔以 `//go:embed web/dist` 內嵌，部署零外部依賴