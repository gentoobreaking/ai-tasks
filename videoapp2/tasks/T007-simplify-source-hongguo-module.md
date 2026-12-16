---
id: T007
project: videoapp2
source_project: videoapp2
title: 將 source:hongguo 精簡為純資料適配器
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: medium
type: refactor
status: done
created: 2026-12-15
updated: 2026-12-15
estimate: 3 天
depends_on: []
github_issue: ""
---

## 目標

將 `source:hongguo` 模組精簡為純網路/解析適配器（實作 `SourceModuleContract`），將 UI 與本地儲存下放至 `shared` 或 `feature-*` 層，讓站源可熱插拔與獨立更新。

## 背景

`source:hongguo` 目前過於臃腫，同時包含：

- 網路 API 與資料模型（`HongguoApiClient`、`HongguoAuth`）
- UI Activity（`HongguoLoginActivity`、`HongguoRegisterActivity`、`HongguoAccountController`）
- Room 資料庫（`HongguoDatabase`、`HongguoFavoriteDao`、`HongguoReserveDao`）
- 安全儲存（`HongguoAccountStore`、`HongguoSessionKeeper`、`HongguoSessionBootstrap`）

站源模組理應只負責「將站源 API 轉為核心資料模型」，UI 與 DB 應下放到共用層，否則每個站源都要重複一套 UI/DB。

## 驗收標準

- [ ] `source:hongguo` 保留僅純資料適配器邏輯（API 呼叫、JSON 解析、轉為核心模型）
- [ ] UI Activity 移至 `feature-phone` / `feature-tv` 或 `shared`
- [ ] Room 資料庫與 DAO 移至 `shared/storage` 或對應站源共用儲存層
- [ ] 安全儲存（帳號/會話）移至 `shared/session` 或 `shared/security`
- [ ] 站源仍能正確註冊到 `SourceModuleManager` 並提供影片列表、詳情、播放地址

## 產出

- 重構 `android/source/hongguo/` 模組結構
- 移動相關檔案至 `shared/` 或 `feature-*` 模組
- 更新 `settings.gradle.kts` 依賴關係（如有變動）

## 備註

- 優先級 P2：提升站源可插拔性，減少重複建設。
- 重構期間需確保紅果站源的登入/註冊流程功能不中斷。
