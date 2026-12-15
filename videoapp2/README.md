# videoapp2

Android 短劇客戶端，參照 HGTV 開發方式建立。本 README 為 `~/tasks/videoapp2/` 任務追蹤索引，對應程式碼位於 `~/Projects/videoapp2/android/`。

## 任務來源

本任務清單由專案程式碼審查（2026-12-15）產出的改善建議所建立，涵蓋 CI/CD 修正、架構重構、安全性加固與長期品質提升。

## 優先級說明

| 優先級 | 意義 |
|--------|------|
| P0 | 阻礙 Release 發布或 CI 正常運行，必須優先修正 |
| P1 | 架構與可維護性關鍵，建議在下一個版本前完成 |
| P2 | 安全性與建置品質加固 |
| P3 | 長期品質與生態升級 |

## 任務列表

| # | 名稱 | 優先級 | 狀態 |
|---|------|--------|------|
| [T001-fix-release-yml-version-append](tasks/T001-fix-release-yml-version-append.md) | 修正 release.yml 不要追加版本號到 build.gradle.kts | P0 | ⏳ pending |
| [T002-fix-release-yml-github-token](tasks/T002-fix-release-yml-github-token.md) | 修正 release.yml 建立 Release 改用 secrets.GITHUB_TOKEN | P0 | ⏳ pending |
| [T003-add-ci-unit-tests-and-lint](tasks/T003-add-ci-unit-tests-and-lint.md) | ci.yml 補上單元測試與 Lint | P0 | ⏳ pending |
| [T004-unify-gradle-agp-versions](tasks/T004-unify-gradle-agp-versions.md) | 統一 Gradle Wrapper 與 AGP 版本 | P1 | ⏳ pending |
| [T005-refactor-videoapp-kt](tasks/T005-refactor-videoapp-kt.md) | 重構 VideoApp.kt：拆分初始化邏輯、移除硬編碼站源 | P1 | ⏳ pending |
| [T006-migrate-mainactivity-to-viewmodel](tasks/T006-migrate-mainactivity-to-viewmodel.md) | MainActivity 遷移至 ViewModel + lifecycleScope | P1 | ⏳ pending |
| [T007-simplify-source-hongguo-module](tasks/T007-simplify-source-hongguo-module.md) | 將 source:hongguo 精簡為純資料適配器 | P2 | ⏳ pending |
| T008-enable-r8-proguard-release | 啟用 R8/ProGuard 與補上混淆規則 | P2 | ⏳ pending |
| T009-security-cleartext-traffic | 安全性：關閉明文流量、加入網路安全設定檔 | P2 | ⏳ pending |
| T010-add-tests-and-linting | 補上單元測試、UI 測試、detekt/ktlint CI 閘門 | P3 | ⏳ pending |
| T011-gradual-dependency-upgrades | 逐步升級 ExoPlayer→Media3、AGP、Kotlin | P3 | ⏳ pending |

**⏳ pending: 11 | 🔧 in-progress: 0 | ✅ done: 0**

> 自動生成於 2026-12-15