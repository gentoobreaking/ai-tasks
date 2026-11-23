# 已知缺口（PHASE1 T-109）

本文件記錄新聞/事件來源的已知缺口，由 T-109 調查結論更新。

## 付費新聞來源（決議 3：不接）

| 來源 | 缺口原因 | 替代方案 |
|------|---------|---------|
| 彭博新聞 (Bloomberg) | 付費訂閱，授權不明 | 改用合法免費 RSS 來源 |
| 路透社 (Reuters) | 付費訂閱，授權不明 | 改用合法免費 RSS 來源 |
| 其他付費財經新聞 | 付費訂閱，授權不明 | 改用合法免費 RSS 來源 |

## 歷史新聞回補

| 項目 | 缺口原因 | 替代方案 |
|------|---------|---------|
| RSS 歷史條目 | RSS 僅最近期條目，無歷史參數 | 走手動匯入（T-006） |
| 90 天以上重大訊息 | 官方 OpenAPI 僅當期 | 走手動匯入（T-006） |

## 條款不明來源

| 來源 | 狀態 | 說明 |
|------|------|------|
| 各新聞網站 | 待核驗 | 啟用自動化前須先確認 robots.txt 與授權條款；條款不明 → 停下回報 |

---

# Phase 0 已知缺口（T-008 指令 4、指令 5）

## 還原權值價格（close_adj）
| 項目 | 狀態 | 說明 |
|------|------|------|
| 除權息資料源 | **無** | TWSE OpenAPI 無除權息/股利 OpenAPI（`docs/data_sources/twse_tpex.md` 已確認）。T-005 `market.py` 僅產出 `close_raw`。 |
| `close_adj` Claim | **未產出** | 受控詞彙已列入 `MARKET_METRICS`，但無 parser 產出。Phase 0 無法算還原序列。 |
| 估值倍數（pe/pb/dividend_yield） | **退化用 close_raw** | `engine/metrics/registry.py:_price()` 優先吃 `close_adj`，缺時退化 `close_raw`。跨越除權息事件的本益比會失真，**屬已知缺口而非靜默錯誤**，文件已標記。 |

## 股數 / 股利 Claim
| 指標 | 缺口 Claim | 影響 |
|------|-----------|------|
| PB | `shares`（流通股數） | `engine/metrics/registry.py:calc_pb` 需 `shares`，受控詞彙無此 metric → 永遠 INSUFFICIENT_DATA。需 schema 擴展（Phase 2）或手動匯入（T-006）。 |
| Dividend Yield | `dividend_per_share` | 同上。TWSE 無 OpenAPI 股利資料源。 |

## INSUFFICIENT_DATA 的語意邊界
- T-007 parser：缺資料時產 `value_text='INSUFFICIENT_DATA'` Claim，入庫 `unit=NULL`，`value_num=NULL`（通過 `claim_value_chk`）。
- T-008 auto_verify：通過 schema 檢查（受控詞彙有、欄位齊全）但 `value_num=NULL` → 目前 **標記 VERIFIED**（Phase 0 暫時行為）。Phase 1 Validator (T-103 V01) 將改為嚴格拒絕數值 Claim 的 `unit=NULL`，並把 INSUFFICIENT_DATA Claim 直接寫 `status=INSUFFICIENT_DATA`。

## 待補文件
- `engine/metrics/registry.py` docstring 引用 `docs/conventions.md §11`（已完成）。
- T-008 PR 說明：衍生 Claim 落地選擇「僅輸出 + input_claim_ids」。
