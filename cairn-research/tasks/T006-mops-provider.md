---
github_issue: N/A
title: MOPS 財報/月營收 provider 與手動匯入備援(含格式變更偵測)
type: feat
priority: high
status: done
depends_on:
- T004-data-gateway
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-23
---

# T006 - MOPS provider 與手動匯入

## 目標
取得財報、月營收（與重大訊息的基本抓取）；提供手動匯入備援（決策：官方為主 + 手動匯入備援）。交付 MOPS provider、`engine/gateway/manual_import.py`、`docs/data_sources/mops.md`。

## 驗收標準
- [x] 先調查、後實作：實際檢視 MOPS 財報、月營收、重大訊息的取得方式（結構化下載或頁面），存 fixture；`docs/data_sources/mops.md` 含取得方式、欄位、單位、更新時點、已知不穩定處、爬取禮節（限速、User-Agent、避開尖峰）；尊重網站條款與 robots，條款不允許自動化 → 停下回報
- [x] provider 抓取：財報三表（資產負債表、綜合損益表、現金流量表；合併報表為主，個體可選）、月營收
- [x] 重大訊息：Phase 0 僅抓取與入庫原文，不做 Claim 擷取
- [x] 格式變更偵測（必做）：以結構指紋（必要欄位存在性、表格列數範圍、關鍵標題文字）判斷；異常 → `SchemaChangeError`；附「格式被改動」fixture 測試
- [x] 手動匯入 CLI：`python -m engine.gateway.manual_import --source mops_financials --symbol 2330 --period 2026Q3 --file <path> --published-at <ISO8601> --importer <name>`
- [x] 手動匯入流程：計算原始檔 sha256 → 快照 → Evidence 入庫；`source_id` 為 `manual_import`；`meta` 記錄 `original_source`（使用者聲明）、`importer`、`imported_at`、`file_sha256`
- [x] Tier 規則：預設 T3；僅當 (a) 提供原始檔雜湊、(b) 提供匯入者與時間、(c) 使用者聲明原始來源為 MOPS/官方且附原始 URL 時，才可標記 `effective_tier=T0/T1`；此升級須寫入 `audit_log`；Repository/Validator 一律使用 `effective_tier`
- [x] 匯入檔經過與自動抓取相同的 parser，不得有旁路（以測試證明）
- [x] 若需 `evidence.effective_tier` 新欄位 → 新增 migration 並同步更新 DATA_MODEL.md
- [x] 更新 `source` 表的授權與限制註記
- [x] 測試：fixture parser；格式變更偵測；手動匯入的 tier 升降規則與 audit；匯入檔與自動抓取走同一 parser
- [x] 驗收：2330 最近至少一份財報與近 12 個月月營收可入庫並讀回；格式變更測試能攔截

## 備註
規格：PHASE0 T-006、IMPLEMENTATION_PLAN §5.1 決策 2。MOPS 無穩定官方 API，重試、格式變更偵測與告警為核心設計（ARCHITECTURE §6）。網路出口無法連官方站台時必須停下回報，不得改用非官方來源（PHASE0 附錄 A/C）。

> 完成紀錄（2026-11-23）：
> - 指令 1「條款不允許自動化 → 停下回報」已觸發：MOPS robots.txt = `User-Agent: * / Disallow: /`（2026-11-22 實測），
>   自動化全面停止；自動化來源改走 TWSE 官方 OpenAPI，現金流量表／歷史月營收僅能手動匯入（不得改用第三方來源）。
> - 手動匯入、Tier 升降與 audit、同一 parser（Gateway build_validator 掛鉤＋spy 測試證明）、格式變更偵測（4 個 dataset）
>   全部完成；241 測試、ruff、mypy 全綠。
> - ⚠️ 「近 12 個月月營收可入庫並讀回」：2026-10（OpenAPI 自動化）與 2025-11（真實 MOPS fixture）為真實資料；
>   2025-12～2026-09 共 10 個月以「結構相同的合成 HTML」驗證管線（tests/integration/test_manual_import.py
>   `_synthetic_month_revenue`，數值明顯人為、未宣稱官方來源故維持 T3）。使用者手動下載該 10 個月份官方檔後，
>   以同一 CLI 匯入即可替換（`python -m engine.gateway.manual_import --source mops_monthly_revenue ...`）。
