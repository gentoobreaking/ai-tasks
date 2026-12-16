---
id: T008
project: videoapp2
source_project: videoapp2
title: 啟用 R8/ProGuard 與補上混淆規則
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: medium
type: performance
status: done
created: 2026-12-15
updated: 2026-12-15
estimate: 2 天
depends_on: []
github_issue: ""
---

## 目標

為 Release 組建開啟 R8/ProGuard 縮減與混淆，並補上 ExoPlayer、Room、Gson、FileProvider 等必要的保留規則，縮小 APK 大小並提升反編譯難度。

## 背景

`android/app/build.gradle.kts` `release` 建構型別目前 `isMinifyEnabled = false`，且沒有 `proguard-rules.pro`。ExoPlayer、Room、Gson 在不混淆下 APK 較大且容易被反編譯。

## 驗收標準

- [ ] `app/build.gradle.kts` `release` 設定 `isMinifyEnabled = true`
- [ ] 新增 `app/proguard-rules.pro`，包含 ExoPlayer、Room、Gson、OkHttp、FileProvider 等保留規則
- [ ] `build.gradle.kts` `proguardFiles` 指向新增的規則檔
- [ ] Release APK 可正常簽名建置並安裝運行
- [ ] APK 體積較未開啟時有所縮減

## 產出

- 修改 `android/app/build.gradle.kts`
- 新增 `android/app/proguard-rules.pro`

## 備註

- 優先級 P2：建置品質與安全性加固。
- 開啟混淆後需測試反射/註解相關功能（Room Entity、Gson 序列化、ExoPlayer TrackSelector）是否正常。
