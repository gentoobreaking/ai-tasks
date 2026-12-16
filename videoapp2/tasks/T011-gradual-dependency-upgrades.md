---
id: T011
project: videoapp2
source_project: videoapp2
title: 逐步升級 ExoPlayer→Media3、AGP、Kotlin
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: low
type: upgrade
status: done
created: 2026-12-15
updated: 2026-12-15
estimate: 1 週
depends_on: [T004]
github_issue: ""
---

## 目標

逐步將專案依賴升級至較新版本，包括 ExoPlayer 遷移至 AndroidX Media3、AGP 升級、Kotlin 升級，跟上 Android 生態。

## 背景

目前依賴版本偏舊：

| 元件 | 目前版本 | 建議目標 |
|------|---------|---------|
| AGP | 8.1.4 | 8.5+ / 8.6 |
| Kotlin | 1.9.23 | 1.9.x 最新或 2.0 |
| ExoPlayer | 2.18.1 | 遷移至 AndroidX Media3 |
| Room | 2.6.1 | 2.6.x 最新 |
| targetSdk | 34 | 關注 35/36 Google Play 要求 |

## 驗收標準

- [ ] AGP 升級至 8.5+，並與 Gradle Wrapper 版本相容（配合 T004）
- [ ] Kotlin 升級至 2.0（或保持 1.9.x 最新穩定版）
- [ ] ExoPlayer 評估遷移至 AndroidX Media3，或維持 2.18.1 並補齊安全修補
- [ ] Room 升級至 2.6.x 最新版
- [ ] 目標 SDK 版本評估提升（Google Play 2026 年要求 34+，需關注 35/36）
- [ ] 升級後全功能（播放、彈幕、下載、站源）正常運行

## 產出

- 修改 `android/gradle/libs.versions.toml`
- 修改 `android/gradle/wrapper/gradle-wrapper.properties`（如需）
- 如 ExoPlayer 遷移 Media3，修改相關播放程式碼（`shared/playbook/ExoPlayerManager.kt` 等）

## 備註

- 優先級 P3：生態升級，非緊急。
- 升級 AGP/Kotlin 後需驗證 Kapt（Room）、ViewBinding、DataBinding 等是否相容。
- ExoPlayer 遷移 Media3 涉及較大改動，建議分階段評估。
