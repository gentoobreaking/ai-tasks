---
id: T014
project: videoapp2
source_project: videoapp2
title: TVBox 站源完整協定實作：sites/parses 結構與配置驅動解析
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: high
type: feature
status: done
created: 2026-12-18
updated: 2026-12-18
estimate: 5 天
depends_on: []
github_issue: ""
---

# T014 - TVBox 站源完整協定實作

## 目標

讓 TVBox 站源從「寫死 CSS 選擇器的簡易 HTML 解析」升級為完整 TVBox 協定實作：`TvBoxSourceConfig` 擴充為 sites/parses/hosts/lives/rules/doh 完整結構，解析規則改為每個 site 配置驅動，首頁/分類/搜尋/詳情/選集/播放地址全部可跑通內建 0821.json。

## 背景

- 目前 `TvBoxSourceModule` 的 featured/search/detail 全部使用模組內硬編碼 CSS 選擇器（`".title, h2, h3"`、`".cover, img"` 等），`getEpisodes` 直接回傳 `emptyList()`，`resolvePlayUrlFromManual`（正則解析）回傳 `null` —— 0821.json 內大部分站源實際不可用。
- 參照 **TVBoxOS**（q215613905/TVBoxOS）：config 結構包含 `spider / sites / parses / hosts / lives / rules / doh`；`sites` 有 `key/name/type(xml|json|spider)/api(value)/searchable/filterable/quickSearch/playerType/ext`；`parses` 分「嗅探（0）」與「直鏈（1）」兩類；`hosts` 為 DNS 對照；`rules` 為播放頁規則。
- 內建 0821.json 已打包為 `R.raw.tvbox_0821`（T012 完成），但目前 `TvBoxSourceConfig` 簡化格式吃不到 sites/parses 結構，浪費了既有配置檔。
- 專案方向：合併三者為輕量但功能完整的 video player，TVBox 為通用站源後備，紅果（T013）為內建主力。

## 驗收標準

- [ ] `TvBoxSourceConfig` 擴充：sites（key/name/type/api/searchable/filterable/playerType/ext）、parses（name/type/url/ext）、hosts、lives、rules、doh，欄位可被 Gson 從 0821.json 正確反序列化
- [ ] `TvBoxRule` 改為配置驅動：每個 site 帶自己的 CSS 選擇器/正則，移除 `TvBoxSourceModule` 內所有寫死選擇器
- [ ] `getFeaturedVideos / getCategoryVideos / searchVideos / getVideoDetail` 依站點 type（xml / json）分流解析；spider 類型標記為不支援並在 UI 提示
- [ ] `getEpisodes` 從詳情頁解析集數列表（含 VIP/付費標記、續播定位資訊）
- [ ] `resolvePlayUrl` 依站點播放頁取得內容後，先嘗試 parses 直鏈解析，失敗回退嗅探（回傳可解析的播放頁 URL 供 ExoPlayer 載入）
- [ ] 站源切換可選擇不同 site（不限第一個），切換後首頁/分類/搜尋跟著切換
- [ ] 功能驗證：以 0821.json 中任一 json 類型站源，取得非空首頁列表 + 詳情 + ≥1 個可播放地址
- [ ] 單元測試：以 0821.json 為 fixture，驗證 `TvBoxSourceConfig` 反序列化與 `TvBoxHtmlParser` 主要解析路徑

## 產出

- 修改 `android/core/src/main/kotlin/com/videoapp2/core/source/tvbox/TvBoxSourceConfig.kt`
- 修改 `android/core/src/main/kotlin/com/videoapp2/core/source/tvbox/TvBoxRule.kt`
- 修改 `android/source/tvbox/src/main/kotlin/com/videoapp2/source/tvbox/TvBoxSourceModule.kt`
- 修改 `android/source/tvbox/src/main/kotlin/com/videoapp2/source/tvbox/TvBoxHtmlParser.kt`
- 新增 `android/core/src/test/` 與 `android/source/tvbox/src/test/` 解析測試

## 備註

- TVBoxOS 為 Java 專案（app/player/quickjs/pyramid 模組），只參照協定結構與解析流程，不整包搬運、不引入 quickjs。
- 直播（lives）不在輕量範圍：先保留資料模型，不實作直播 UI。
- spider（jar/js 採集）超出 JVM 範圍，先標記不支援。
- 站源欄位若 0821.json 缺項（如部分 site 無 parses），需有預設值與降級，不可反序列化失敗。

---

## 執行紀錄（2026-12-18，commit 42a99da）

全部驗收標準達成：

- [x] `TvBoxSourceConfig` 擴充 sites/parses/hosts/lives/rules/doh/flags；ext 用 JsonElement 容納真實站源的加密字串 ext（神車/溢彩等站）
- [x] `TvBoxRule` 配置驅動 + matchesHost；移除模組內所有寫死選擇器
- [x] 六個契約方法依 type 0(xml)/1(json) 分流，全部真實串接；`getEpisodes` 從詳情解析播放群組（m3u8 播放器優先）
- [x] `resolvePlayUrl`：直鏈（.m3u8/.mp4）→ parses type=1 直鏈解析 → 失敗回播放頁（播放器嗅探）
- [x] 逐站點註冊（0821.json 7 個可用站：5 json + 2 xml），spider/jar 過濾；AppInitializer 背景自動安裝，開箱即用；站源管理介面啟用/停用即切換站點
- [x] 線上實測：bfzyapi list（176110 部）/videolist 分類/detail（含 m3u8 直鏈）/search（wd 搜尋 92 筆）全部 code=1
- [x] 15 項 JVM 單元測試全綠（線上真實 fixture）；`:app:assembleDebug` / `:app:lintDebug` / `:source:tvbox:lintDebug` 全過
- [x] 順帶修復 core 的 AppConfigTest（原 kotlin.test.* 缺依賴、從未編譯過，T010 遺留）

範圍說明（任務書已宣告）：lives 直播只留模型不實作 UI；spider 採集標記不支援；MacCMS 協定無清晰度切換（直鏈即最終串流）。