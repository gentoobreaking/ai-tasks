---
id: T003
project: videoapp2
source_project: videoapp2
title: ci.yml 補上單元測試與 Lint
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: high
type: ci
status: done
created: 2026-12-15
updated: 2026-12-15
estimate: 1 天
depends_on: []
github_issue: ""
---

## 目標

補齊 `.github/workflows/ci.yml`，使其實際執行單元測試與 Lint，符合 README 中宣稱的「建置 Debug APK、執行 Lint 與單元測試」。

## 背景

目前 `ci.yml` 只有 `./gradlew :app:assembleDebug`，沒有 `:app:testDebugUnitTest` 與 `:app:lintDebug`，CI 不會跑測試也不會檢查程式碼品質。

## 驗收標準

- [ ] `ci.yml` 新增 `./gradlew :app:testDebugUnitTest --no-daemon` 步驟
- [ ] `ci.yml` 新增 `./gradlew :app:lintDebug --no-daemon` 步驟
- [ ] CI 成功通過單元測試與 Lint（初期可先設定 `lintDebug` 不失敗建置，或以 `allWarningsAsErrors=false`）
- [ ] README CI 說明與實際 workflow 內容一致

## 產出

- 修改 `.github/workflows/ci.yml`
- （選補）補上核心邏輯的單元測試範例（如 `AppConfig`、版本號解析）

## 備註

- 優先級 P0：README 承諾 CI 會跑測試，實際沒跑，需補齊以維持文件與實作一致。
- 後續可依 T010 補充更多測試覆蓋率。
