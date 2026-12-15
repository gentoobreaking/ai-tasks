---
github_issue: N/A
title: 全量回填歷史 thesis_claim_link（為既有 thesis_version 補寫支持/反對 Claim 連結）
type: fix
priority: medium
status: done
depends_on:
- T405-thesis-claim-link-production-flow
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T406 - 全量回填歷史 thesis_claim_link

## 完成摘要
為所有現有 `thesis_version` 版本補寫 `thesis_claim_link`（結論 ↔ 證據連結 + stance），解除歷史資料的 Evidence Coverage 結構性缺口。提供 CLI 入口 `cairn thesis backfill-claim-links`，可選 `--symbol` 與 `--as_of` 範圍，冪等執行。

變更重點：
- `engine/store/repository.py`：
  - 新增 `backfill_thesis_claim_links(*, as_of, symbol=None)` 方法：為 as_of 當時可見的所有 thesis 版本，補寫該 symbol 下 `status='VERIFIED'` 且 `published_at <= 版本 as_of` 的 Claim 連結，stance 預設為 `'context'`（歷史資料無法判定支持/反對）；使用 `link_thesis_claims`（`ON CONFLICT DO NOTHING`），冪等；回傳統計 `{"theses", "versions", "links"}`。
  - `get_theses` 的 `symbol` 參數改為可選（`None` 取得全部）。
- `engine/thesis/run.py`：
  - 新增 `backfill-claim-links` CLI 子命令（`--symbol` / `--as-of`），輸出回填統計。
- `tests/integration/test_thesis_claim_link_backfill.py`（新檔）：
  - `test_backfill_writes_claim_links_with_context_stance`：驗證回填寫入 stance='context'。
  - `test_backfill_is_idempotent`：驗證重複執行不重複寫入。
  - `test_backfill_symbol_filter`：驗證 `--symbol` 篩選。
- `docs/known_gaps.md`：更新 Evidence Coverage 接線說明（T-405/T-406）。

## 驗收結果
- [x] `uv run pytest -q`：0 failed、0 error（522 passed、170 skipped；新增 3 測試）
- [x] `uv run ruff check .` 全通過；`ruff format` 無異動
- [x] `backfill_thesis_claim_links` 方法已實作
- [x] `backfill-claim-links` CLI 子命令已實作
- [x] 測試驗證回填寫入、stance='context'、冪等、symbol 篩選與 as_of 過濾
- [x] `docs/known_gaps.md` 更新 Evidence Coverage 接線說明
- [x] commit 訊息 `fix(T406): ...`

## 相關 commit
- `446aa77` fix(T406): 全量回填歷史 thesis_claim_link（cairn thesis backfill-claim-links）

## 備註
歷史版本的 stance 預設為 'context'（最保守），因為既有欄位無法判定支持/反對。後續如有明確矛盾偵測結果，可由 `reassess_thesis`（T-405）覆寫為 'contradicts'。CLI 需設定 `CAIRN_DSN` 環境變數才能連接實際資料庫。
