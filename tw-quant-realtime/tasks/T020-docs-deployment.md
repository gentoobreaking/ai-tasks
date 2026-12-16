---
github_issue: N/A
title: README、部署與維運文件
type: docs
priority: medium
status: done
depends_on:
- T019-testing-error-handling
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T020 - README、部署與維運文件

## 目標
撰寫產品級 README 與維運文件，使本機 App 可被他人啟動與維護。以實際程式為準，無幻覺。

## 驗收標準
- [ ] README：產品簡介、功能清單、截圖/示意、快速開始（build & run）
- [ ] 設定說明：config.yaml 各欄位（server/db/fugle/telegram/alert）逐一解釋
- [ ] 資料來源與排程：各資料來源、日切 batch 時點、新上市/下市機制
- [ ] Telegram 設定步驟（Bot Token、Chat ID 取得方式）
- [ ] 疑難排解：無 Fugle key、Telegram 未達、DB 鎖、清單抓取失敗
- [ ] 維運：日誌位置、備份 SQLite、重置/重建 DB 步驟
- [ ] 引用 T019 的 e2e checklist 作為驗收流程

## 備註
- 對應 plan.txt §十一 T020
- 文件以 README skill 規範產出（規格＋實作比對，內容需有證據）
- 部署目標為本機單 binary，無需外部服務