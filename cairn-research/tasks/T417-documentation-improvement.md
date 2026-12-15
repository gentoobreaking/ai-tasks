---
github_issue: N/A
title: 建立 CONTRIBUTING.md 與 CHANGELOG.md 文件
type: docs
priority: medium
status: done
depends_on: []
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T417 - 建立 CONTRIBUTING.md 與 CHANGELOG.md 文件

## 目標
補足專案缺失的文件：CONTRIBUTING.md（貢獻指南）與 CHANGELOG.md（變更記錄），使新貢獻者能快速上手，並讓版本變更可追溯。

## 現狀分析
- 專案沒有 CONTRIBUTING.md，新貢獻者無法得知開發流程、程式碼規範、PR 提交方式
- 專案沒有 CHANGELOG.md，版本變更歷史無法追溯
- 專案沒有 SECURITY.md，安全漏洞回報流程不明確

## 實作計畫

### 步驟 1：建立 CONTRIBUTING.md
- 專案簡介與開發環境設定
- 程式碼規範（ruff, mypy, pytest）
- Git 提交規範（commit message 格式）
- PR 流程與審核流程
- 測試執行方式

### 步驟 2：建立 CHANGELOG.md
- 從 git log 提取歷史變更
- 按版本號分組（v0.1.0, v0.1.1...）
- 每個版本列出新增、修改、修復的項目

### 步驟 3：建立 SECURITY.md（選擇性）
- 安全漏洞回報流程
- 安全聯絡方式

## 驗收標準
- [ ] CONTRIBUTING.md 建立完成，內容完整
- [ ] CHANGELOG.md 建立完成，涵蓋主要版本變更
- [ ] 文件內容與專案實際狀態一致
- [ ] 所有文件使用繁體中文撰寫

## 相關 commit
- 5e6fb50 docs(T417): 新增 CONTRIBUTING.md 與 CHANGELOG.md
- T417-SECURITY: 新增 SECURITY.md 安全政策文件

## 備註
- 此任務不涉及程式碼變更，僅文件建立
- 可與其他任務並行執行