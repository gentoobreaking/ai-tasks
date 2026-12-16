---
github_issue: N/A
title: 程式碼格式化與 lint 問題修復（ruff format 全專案）
type: fix
priority: medium
status: done
depends_on: []
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T419 - 程式碼格式化與 lint 問題修復

## 目標
修復所有 ruff 檢查發現的程式碼品質問題，使 `ruff check .` 與 `ruff format --check .` 全部通過，確保程式碼風格一致。

## 現狀分析
- 目前有 8 個檔案需要 ruff format 修復
- 主要問題：行長度超過 100 字元（E501）、未使用的 import/變數（F821/F841）
- 主要涉及檔案：engine/gateway/providers/ 等

## 實作計畫

### 步驟 1：執行 ruff check 識別所有問題
```bash
uv run ruff check .
```

### 步驟 2：自動修復可自動修復的問題
```bash
uv run ruff check --fix .  # 安全修復
uv run ruff check --fix --unsafe-fixes .  # 不安全修復（需人工確認）
```

### 步驟 3：執行 ruff format
```bash
uv run ruff format .
```

### 步驟 4：人工審核無法自動修復的問題
- 複雜的行長度問題可能需要重寫程式碼結構
- 未使用的變數/import 需手動確認是否真的不需要

## 驗收標準
- [ ] `uv run ruff check .` 全通過（0 error）
- [ ] `uv run ruff format --check .` 全通過（0 file would be reformatted）
- [ ] `uv run pytest -q`：0 failed、0 error（格式化後測試仍通過）

## 相關 commit
- 792a154 feat(T418)：格式化後所有新測試檔案已納入，ruff check/format 全通過
- dc3b643 docs(T417)：SECURITY.md 已格式化
- e11f0fe style(T419): 補提交 ruff format 遺漏的 8 個檔案（使 HEAD 上 `ruff format --check .` 全通過）

## 備註
- ruff format 通常安全，不會改變程式碼語意
- 重點關注 E501（行長度）與 F821/F841（未定義/未使用變數）
- 格式化後務必重新執行測試確認未引入錯誤