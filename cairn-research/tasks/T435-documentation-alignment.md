---
github_issue: N/A
title: 文件對齊（README 三語、known_gaps、SECURITY 聯絡方式）
type: docs
priority: medium
status: pending
depends_on:
- T433-coverage-threshold-t418-correction
- T434-config-env-alignment
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T435 - 文件對齊

## 目標
讓 README（英文／繁中／簡中）、`docs/known_gaps.md`、`SECURITY.md` 與實際程式碼、設定、測試結果一致，移除過時的 `[NEEDS VERIFICATION]` 與錯誤的基礎設施描述。

## 現狀分析
- `README.md` 仍寫 `PostgreSQL (+pgvector)`，但 `db/migrations/` 27 個 migration 沒有任何 vector 擴充或欄位。
- `README.md` 多處寫 MinIO / port 9000；`docker-compose.yml` 實際使用 Garage（S3 API 3900）。
- `README.md` 有 5 處 `[NEEDS VERIFICATION]`，其中「no CONTRIBUTING.md found」明顯錯誤（`CONTRIBUTING.md` 已存在）。
- `README.zh-CN.md` 與 `README.md` 的 Phase 4/KPI 段落數量不一致（11 vs 16），部分內容落後。
- `docs/known_gaps.md:64` 仍寫「Phase 3 總驗收（T-302/T-303/T-306/T-307）尚未執行」，但這些任務皆已 `done`。
- `docs/known_gaps.md:120` 仍寫「`thesis_claim_link` 目前無生產流程寫入」，與 T405/T406 已完成的事實矛盾。
- `SECURITY.md:17` 的聯絡信箱是 `security@cairn-research.example` 佔位。

## 實作計畫
1. README 三語同步：
   - 基礎設施改為 PostgreSQL 15 + Garage（S3 3900），移除 pgvector 與 MinIO/9000。
   - 環境變數改成 T434 的 `CAIRN_DSN` / `CAIRN_DB_*` / Telegram / S3 變數，補 `.env` 載入說明。
   - 移除所有 `[NEEDS VERIFICATION]`，改成已驗證事實或明確的「尚未實作」。
   - 更新測試數與覆蓋率（以 T433 實測為準）、CI badge（T428）、CONTRIBUTING 連結。
   - `README.zh-CN.md` 補齊 Phase 4/KPI/CLI 段落，與英文版結構對齊。
2. `docs/known_gaps.md`：
   - 更新 Phase 2/3 任務狀態（T-302/T-303/T-306/T-307 已完成）。
   - 移除 T404 段落中「無生產流程寫入」的過時描述，改連到 T405/T406。
   - 新增 coverage 現況、mypy baseline、S3/Gate 限制（依 T427/T433/T434 的結果）。
3. `SECURITY.md`：
   - 移除假 email；改為「請開 GitHub Security Advisory」或使用者提供的真實聯絡方式。
   - 確認支援版本、回報流程與實際 repo 一致。
4. 全域檢查：
   - `grep -R "NEEDS VERIFICATION\|MinIO\|pgvector\|security@cairn-research.example" README*.md SECURITY.md docs/known_gaps.md` 不得再有過時內容。
   - 檢查 README 內指令與 `engine/run.py` 的實際 CLI（T421-T423）一致。

## 驗收標準
- [ ] `README.md`、`README.zh-TW.md`、`README.zh-CN.md` 都不含 `[NEEDS VERIFICATION]`。
- [ ] 三語 README 都不含 MinIO/9000 或 pgvector 的錯誤描述；改為 Garage 3900 與 PostgreSQL 15。
- [ ] README 的環境變數、CLI 指令、測試/覆蓋率數字與 T433/T434 實測一致。
- [ ] `README.zh-CN.md` 的 Phase 4/KPI 段落與英文版對齊（至少涵蓋相同子命令）。
- [ ] `docs/known_gaps.md` 不再說 T-302/T-303/T-306/T-307 未執行，也不再說 thesis_claim_link 無生產寫入。
- [ ] `SECURITY.md` 不再有 `.example` 假信箱。
- [ ] 上述 grep 指令無過時命中；所有新增/修改連結可開啟。
- [ ] 文件修改不影響程式測試；`ruff` 通過。

## 備註
- 文件中的數字必須引用實際命令輸出，不可憑記憶填寫。
- `docs/` 是 symlink 到 `~/tasks/cairn-research/docs`，修改不會進 cairn-research commit；需在任務完成報告註明。
- 若使用者的真實 security 聯絡方式未知，寧可寫「請使用 GitHub Security Advisory」，不要留假信箱。
