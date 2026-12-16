---
id: T002
project: videoapp2
source_project: videoapp2
title: 修正 release.yml 建立 Release 改用 secrets.GITHUB_TOKEN
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: high
type: bugfix
status: done
created: 2026-12-15
updated: 2026-12-15
estimate: 半天
depends_on: []
github_issue: ""
---

## 目標

修正 `.github/workflows/release.yml` 建立 GitHub Release 時使用的權杖，改為 GitHub Actions 內建的 `secrets.GITHUB_TOKEN`，確保具有 `contents: write` 權限能夠建立 Release 與上傳資產。

## 背景

`release.yml` 第 156 行：

```yaml
env:
  GITHUB_TOKEN: ${{ secrets.MY_GITHUB_TOKEN }}
```

`MY_GITHUB_TOKEN` 是為了查詢私有 repo 版本用的 Personal Access Token，未必具備 `contents: write` 權限，可能導致 `softprops/action-gh-release` 建立 Release 失敗。建立 Release 應使用 GitHub Actions 自動產生的 `${{ secrets.GITHUB_TOKEN }}`（預設有 `contents: write`）。

## 驗收標準

- [ ] `release.yml` 「Create GitHub Release」步的 `env.GITHUB_TOKEN` 改為 `${{ secrets.GITHUB_TOKEN }}`
- [ ] `MY_GITHUB_TOKEN` 僅保留用於版本檢查查詢（`env` 上層或相關步驟），不參與 Release 建立
- [ ] CI Release 流程能成功建立 GitHub Release 並上傳 APK 資產

## 產出

- 修改 `.github/workflows/release.yml`

## 備註

- 優先級 P0：Release 權限不足會導致發布流程中斷。
- `secrets.GITHUB_TOKEN` 是 GitHub Actions 預設提供，無需手動設定 Secrets。
