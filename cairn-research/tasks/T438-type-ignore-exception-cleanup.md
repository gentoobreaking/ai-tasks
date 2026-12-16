---
github_issue: N/A
title: "type: ignore 與 except Exception 收斂（engine 43／tests 57／21 處）"
type: refactor
priority: medium
status: pending
depends_on:
- T427-mypy-gate-remediation
- T436-dead-code-cleanup
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T438 - type: ignore 與 except Exception 收斂

## 目標
降低 `type: ignore` 與過寬 `except Exception` 的數量，讓剩餘豁免都有明確錯誤碼與理由，避免型別與錯誤處理債務繼續累積。

## 現狀分析
2026-12-16 實測：
- `type: ignore`：`engine` + `control_plane` **43** 處、`tests` **57** 處，合計 100。
- `except Exception`：`engine` + `control_plane` + `tests` **21** 處。
- 無裸 `except:`。
- 不少 tests 直接存取 `repo._conn`，需要 ignore；部分 `except Exception` 是 CLI 邊界的最後防線，但也有可收斂的內部邏輯。
- `pyproject.toml` 的 mypy strict 已啟用 `warn_unused_ignores`，但未限制 ignore 必須帶錯誤碼。

## 實作計畫
1. 先處理 T436 刪除/移動的檔案，避免對已刪除程式碼做白工。
2. `type: ignore`：
   - 全部改為帶錯誤碼的形式，例如 `# type: ignore[attr-defined]`。
   - 每一處保留的理由需具體（為何無法型別安全）；能用 `cast`、Protocol、TypedDict、public accessor 解決的就移除。
   - tests 的 `_conn` 存取改用 `Repository` 公開方法或測試 helper；真的需要時集中在一處 helper。
3. `except Exception`：
   - 內部邏輯改成捕捉具體例外（`psycopg.Error`、`httpx.HTTPError`、`ValueError`、`OSError` 等）。
   - CLI/worker 最外層保留的 catch-all 需加 `# noqa: BLE001` 與註解，說明「邊界層不得讓例外逃逸」。
   - 不得把錯誤吞掉後回傳成功；至少印出/記錄錯誤並回傳非 0。
4. 在 `pyproject.toml` 或 `ruff` 設定中加入 `BLE` 規則（若尚未啟用），讓新的裸 `except Exception` 被 lint 抓到；若啟用造成大量既有錯誤，先針對 engine/control_plane 設定。
5. 補一個靜態檢查腳本或 CI step（可由 T428 加入）：`grep` 檢查 `type: ignore` 是否含錯誤碼。

## 驗收標準
- [ ] `engine` + `control_plane` 的 `type: ignore` 降至 ≤20 處，且全部帶 `[錯誤碼]`。
- [ ] `tests` 的 `type: ignore` 降至 ≤30 處，且全部帶 `[錯誤碼]`。
- [ ] `except Exception` 降至 ≤10 處；每一處都有 `# noqa: BLE001` 與具體理由註解。
- [ ] 沒有把例外吞掉後回傳成功的情況；新增/修改的錯誤路徑有測試斷言非 0 或錯誤訊息。
- [ ] `uv run mypy engine` 回傳 0；`ruff check .` 通過。
- [ ] `uv run pytest -q`：0 failed、0 error。
- [ ] CI 有檢查 `type: ignore` 格式的 step（或等價 script）。

## 備註
- 不追求 0 豁免；某些第三方 stub 缺失或動態介面確實需要 ignore，但要可解釋。
- 若 `BLE` 規則造成既有程式碼大量失敗，先只對 `engine/services`、`control_plane` 啟用，再逐步擴大。
- 與 T427 的 baseline 互動：清除 ignore 後同步降低 mypy override 的錯誤數。
