---
id: T018
project: videoapp2
source_project: videoapp2
title: detekt 接入全部模組並補 CI 品質閘門（補齊 T010 未落地部分）
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: medium
type: quality
status: done
created: 2026-12-18
updated: 2026-12-18
estimate: 2 天
depends_on: []
github_issue: ""
---

# T018 - detekt 接入全部模組並補 CI 品質閘門

## 目標

將 detekt 真正接入所有模組並串入 CI：目前 `detekt` 1.23.0 只在 `libs.versions.toml` 宣告、`android/detekt.yml` 存在，但任何模組都沒有套用插件，`./gradlew tasks --all` 完全找不到 detekt 任務 —— T010 宣稱的品質閘門未實際落地。

## 背景

- 深度檢視發現：`./gradlew :app:detektDebug` 失敗（task not found）；`./gradlew tasks --group verification` 無 detekt。
- `android/detekt.yml` 已有配置：MaxLineLength 120、TooManyFunctions threshold 30、MagicNumber 忽略、EmptyCatchBlock 忽略。
- `AGENTS.md` 階段二要求 CLI 驗證須無「規範錯誤」。

## 驗收標準

- [ ] `core` / `shared` / `feature-tv` / `feature-phone` / `source:tvbox` / `source:hongguo` / `app` 各 `build.gradle.kts` 套用 detekt 插件（版本統一取 `libs.versions.toml` 的 detekt 1.23.0，不另寫死版本）
- [ ] detekt 任務參照 `android/detekt.yml`（`configFile` 指向 root 目錄配置）
- [ ] 根目錄執行 `./gradlew detekt` 一次跑全部模組並通過，或既有違規全數修畢
- [ ] `.github/workflows/ci.yml` 新增 detekt 步驟，失敗阻擋合併
- [ ] 評估一併接 ktlint（`.editorconfig`）；若暫不接，於備註記錄理由
- [ ] 若需漸進修正，建立 detekt baseline 並規劃後續任務消化，不直接放行超標碼

## 產出

- 修改各模組 `android/*/build.gradle.kts`
- 修改 `.github/workflows/ci.yml`
- 視需要新增/調整 `android/detekt.yml`

## 備註

- 修複合規問題時優先小步前進（format + 常見到案修法），避免一次性大改製造審查噪音。
- detekt 通過後，T015/T017 的新增程式碼應零違規。

---

## 執行紀錄（2026-12-18，commit 394b5d1）

- [x] `./gradlew detekt`（根目錄）可跑且 0 違規；`./gradlew check` 串接
- [x] detekt.yml 現代化（1.23 格式）：TooManyFunctions 30、MaxLineLength 120 沿用原意；TooGenericExceptionCaught/SwallowedException 依架構決策關閉並在配置註記理由；view 建構檔排除 MagicNumber（理由已記錄）
- [x] ci.yml 的 detekt 步驟實際生效（原本 task 不存在、必然失敗）
- [x] 571 → 0 違規：死碼移除、協定常數命名化、五處結構重構（onCreate 抽 builder 等）、`DanmakuView.removeIf` API24→迭代器（真 bug）、`request` 建立未用（潛在 bug）修復
- [x] 全模組 lint + assembleDebug + 60 測試全綠

方案註記：detekt 1.23.x Gradle 插件與 AGP 8.5 不相容（BaseExtension 已從 gradle-api 移除）、2.x 未發布至 Plugin Portal → 採 detekt-cli（Gradle 下載 CLI jar + JavaExec）。