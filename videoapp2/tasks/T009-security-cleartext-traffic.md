---
id: T009
project: videoapp2
source_project: videoapp2
title: 安全性：關閉明文流量、加入網路安全設定檔
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: medium
type: security
status: done
created: 2026-12-15
updated: 2026-12-15
estimate: 1 天
depends_on: []
github_issue: ""
---

## 目標

將 `AndroidManifest.xml` `android:usesCleartextTraffic` 設為 `false`，並加入網路安全設定檔（Network Security Config），僅對特定站源域名允許明文 HTTP（如有需求），提升網路傳輸安全性。

## 背景

`AndroidManifest.xml` 第 20 行 `android:usesCleartextTraffic="true"` 允許明文 HTTP 流量，有被中間人攻擊風險。TVBox 站源可能使用 HTTP，但應透過網路安全設定檔針對特定域名開放，而非全域開放。

## 驗收標準

- [ ] `AndroidManifest.xml` `android:usesCleartextTraffic` 改為 `false`
- [ ] 新增 `android/app/src/main/res/xml/network_security_config.xml`
- [ ] `AndroidManifest.xml` `<application>` 加入 `android:networkSecurityConfig="@xml/network_security_config"`
- [ ] 網路安全設定檔預設禁止明文流量，僅對配置的站源域名開放明文（可選）
- [ ] HTTPS 站源（如 GitHub API、紅果 API）正常存取
- [ ] 本地建置與運行正常

## 產出

- 修改 `android/app/src/main/AndroidManifest.xml`
- 新增 `android/app/src/main/res/xml/network_security_config.xml`

## 備註

- 優先級 P2：安全性加固，符合 Android 安全最佳實踐。
- targetSdk 34 下需同步檢查 `READ_MEDIA_VIDEO` 等儲存權限相容性。
