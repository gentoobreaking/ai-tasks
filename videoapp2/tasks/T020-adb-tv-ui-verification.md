---
id: T020
project: videoapp2
source_project: videoapp2
title: ADB 實機四核心頁面 TV UI 驗證流程與截圖自動化
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: high
type: quality
status: in-progress
created: 2026-12-18
updated: 2026-12-18
estimate: 3 天
depends_on: [T015, T016]
github_issue: ""
---

# T020 - ADB 實機四核心頁面 TV UI 驗證

## 目標

依 `AGENTS.md` 階段三，建立 ADB 實機/模擬器 TV UI 驗證流程：針對 `TvHomeActivity`、`TvPlayerActivity`、`TvDownloadActivity`、`TvSourceManagerActivity` 四個核心頁面，執行按鍵操作並以 `uiautomator dump` 的 `focused="true"` 節點與 `screencap` 截圖比對，產出可追溯的驗證報告。

## 背景

- 目前專案無任何自動化/半自動化 UI 驗證證據；TV 焦點行為只能靠人工操作，無法回歸。
- `AGENTS.md` 階段二要求 CLI 驗證（`./gradlew :feature-tv:lintDebug :app:lintDebug` 與 `:feature-tv:testDebugUnitTest`），階段三要求實機驗證並逐次比對 dump/screencap。
- T015（靜態修正）與 T016（播控浮層）完成後，本任務執行全流程驗證，確認修正在實機生效。

## 驗收標準

- [ ] 驗證前置：`adb devices` 有可用裝置（Android TV 實機或 API 34 TV 模擬器，1080p），debug APK 已安裝
- [ ] CLI 驗證通過（T015 完成後重跑）：`./gradlew :feature-tv:lintDebug :app:lintDebug`、`./gradlew :feature-tv:testDebugUnitTest`
- [ ] `TvHomeActivity`：啟動預設焦點落在預期元素；DPAD 上下左右焦點移動不卡死/不跳離；進入播放器成功
- [ ] `TvPlayerActivity`：叫出/收起控制列；左右快進退 10 秒；切換集數；彈幕開關；兩段式返回（面板→播控→退出）順序正確
- [ ] `TvDownloadActivity`：任務列表焦點上下移動；暫停/繼續/刪除可 DPAD 完成，操作後焦點留在列表
- [ ] `TvSourceManagerActivity`：站源列表切換；新增站源輸入框焦點進出（DPAD 移入/移出）；開關切換即時生效
- [ ] 每次按鍵操作後，同時收集 `uiautomator dump`（記錄 `focused="true"` 節點）與 `screencap` PNG，統一存至 `android/app/build/reports/tv-ui-verify/`
- [ ] 產出驗證報告（通過/失敗項、截圖連結、異常 dump），失敗項開 issue 追蹤並掛回本任務或後續任務

## 產出

- 新增驗證腳本或步驟文件（建議 `android/scripts/` 或 `docs/`），例如 `verify-tv-ui.sh`（adb 按鍵 + dump + screencap 收集）
- `android/app/build/reports/tv-ui-verify/`（報告與截圖，gitignore 由既有 build 目錄規則覆蓋）
- 驗證報告一份（Markdown）

## 備註

- 無實機時至少以 Android TV 模擬器（API 34、1080p、no skin 變體可跑 uiautomator）完成；仍無法執行時於報告記錄阻礙與待補。
- 按鍵事件用 `adb shell input keyevent DPAD_UP/DOWN/LEFT/RIGHT/CENTER/BACK` 模擬。
- 截圖 `adb exec-out screencap -p > file.png`；dump `adb shell uiautomator dump && adb pull`。
- 焦點比對重點：「按一次只觸發一次」（去抖動）、「焦點不被非同步更新打掉」（焦點保護）—— 兩者為 T015 的核心回歸點。

---

## 執行紀錄（2026-12-19，commit 158442e）

**已交付**

- [x] `android/scripts/verify-tv-ui.sh`：四核心頁面按鍵驗證腳本（`input keyevent` + `uiautomator dump` 取 `focused="true"` + `exec-out screencap` 截圖，產出帶焦點節點的 REPORT.md）
- [x] `docs/tv-ui-verification-runbook.md`：逐按鍵預期與判據（TvHome 預設焦點/移動/兩段式退出、TVBox 匯入焦點進出、Download 就地更新保焦點、Player 播控/面板/返回層級、播放完畢自動連播）
- [x] 靜態報告：`android/app/build/reports/tv-ui-verify/20261219-static/REPORT.md`（AGENTS.md 階段二 CLI 驗證全過＋四要點複核＋阻礙記錄）
- [x] 過程發現並修復的 TV 可用性問題：Manifest 補 `LEANBACK_LAUNCHER`、`leanback`/`touchscreen` 宣告 `required=false`（修復前 Android TV 啟動器看不到本 app）；已驗證進入 packaged manifest

**未完成（阻塞：環境無裝置）**

- [ ] 四頁面逐按鍵實測（`adb devices` 無裝置；SDK 未安裝系統映像與 emulator 二進制，無法啟動模擬器）

**續作方式**：連接 TV 或安裝 TV 模擬器後執行
`cd android && ./scripts/verify-tv-ui.sh --install`，於本目錄產出新時間戳報告並逐項核對。