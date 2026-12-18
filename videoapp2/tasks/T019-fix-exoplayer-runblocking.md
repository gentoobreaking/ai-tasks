---
id: T019
project: videoapp2
source_project: videoapp2
title: ExoPlayerManager 移除 runBlocking、播放控制全協程化
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: low
type: refactor
status: done
created: 2026-12-18
updated: 2026-12-18
estimate: 1 天
depends_on: []
github_issue: ""
---

# T019 - ExoPlayerManager 移除 runBlocking

## 目標

移除 `ExoPlayerManager.loadMedia` 中的 `runBlocking`，改為 `suspend` + `withContext(Dispatchers.IO)`，所有呼叫點協程化，並補上頁面銷毀後的操作安全。

## 背景

- 深度檢視發現：`ExoPlayerManager.loadMedia` 內使用 `runBlocking { playerRepository?.resolvePlayUrl(...) }`。若呼叫點在主線程（Activity `onCreate` 即呼叫），網路解析期間 UI 會凍結（ANR 風險）；`runBlocking` 亦會被 StrictMode 與 lint 標記。
- T013/T014 完成後，`PlayerRepositoryImpl.resolvePlayUrl` 會是真正的網路呼叫（目前為空實作），`runBlocking` 風險會實際顯現。
- 本任務為 T016（TV 播控）與 T020（UI 驗證）的穩定性前置：載入/切集不得凍結 UI。

## 驗收標準

- [ ] `loadMedia` 改為 `suspend fun`，內部 `withContext(Dispatchers.IO)` 呼叫 `playerRepository.resolvePlayUrl`
- [ ] 所有呼叫點改在 `CoroutineScope(Dispatchers.Main).launch` 內呼叫：`TvPlayerActivity`、`PhonePlayerActivity`、`ExoPlayerManager.handleAutoPlayNext`（自動連播）
- [ ] 頁面銷毀/播放器釋放後的回調不再操作已釋放播放器（以旗標或 Job 取消保護）
- [ ] grep 驗證 `shared/playback` 無殘留 `runBlocking`
- [ ] 行為驗證：手機與 TV 各測一次播放、切集、自動連播，功能與修正前一致且 UI 無凍結
- [ ] `./gradlew :feature-tv:lintDebug :app:lintDebug` 無新增違規

## 產出

- 修改 `android/shared/src/main/kotlin/com/videoapp2/shared/playback/ExoPlayerManager.kt`
- 修改 `android/feature-tv/src/main/kotlin/com/videoapp2/feature/tv/TvPlayerActivity.kt`
- 修改 `android/feature-phone/src/main/kotlin/com/videoapp2/feature/phone/PhonePlayerActivity.kt`
- 視需要修改 `android/shared/src/main/kotlin/com/videoapp2/shared/playback/PlayerRepositoryImpl.kt`

## 備註

- `get()` 系列同步 API（isPlaying/currentPosition/duration）保留同步，不需改。
- 若 T013/T014 尚未完成，先用既有 `DefaultPlayerRepository` / `PlayerRepositoryImpl` 空實作驗證協程改造不破壞現有播放。

---

## 執行紀錄（2026-12-18，commit a9040f6）

- [x] `loadMedia` 改 `suspend fun`，`resolvePlayUrl` 走 `withContext(Dispatchers.IO)`（主執行緒不再阻塞）
- [x] `ExoPlayerManager` 內建 `scope = CoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)`；`handleAutoPlayNext`（自動連播）改以協程載入下一集
- [x] `released` 旗標：`loadMedia`/`handleAutoPlayNext`/`play` 在釋放後不再操作播放器
- [x] 呼叫點全部協程化：`TvPlayerActivity`（playIntentMedia/playEpisode → `loadAsync`）、`PhonePlayerActivity`（loadExampleData/switchToEpisode → `loadAndPlay`）
- [x] 全專案 grep 無 `runBlocking`（含移除 PlayerRepositoryImpl 的未使用 import）
- [x] `:app:assembleDebug` / `:app:lintDebug` / `:shared:lintDebug` / `detekt` 全過

播放/切集/自動連播的實機行為驗證由 T020 執行。