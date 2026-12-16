---
github_issue: N/A
title: CI + 靜態檢查 + 啟動 smoke（防止訂閱收斂回歸）
type: chore
priority: medium
status: done
depends_on:
- T019-testing-error-handling
- T027-custom-subscriptions-realtime
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T032 - CI + 靜態檢查 + 啟動 smoke

## 目標
補建制化品質護欄：CI 跑 `go build/vet/test`、golangci-lint，並加一條「啟動即用收斂清單訂閱」的 smoke/單測，
防止再度回歸到「訂閱全宇宙」。對應先前檢視 #11/#12。

## 驗收標準
- [ ] `Makefile` 或腳本提供 `make check`（build/vet/test）與 `make lint`（golangci-lint）。
- [ ] GitHub Actions workflow：push/PR 跑 `go test ./...` 與 `golangci-lint run`（版本鎖定，無外部服務/金鑰）。
- [ ] 新增 smoke/單測：以測試 DB 斷言啟動後的 realtime 訂閱集合 ⊆ `subscriptions ∪ watchlist` 且 ≤ `subscription_limit`；預設含 00406A（T027）。
- [ ] 若加上基本資料/其他 importer 之 fetch，於測試禁網或一律用 httptest。
- [ ] README 補「開發／CI」段（make check / Actions）。
- [ ] 測試於 CI 內必過；lint 無 newly-introduced 錯誤（或加合理 .golangci.yml）。

## 備註
- 對應先前檢視 #11/#12；T027 的 smoke 是防回歸關鍵。
- 不需外部服務；金鑰一律以環境注入、不入 CI secrets（測試端點用 httptest）。