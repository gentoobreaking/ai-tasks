---
id: T010
project: videoapp2
source_project: videoapp2
title: 補上單元測試、UI 測試、detekt/ktlint CI 閘門
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: low
type: quality
status: done
created: 2026-12-15
updated: 2026-12-15
estimate: 5 天
depends_on: [T003]
github_issue: ""
---

## 目標

補齊專案測試覆蓋與程式碼檢查閘門，包括單元測試、測試、detekt 與 ktlint，並加入 CI 檢查步驟。

## 背景

目前 repo 幾乎沒有 `src/test` 與 `src/androidTest`，CI 也未執行程式碼風格檢查，長期難以維持程式碼品質。

## 驗收標準

- [ ] 新增 `android/app/src/test/` 與核心邏輯單元測試（如 `AppConfig`、版本號解析、站源解析）
- [ ] 新增 `android/app/src/androidTest/` 與關鍵 UI 測試（啟動路由、裝置類型選擇）
- [ ] 加入 `detekt` 與 `ktlint` 設定檔（`detekt.yml`、`ktlint.yml` 或 `.editorconfig`）
- [ ] `ci.yml` 新增 `./gradlew :app:detekt` 與 `./gradlew :app:ktlintCheck`（或 `check`）步驟
- [ ] CI 通過測試與檢查閘門

## 產出

- 新增測試檔案於 `android/*/src/test/` 與 `android/*/src/androidTest/`
- 新增 detekt / ktlint 設定檔
- 修改 `.github/workflows/ci.yml`

## 備註

- 優先級 P3：長期品質保障，可在 T003 CI 測試步驟建立後逐步補齊。
- 測試優先覆蓋純 Kotlin 邏輯（core 模組），不依賴 Android 框架的類別較易撰寫。
