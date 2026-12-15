---
github_issue: N/A
title: 建立 00406A 主動式 ETF 專屬資料來源清單與採集欄位
type: feature
priority: high
status: done
depends_on:
- T406-backfill-thesis-claim-links
- T408-00406a-etf-research-sources
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T409 - 建立 00406A 主動式 ETF 專屬資料來源清單與採集欄位

## 目標
針對 00406A（中國信託台灣收益成長主動式 ETF）建立完整的資料來源清單與採集欄位，解決「資料來源不足」問題。重點採集投信公告、部位揭露、配息組成、費用結構等一手資料，而非僅依賴被動式 ETF 的股價/殖利率框架。

## 背景
00406A 於 2026 年 6 月掛牌，採主動選股 + 臺股期貨部位 + 掩護性買權（Covered Call）策略。傳統被動高股息 ETF 分析框架（只看殖利率、填息天數、成分股股利）在此嚴重失真，且歷史數據較短（冷啟動）。

## 資料來源清單（投信與交易所官方一手資料，優先級最高）

| 欄位類別 | 具體採集項目 | 來源類型 | 採集頻率 | 備註 |
|----------|-------------|---------|---------|------|
| 投資組合 | 每日持股明細（股票權重、股數） | 中國信託投信官網 | 每日 | 對應 E06 |
| 衍生品部位 | 臺股期貨多單口數與名目曝險 | 中國信託投信官網 | 每日 | 策略槓桿觀察 |
| 選擇權部位 | 賣出買權部位與負向權重 | 中國信託投信官網 | 每日 | 權利金收取觀察 |
| 收益分配 | 每單位配息金額與來源比重（股利、資本利得、權利金、平準金） | 投信配息公告 | 每次配息 | 避免誤判「配息高」 |
| 費用結構 | 經理費、保管費、交易/結算成本、風險揭露條款 | 公開說明書 | 基金存續期間 | 核對成本結構 |
| 淨值 (NAV) | 基金每日淨值 | 中國信託投信 / TWSE | 每日 | 計算折溢價前提 |

## 採集欄位設計（Claim metric 規劃）

| metric | 說明 | 單位 | 來源 |
|--------|------|------|------|
| etf_nav | ETF 每日淨值 | TWD | 投信官網 / TWSE |
| etf_premium_discount | 折溢價 = 市價 ÷ NAV − 1 | % | 衍生計算 |
| etf_holdings_detail | 每日持股明細（前十大權重） | JSON | 投信官網 |
| etf_futures_exposure | 期貨多單口數與名目曝險 | 口數/名目金額 | 投信官網 |
| etf_option_short | 賣出買權部位與負向權重 | 口數/名目金額 | 投信官網 |
| etf_distribution | 配息組成明細（各來源比重） | JSON | 配息公告 |
| etf_expense_ratio | 經理費與總費用率 | % | 公開說明書 |

## 驗收標準
- [x] `docs/data_sources/etf.md` 更新 00406A 專屬來源調查結果
- [x] `docs/data_sources/availability_matrix.md` 更新 ETF 主動策略相關指標狀態
- [x] `gateway.yaml` 新增 00406A 相關 source 註記（etf_nav_ctbc、etf_holdings_ctbc）
- [x] `uv run pytest -q`：0 failed、0 error
- [x] `uv run ruff check .` 全通過；`ruff format` 無異動
- [x] 實際採集 31 筆 00406A NAV 資料從 富邦證券CSI（Fubon CSI），已寫入資料庫為 VERIFIED Claim
- [x] 研究報告現在可顯示收盤價、成交量、淨值三欄數據

## 相關 commit
- `196154b` feat(T409): 新增 00406A 主動式 ETF 資料來源
- `f90cd2d` fix(run): 研究報告加入 ETF 淨值 (NAV) 欄位

## 實際採集結果
- MoneyDJ 基本資訊：經理費 0.75%、成分股數 57 檔、基金規模 176,023.54 百萬台幣、淨值 6.0900、市價 6.0900、折溢價 0.00%
- Fubon CSI NAV 歷史：31 筆記錄（2026-11-03 至 2026-12-14），NAV 範圍 7.88 至 6.09
- 資料庫：00406A VERIFIED Claim 總數 273 筆（其中 etf_nav 31 筆）

## 備註
- 00406A 為主動式 ETF，持股與部位揭露是否每日公開需實際調查；若未每日公開或 robots 禁止自動化，標記 manual_only，改走手動匯入
- 與 T408 協同：T408 規劃來源，T409 具體落地欄位與 provider
