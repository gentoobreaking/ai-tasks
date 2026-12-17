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

## Skip 項目

| Task | 說明 |
|------|------|
| | |

## 開發中

| Task | 名稱 | 說明 |
|------|------|------|
| | | |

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

**✅ done: 12 | 🔧 in-progress: 0 | ⏭️ skip: 0 | 📋 pending: 0**

> 自動生成於 2026-12-17 22:56
