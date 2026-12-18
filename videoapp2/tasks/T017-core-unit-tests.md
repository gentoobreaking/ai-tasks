---
id: T017
project: videoapp2
source_project: videoapp2
title: 核心邏輯單元測試補齊（驗證 T010 實際落地）
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: medium
type: quality
status: done
created: 2026-12-18
updated: 2026-12-18
estimate: 5 天
depends_on: []
github_issue: ""
---

# T017 - 核心邏輯單元測試補齊

## 目標

為核心可測邏輯補齊 JVM 單元測試，並確認 T010 宣稱的「補上單元測試」實際落地：`./gradlew :app:testDebugUnitTest` 目前為 NO-SOURCE（零測試案）。

## 背景

- 深度檢視發現：T010 標記 done，但 `./gradlew :app:testDebugUnitTest` 輸出 `NO-SOURCE`，全專案無 `src/test` 目錄（僅 `core/build.gradle.kts` 有 `testImplementation(libs.junit)`）。
- 依 `AGENTS.md` 階段二，`:feature-tv:testDebugUnitTest` 為必過指令，目前無測試可跑。
- 優先覆蓋純 JVM / 易測邏輯：`DanmakuAggregator`（純 JVM）、`DanmakuManager`（邏輯可抽離）、`AppConfig`、`TvBoxHtmlParser`（jsoup 可 JVM 測試）、`SourceModuleManager`（需抽離 Context 或用 Robolectric）。

## 驗收標準

- [ ] `DanmakuAggregatorTest`：聚合門檻（AGGREGATE_MIN_COUNT）、顯示窗口內累計與重計、`clear()`、過期自動移除
- [ ] `DanmakuManagerTest`（JVM）：`loadDanmakus` 依 timeMs 排序、`syncToPosition` 依播放位置投放、模式切換（滾動/頂部/底部/隱藏）、`clear(keepPrevious)` 行為
- [ ] `AppConfigTest`：倍速範圍、清晰度映射齊全、快進步長非空、同屏上限等參數合理性
- [ ] `TvBoxHtmlParserTest`：以 HTML fixture 驗證 `parseVideoList / parseVideoDetail / parsePlayUrls`（fixture 可隨 T014 改用 0821.json 真實站源抓取）
- [ ] `SourceModuleManagerTest`：註冊/啟用/停用/18+ 總開關/可見模組過濾（JVM 化或抽離 Context 依賴）
- [ ] `./gradlew :core:testDebugUnitTest :shared:testDebugUnitTest :feature-tv:testDebugUnitTest` 全綠
- [ ] CI（`.github/workflows/ci.yml`）測試步驟失敗可阻擋合併（已有步驟則验证有效）

## 產出

- 新增 `android/core/src/test/`（DanmakuAggregatorTest、AppConfigTest、TvBox 解析測試）
- 新增 `android/shared/src/test/`（DanmakuManagerTest、SourceModuleManagerTest）
- 依需要修改 `android/shared/src/main/kotlin/com/videoapp2/shared/source/SourceModuleManager.kt` 抽離 Context 依賴

## 備註

- 依賴 T014 的 TvBoxSourceConfig 擴充撰寫 parser 測試較完整；若任務順序衝突，先以現有 TvBoxRule 結構 + 自建 fixture 撰寫，T014 完成後回補。
- 測「焦點」行為以純 JVM 斷言為主（如管理器回傳值），真正焦點 UI 測試由 T020 ADB 驗證負責。
- 每個測試類別須可在無模擬器環境執行（CI 友好）。

---

## 執行紀錄（2026-12-18，commit 46f37b7）

- [x] `DanmakuAggregatorTest`（7）— 聚合門檻、顯示窗口內累計、超過顯示窗口重計、過期自動移除、clear、不同內容獨立聚合
- [x] `DanmakuManagerTest`（10，全 JVM）— 排序投放、依播放位置投放、不重複投放、快轉補投、關閉/隱藏模式不投放、模式數值、換集重計、keepPrevious、停用後再啟用、即時彈幕（FakeRenderer + `DanmakuManager.resetForTest`）
- [x] `AppConfigTest`（6）— 依 T014 修復編譯（原 `kotlin.test.*` 缺依賴從未編譯過）
- [x] `TvBoxHtmlParserTest`（5）— 列表/分頁上限/詳情/播放地址/空輸入降級（HTML fixture）
- [x] `SourceModuleVisibilityTest`（5）— 註冊/啟用/18+ 總開關/單項目一致/無狀態（`SourceModuleVisibility` 為 T017 抽出的純邏輯，`SourceModuleManager.getVisibleModules` 改為委派）
- [x] `./gradlew :core:testDebugUnitTest :shared:testDebugUnitTest :feature-tv:testDebugUnitTest :source:tvbox:testDebugUnitTest :source:hongguo:testDebugUnitTest` 全綠
- [x] `:app:assembleDebug` / `:app:lintDebug` 通過
- [x] ci.yml 測試步驟改為跑全模組（原本只跑 `:app:testDebugUnitTest` = NO-SOURCE，測試永遠空跑）

測試總數：**60 支，0 失敗**（core 18 + shared 10 + feature-tv 4 + source/tvbox 22 + source/hongguo 6）。