---
id: T012
project: videoapp2
source_project: videoapp2
title: 使用 qist/tvbox 0821.json 作為內建 TVBox 站源
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: high
type: feature
status: done
created: 2026-12-15
updated: 2026-12-15
estimate: 半天
depends_on: []
github_issue: ""
---

## 目標

將專案內建的 TVBox 站源從硬編碼的 example.com JSON 替換為 qist/tvbox 0821.json，並透過 Android 資源 ID (R.raw) 讀取，使 APK 打包後內建站源配置。

## 背景

原 VideoApp.kt 將 TVBox 站源 JSON 字串硬編碼為 example.com，改為使用真實可用的 0821.json 站源配置。

## 驗收標準

- [ ] 0821.json 複製至 android/app/src/main/res/raw/tvbox_0821.json
- [ ] VideoApp.kt 透過 resources.openRawResource(R.raw.tvbox_0821) 讀取 JSON
- [ ] 註冊模組 ID 為 tvbox_0821，名稱為「TVBox 站源 (0821)」
- [ ] baseUrl 設為 https://raw.githubusercontent.com/qist/tvbox/master/
- [ ] 移除硬編碼的 example.com JSON 字串

## 產出

- 複製 android/app/src/main/res/raw/tvbox_0821.json
- 修改 android/app/src/main/kotlin/com/videoapp2/app/VideoApp.kt

## 備註

- 0821.json 為標準 TVBox 站源格式（包含 sites、parses、rules 等欄位），與專案 TvBoxSourceConfig 簡化格式略有差異，實際解析依賴 TvBoxHtmlParser 的 CSS 選擇器邏輯，可能需視站源 HTML 結構調整解析規則。
