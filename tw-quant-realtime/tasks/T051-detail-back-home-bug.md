---
github_issue: N/A
title: 修正個股頁「← 回首頁」跳到分類頁的 bug
type: fix
priority: high
status: done
depends_on:
- T014-asset-detail
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17
---

# T051 - 回首目 bug

## 需求
個股頁（含各 tab：overview/dividends…）按「← 回首頁」跳到
`#/category/direction/`（分類殘留狀態），應回首頁 `#/`。

## 驗收標準
- [ ] 重現並定位（lastCategory 殘留 → minimalHeader backHref 誤用）
- [ ] 修正後所有詳情 tab 的回首目皆到 #/
- [ ] node --check + 瀏覽器實測（含直接深鏈 #/detail/xxx/dividends）

## 結案紀錄（2026-12-17）
- 回首目 bug 修正（3a3e11b）：renderDetail 的 back 改回 #/，深鏈/持股進入不再跳去分類頁。
