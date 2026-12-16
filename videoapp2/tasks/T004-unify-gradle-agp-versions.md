---
id: T004
project: videoapp2
source_project: videoapp2
title: 統一 Gradle Wrapper 與 AGP 版本
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: high
type: refactor
status: done
created: 2026-12-15
updated: 2026-12-15
estimate: 1 天
depends_on: []
github_issue: ""
---

## 目標

統一 Gradle Wrapper 與 Android Gradle Plugin (AGP) 版本，避免版本不相容導致建置失敗。

## 背景

- `android/gradle/wrapper/gradle-wrapper.properties`：Gradle **8.14.3**
- `android/gradle/libs.versions.toml`：AGP **8.1.4**

AGP 8.1.x 對應的 Gradle 建議區間約 8.0 ~ 8.4，Gradle 8.14.3 可能過新，導致 AGP 8.1.4 建置問題。

## 驗收標準

- [ ] 決定統一版本方向（AGP 8.5.0 + Gradle 8.7）
- [ ] 修改 `gradle-wrapper.properties` `distributionUrl` 為 gradle-8.7-all.zip
- [ ] 修改 `libs.versions.toml` `agp` 版本為 8.5.0
- [ ] 本地執行 `./gradlew :app:assembleDebug` 成功建置（已驗證：BUILD SUCCESSFUL）
- [ ] CI `ci.yml` / `release.yml` 能正常下載指定 Gradle 與 AGP

## 產出

- 修改 `android/gradle/wrapper/gradle-wrapper.properties`
- 如需要：修改 `android/gradle/libs.versions.toml`

## 備註

- 優先級 P1：版本不相容可能導致 CI 建置間歇性失敗。
- 若升級 AGP，需同步檢查 Kotlin 插件版本相容性（目前 Kotlin 1.9.23）。
