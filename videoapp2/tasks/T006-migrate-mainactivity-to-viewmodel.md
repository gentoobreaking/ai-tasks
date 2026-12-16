---
id: T006
project: videoapp2
source_project: videoapp2
title: MainActivity 遷移至 ViewModel + lifecycleScope
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: high
type: refactor
status: done
created: 2026-12-15
updated: 2026-12-15
estimate: 2 天
depends_on: []
github_issue: ""
---

## 目標

將 `MainActivity.kt` 中直接建立 `CoroutineScope(Dispatchers.IO).launch` 的更新檢查與 APK 下載邏輯，遷移至 ViewModel 與 `lifecycleScope`，避免協程洩漏並提升可測試性。

## 背景

`MainActivity.kt` 直接使用 `CoroutineScope(Dispatchers.IO).launch` 執行：

- `AppUpdateManager.get().checkUpdate()`（版本檢查）
- `AppUpdateManager.get().downloadUpdate(downloadUrl)`（APK 下載）

這些協程未綁定 Activity 生命週期，Activity 銷毀後可能洩漏，且難以在單元測試中模擬。

## 驗收標準

- [ ] 新增 `MainViewModel`，持有 `updateInfo` 狀態（StateFlow/LiveData）
- [ ] 版本檢查與 APK 下載邏輯移至 ViewModel，使用 `viewModelScope` 或 `lifecycleScope`
- [ ] `MainActivity` 僅負責 UI 觀察與路由，不直接建立協程
- [ ] 裝置類型對話框、更新對話框、安裝對話框行為不變
- [ ] 本地建置成功，啟動流程正常

## 產出

- 重構 `android/app/src/main/kotlin/com/videoapp2/app/MainActivity.kt`
- 新增 `MainViewModel`（於 `app` 或 `shared` 模組）

## 備註

- 優先級 P1：避免協程洩漏，符合 Android 架構元件最佳實踐。
- 後續可進一步引入 UseCase / Repository 層，將業務邏輯從 ViewModel 中抽離。
