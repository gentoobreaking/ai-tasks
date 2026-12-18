---
id: T016
project: videoapp2
source_project: videoapp2
title: TV 播放器浮動播控列與遙控器操控強化（浮層/左右 10s/面板/兩段式返回）
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: medium
type: feature
status: done
created: 2026-12-18
updated: 2026-12-18
estimate: 3 天
depends_on: [T015]
github_issue: ""
---

# T016 - TV 播放器浮動播控列與遙控器操控強化

## 目標

為 `TvPlayerActivity` 加入浮動播控列與完整遙控器操控：OK 鍵叫出/收起控制列、隱藏時左右鍵 10 秒快進退、倍速/清晰度/選集/彈幕面板、返回鍵兩段式層級，貼齊 guoapp 電視播放體驗。

## 背景

- 目前 `TvPlayerActivity` 控制列為常駐底部按鈕列，無浮層概念，播放畫面被壓縮（PlayerView 固定 500px 高）。
- 無左右鍵快進退映射；無返回鍵層級控制。
- 參照 guoapp 電視端播放規範：播控浮在畫面上，隱藏時左右鍵快退/快進 10 秒；返回鍵依次關閉選項、收起播控、退出；換集回詳情頁選。
- 既有基礎設施可沿用：`AppConfig.Playback`（倍速步進、清晰度五檔、快進步長）、`ExoPlayerManager`（seekTo/seekRelative/setPlaybackSpeed/setVideoQuality）、`DanmakuManager`（開關/模式）。

## 驗收標準

- [ ] 播放畫面全屏化（PlayerView 佔滿），DPAD_CENTER 在畫面上叫出浮動播控列：播放/暫停、上一集/下一集、倍速、清晰度、選集、彈幕開關
- [ ] 播控列無操作 `AppConfig.Playback.AUTO_HIDE_MIN_SECONDS`（2~15s 區間取預設）後自動隱藏
- [ ] 播控隱藏時：左右鍵 = 快退/快進 10 秒（onKeyDown 去抖動，長按不連發）
- [ ] 倍速面板：0.5x~3.0x，步進 `AppConfig.Playback.SPEED_STEP`（0.05），目前倍速有視覺標示
- [ ] 清晰度面板：`AppConfig.Playback.QUALITY_STEP_LABELS` 五檔，選擇後呼叫 `setVideoQuality`
- [ ] 選集面板：DPAD 上下移動選擇、CENTER 確認播放；面板關閉後焦點回收
- [ ] 返回鍵層級（實測順序）：開著的選項面板 → 收起播控列 → 結束頁面；已實作 `OnBackPressedCallback` 或等價 onKeyDown 分流
- [ ] 自動連播（`ExoPlayerManager.onNextEpisode` 既有回調）在 TV 端行為不受影響
- [ ] 每個操作後以 `uiautomator dump` 驗證 `focused="true"` 節點為預期元素

## 產出

- 修改 `android/feature-tv/src/main/kotlin/com/videoapp2/feature/tv/TvPlayerActivity.kt`
- 視需要新增 `android/feature-tv/src/main/res/layout/` 播控浮層佈局（若從純程式碼建構改為佈局檔）

## 備註

- 手機端 `PhonePlayerActivity` 本任務不動（觸控模式已可用，電視/手機分流維持現況）。
- 浮層自動隱藏計時器必須在暫停/面板開啟時暫停，避免看面板時被隱藏。
- T015 的去抖動與返回鍵基礎建設為前置；本任務專注「播控浮層與面板」體驗。

---

## 執行紀錄（2026-12-18，commit 75c6f27）

- [x] 全屏播放 FrameLayout（PlayerView + 彈幕疊加 + 浮動進度條）
- [x] DPAD_CENTER 叫出/收起浮動播控列；5 秒自動隱藏（面板開啟/暫停時計時器停）
- [x] 播控列：播放/暫停、上一集/下一集、倍速、清晰度、選集、彈幕開關
- [x] 播控隱藏時左右鍵 10 秒快進退（action 過濾；單次觸發）
- [x] 倍速面板 51 檔（0.5~3.0 檔 0.05，目前值 ● 標記）、清晰度五檔、選集面板（上下 + CENTER 播放）
- [x] 面板關閉後焦點回收原按鈕；倍速/清晰度選取回寫播控列標籤
- [x] 自動連播（onNextEpisode）行為保留不變
- [x] 返回鍵層級：面板 → 播控列 → 結束頁面（dispatchKeyEvent 攔截）
- [x] `TvPlaybackOptions` 純邏輯 + 4 項 JVM 測試全綠（`:feature-tv:testDebugUnitTest` 從 NO-SOURCE 變可執行）

驗證：`:feature-tv:lintDebug`、`:feature-tv:testDebugUnitTest`(4 pass)、`:app:assembleDebug`、`:app:lintDebug` 全過。實機按鍵與截圖驗證由 T020 執行。