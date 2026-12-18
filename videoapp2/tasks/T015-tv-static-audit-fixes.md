---
id: T015
project: videoapp2
source_project: videoapp2
title: TV 介面靜態審查四要點修正（按鍵去抖動/返回鍵層級/焦點保護/無觸控假設）
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: high
type: quality
status: done
created: 2026-12-18
updated: 2026-12-18
estimate: 3 天
depends_on: []
github_issue: ""
---

# T015 - TV 介面靜態審查四要點修正

## 目標

依 `AGENTS.md`（Android TV UI 與流程驗證規範）階段一，完成 `feature-tv` 靜態審查四要點修正：按鍵事件去抖動、返回鍵層級、非同步焦點保護、無觸控假設。修正後所有 TV 功能可僅以 DPAD_UP/DOWN/LEFT/RIGHT/CENTER 完成。

## 背景

靜態審查發現的現況問題（逐項對應規範四要點）：

1. **按鍵事件未去抖動**：`TvHomeActivity.onKeyDown` 對 `KEYCODE_BACK` 直接 `return true`（吃掉返回鍵）；播放器快轉/快退按鈕只用 `setOnTouchListener`（長按加速），電視無觸控完全無法操作；自訂按鈕與 ExoPlayer 預設控制器可能雙重處理按鍵（連跳兩集/連續快進）。
2. **返回鍵層級缺失**：`TvHomeActivity` 吃掉返回鍵（無法退出、無確認）；`TvPlayerActivity` 未實作 `OnBackPressedCallback`，「彈窗 → 播放器控制列/側邊欄 → 退出確認 → 結束頁面」順序完全不存在。
3. **非同步焦點保護不足**：`TvHomeActivity.loadTvBoxContent` 使用裸 `CoroutineScope(Dispatchers.IO)`（跳轉後仍更新 UI 有洩漏/崩潰風險）；`showVideoGrid` 直接 `removeAllViews()` 全量重建，站源資料/播放進度/下載列表 Flow 更新時當前焦點遺失。
4. **無觸控假設違反**：長按加速、滑動等僅存在觸控路徑；電視端無替代操作。
5. **結構性 bug**：`TvHomeActivity.setContentView(scroll)` 以 `HorizontalScrollView` 包垂直 `LinearLayout` —— 遙控器上下移動會變成左右滾動，焦點導航錯亂（應為垂直 ScrollView/RecyclerView：上下=焦點移動、左右=內容滾動）。

## 驗收標準

- [ ] `TvHomeActivity` 根容器改為垂直 `ScrollView`（或 `RecyclerView` + `FocusFinder` 策略），遙控器上下為焦點移動、左右為同列內容滾動
- [ ] `TvHomeActivity` 返回鍵改為「退出確認 Dialog」或再按一次退出，不再吃掉事件
- [ ] 所有 `onKeyDown` / `onPreviewKeyListener` / `setOnKeyListener` 明確過濾 `ACTION_DOWN`（或只用 `KeyEventType.KeyDown`），重複觸發路徑全數移除；grep 驗證無未過濾按鍵處理
- [ ] 播放器快轉/快退改為可聚焦 `Button`，DPAD 按下/放開驅動加速步進（取用 `AppConfig.Playback.LONG_PRESS_STEP_MS` / `LONG_PRESS_INTERVAL_MS`），不依賴 `MotionEvent`
- [ ] 站源資料/播放狀態/下載列表更新改為 lifecycle-aware coroutine（`lifecycleScope` 或 `repeatOnLifecycle`）；UI 更新前檢查 `isFinishing / isDestroyed`；列表更新保留當前焦點 View 與位置（就地更新或 DiffUtil）
- [ ] `TvHomeActivity` / `TvPlayerActivity` / `TvDownloadActivity` / `TvSourceManagerActivity` 全部功能可僅以 DPAD 五鍵完成
- [ ] 靜態審查四要點逐項檢查通過，結果記錄於 commit message 或 PR 說明

## 產出

- 修改 `android/feature-tv/src/main/kotlin/com/videoapp2/feature/tv/TvHomeActivity.kt`
- 修改 `android/feature-tv/src/main/kotlin/com/videoapp2/feature/tv/TvPlayerActivity.kt`
- 視需要修改 `android/shared/src/main/kotlin/com/videoapp2/shared/playback/ExoPlayerManager.kt`（去抖動/seek 保護）

## 備註

- 參照 guoapp 電視端規範：「返回鍵依次關閉選項 → 收起播控 → 退出」；播控隱藏時左右鍵快退/快進 10 秒 —— 浮層實作本身由 T016 負責，本任務先打通去抖動與返回鍵基礎建設。
- 焦點保護須涵蓋 `shared/` 層 Flow（下載進度 `DownloadManager.allTasks`、播放狀態 `ExoPlayerManager.status`）更新不觸發整列表重繪。
- 本任務為 T020（ADB 實機驗證）之前置：先靜態修正、再實機驗證。

---

## 執行紀錄（2026-12-18，commit 7f9c759）

四要點全部落實並通過靜態審查：

1. [x] **按鍵去抖動**：`TvHomeActivity` / `TvSettingsActivity` 的 `onKeyDown` 明確過濾 `ACTION_DOWN`；`TvPlayerActivity` 播放器按鈕 `setOnKeyListener` 區分 DOWN/UP；移除全部 `setOnTouchListener` 觸控唯一路徑
2. [x] **返回鍵層級**：`TvHomeActivity` 兩段式退出確認（2 秒再按一次）；`TvPlayerActivity` 改用 `dispatchKeyEvent` 攔截（ExoPlayer PlayerView 會在 view 層吃掉 BACK，Activity `onKeyDown` 收不到）→ 面板 → 結束頁面；`TvSettingsActivity` 無彈層直接結束
3. [x] **非同步焦點保護**：站源/下載/播放狀態收集全部改 `lifecycleScope + repeatOnLifecycle`；`TvHomeActivity` 內容重建 `preserveFocus`（記 tag/位置 → 重建 → 原位回收，無焦點則給首卡）；`TvDownloadActivity` 改就地更新（集合不變只刷文字/按鈕）；`TvSourceManagerActivity` 同 tag 保焦點，並修掉舊版 IO 執行緒直接碰 UI 的 bug
4. [x] **無觸控假設**：全部功能可 DPAD 五鍵完成；播放器快轉/快退改 DPAD_CENTER 按下持續加速（單 Job 去抖動）、放開停止

結構性 bug 修正：`TvHomeActivity` 原本以 `HorizontalScrollView` 包垂直 `LinearLayout`（遙控器上下變左右滾動、焦點錯亂）→ 改垂直 `ScrollView` + 每列獨立橫向滾動。

驗證：`:feature-tv:lintDebug` / `:app:assembleDebug` / `:app:lintDebug` 全過；grep 靜態審查四要點全數通過（按鍵處理 100% ACTION_DOWN 過濾、零 `setOnTouchListener`、零裸 `CoroutineScope`）。實機按鍵驗證由 T020 執行。