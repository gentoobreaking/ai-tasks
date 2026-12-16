---
id: T005
project: videoapp2
source_project: videoapp2
title: 重構 VideoApp.kt：拆分初始化邏輯、移除硬編碼站源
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

拆分 `VideoApp.onCreate()` 的 God Object 初始化邏輯（200 行一手包辦所有 Manager 初始化與站源註冊），並將硬編碼的站源資訊移出 Application 類別。

## 背景

`android/app/src/main/kotlin/com/videoapp2/app/VideoApp.kt` `onCreate()` 負責：

- SessionManager / FavoriteManager / ProgressManager / AppPreferences 初始化
- ContentRepository / ApiClient / PlayerRepositoryImpl / ExoPlayerManager / DownloadManager / ApkDownloader 初始化
- SourceModuleManager 初始化與 TvBoxSourceModule 工廠
- GitHubSourceModuleUpdateChecker / SourceModuleUpdateManager 初始化
- GitHubAppUpdateChecker / AppUpdateManager 初始化（含 `gentoobreaking/videoapp2` repo 名稱硬編碼）
- 硬編碼註冊 5 個站源（guotv、adult_source_01/02、tvbox_example、hongguo），包含 repo URL、TVBox 範例 JSON、紅果 API 域名

這使得 Application 過於臃腫、難以測試，且站源資訊不應寫死在 Application 裡。

## 驗收標準

- [ ] 建立 `AppInitializer`（或對應的模組化初始化類別），將 `VideoApp.onCreate()` 拆分為職責單一的初始化步驟
- [ ] 站源註冊資訊從 `VideoApp.kt` 移出，改從遠端設定檔或資源檔載入
- [ ] `VideoApp.onCreate()` 行數顯著減少，僅負責協調各初始化器
- [ ] 本地建置成功，App 啟動行為不變

## 產出

- 重構 `android/app/src/main/kotlin/com/videoapp2/app/VideoApp.kt`
- 新增 `AppInitializer` 或對應初始化類別（於 `app` 或 `core` 模組）
- （選補）站源設定檔範例（JSON / 資源檔）

## 備註

- 優先級 P1：降低耦合度，提升可測試性與可維護性。
- 後續可依需求引入輕量 DI（如 Koin）進一步減少單例 `Manager.get()` 鏈式呼叫。
- 內建tvbox源使用https://github.com/qist/tvbox/blob/master/0821.json
