# videoapp2

## 已實作功能

| 功能 |
|------|
| 修正 release.yml 不要追加版本號到 build.gradle.kts |
| 修正 release.yml 建立 Release 改用 secrets.GITHUB_TOKEN |
| ci.yml 補上單元測試與 Lint |
| 統一 Gradle Wrapper 與 AGP 版本 |
| 重構 VideoApp.kt：拆分初始化邏輯、移除硬編碼站源 |
| MainActivity 遷移至 ViewModel + lifecycleScope |
| 將 source:hongguo 精簡為純資料適配器 |
| 啟用 R8/ProGuard 與補上混淆規則 |
| 安全性：關閉明文流量、加入網路安全設定檔 |
| 補上單元測試、UI 測試、detekt/ktlint CI 閘門 |
| 逐步升級 ExoPlayer→Media3、AGP、Kotlin |
| 使用 qist/tvbox 0821.json 作為內建 TVBox 站源 |
| TVBox 站源完整協定實作：sites/parses 結構與配置驅動解析 |
| TV 介面靜態審查四要點修正（按鍵去抖動/返回鍵層級/焦點保護/無觸控假設） |
| TV 播放器浮動播控列與遙控器操控強化（浮層/左右 10s/面板/兩段式返回） |
| 核心邏輯單元測試補齊（驗證 T010 實際落地） |
| detekt 接入全部模組並補 CI 品質閘門（補齊 T010 未落地部分） |
| ExoPlayerManager 移除 runBlocking、播放控制全協程化 |

## Skip 項目

| Task | 說明 |
|------|------|
| | |

## 開發中

| Task | 名稱 | 說明 |
|------|------|------|
| [T13-implement-hongguo-source-apis](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T013-implement-hongguo-source-apis.md) | 紅果站源完整實作：內容 API 全串接（首頁/分類/搜尋/詳情/選集/播放地址） | |
| [T20-adb-tv-ui-verification](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T020-adb-tv-ui-verification.md) | ADB 實機四核心頁面 TV UI 驗證流程與截圖自動化 | |

## 待實作

| Task | 名稱 | 說明 |
|------|------|------|
| | | |

## Task 列表

| # | 名稱 | 狀態 |
|---|------|------|
| [T1-fix-release-yml-version-append](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T001-fix-release-yml-version-append.md) | 修正 release.yml 不要追加版本號到 build.gradle.kts | ✅ done |
| [T2-fix-release-yml-github-token](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T002-fix-release-yml-github-token.md) | 修正 release.yml 建立 Release 改用 secrets.GITHUB_TOKEN | ✅ done |
| [T3-add-ci-unit-tests-and-lint](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T003-add-ci-unit-tests-and-lint.md) | ci.yml 補上單元測試與 Lint | ✅ done |
| [T4-unify-gradle-agp-versions](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T004-unify-gradle-agp-versions.md) | 統一 Gradle Wrapper 與 AGP 版本 | ✅ done |
| [T5-refactor-videoapp-kt](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T005-refactor-videoapp-kt.md) | 重構 VideoApp.kt：拆分初始化邏輯、移除硬編碼站源 | ✅ done |
| [T6-migrate-mainactivity-to-viewmodel](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T006-migrate-mainactivity-to-viewmodel.md) | MainActivity 遷移至 ViewModel + lifecycleScope | ✅ done |
| [T7-simplify-source-hongguo-module](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T007-simplify-source-hongguo-module.md) | 將 source:hongguo 精簡為純資料適配器 | ✅ done |
| [T8-enable-r8-proguard-release](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T008-enable-r8-proguard-release.md) | 啟用 R8/ProGuard 與補上混淆規則 | ✅ done |
| [T9-security-cleartext-traffic](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T009-security-cleartext-traffic.md) | 安全性：關閉明文流量、加入網路安全設定檔 | ✅ done |
| [T10-add-tests-and-linting](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T010-add-tests-and-linting.md) | 補上單元測試、UI 測試、detekt/ktlint CI 閘門 | ✅ done |
| [T11-gradual-dependency-upgrades](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T011-gradual-dependency-upgrades.md) | 逐步升級 ExoPlayer→Media3、AGP、Kotlin | ✅ done |
| [T12-use-0821-json-tvbox-source](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T012-use-0821-json-tvbox-source.md) | 使用 qist/tvbox 0821.json 作為內建 TVBox 站源 | ✅ done |
| [T13-implement-hongguo-source-apis](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T013-implement-hongguo-source-apis.md) | 紅果站源完整實作：內容 API 全串接（首頁/分類/搜尋/詳情/選集/播放地址） | 🔧 in-progress |
| [T14-tvbox-full-protocol](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T014-tvbox-full-protocol.md) | TVBox 站源完整協定實作：sites/parses 結構與配置驅動解析 | ✅ done |
| [T15-tv-static-audit-fixes](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T015-tv-static-audit-fixes.md) | TV 介面靜態審查四要點修正（按鍵去抖動/返回鍵層級/焦點保護/無觸控假設） | ✅ done |
| [T16-tv-player-control-overlay](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T016-tv-player-control-overlay.md) | TV 播放器浮動播控列與遙控器操控強化（浮層/左右 10s/面板/兩段式返回） | ✅ done |
| [T17-core-unit-tests](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T017-core-unit-tests.md) | 核心邏輯單元測試補齊（驗證 T010 實際落地） | ✅ done |
| [T18-detekt-gate](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T018-detekt-gate.md) | detekt 接入全部模組並補 CI 品質閘門（補齊 T010 未落地部分） | ✅ done |
| [T19-fix-exoplayer-runblocking](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T019-fix-exoplayer-runblocking.md) | ExoPlayerManager 移除 runBlocking、播放控制全協程化 | ✅ done |
| [T20-adb-tv-ui-verification](https://github.com/gentoobreaking/ai-tasks/blob/main/videoapp2/tasks/T020-adb-tv-ui-verification.md) | ADB 實機四核心頁面 TV UI 驗證流程與截圖自動化 | 🔧 in-progress |

**✅ done: 18 | 🔧 in-progress: 2 | ⏭️ skip: 0 | 📋 pending: 0**

> 自動生成於 2026-12-19 02:39
