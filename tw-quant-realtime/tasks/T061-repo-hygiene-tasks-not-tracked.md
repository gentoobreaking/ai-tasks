---
id: T061-repo-hygiene-tasks-not-tracked
title: 任務書不進 code repo（symlink 誤追蹤修正）
status: done
depends_on:
- T060-makefile-binary-and-readme-usage
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17
---

## 問題（使用者指出）
「tasks 不應該被 push 到 code repo」。

## 根因
repo 根目錄的 `tasks` 是**符號連結**指向 `~/tasks/tw-quant-realtime/tasks`。
先前兩次 commit 使用 `git add -A`，把 symlink 彼端的任務書（tasks/T057、T058）
一併夾帶進版控。任務書屬於工作追蹤，不屬於產品程式碼。

## 修法（不 reset 已 push 的 commit）
- `git rm --cached tasks/T057-settings-retention-watch-defaults.md
  tasks/T058-alert-manual-delete.md`：只移除追蹤，檔案本體經由 symlink 仍可讀，
  未動到內容。
- `.gitignore` 新增 `/tasks`，避免再次誤提交（附註說明 symlink 關係）。

## 驗收
- [x] `git ls-files` 已無任何 tasks 項目；工作區 clean
- [x] `tasks/T057-*.md` 內容仍可由 symlink 正常讀取
- [x] `git ls-tree origin/main` 頂層已無 tasks 目錄
- [x] 已 push，未改寫歷史（前進式修正）

## 結案紀錄（2026-12-17）
- 修正完成；任務書统一放在 ~/tasks/<project>/tasks。