---
github_issue: N/A
title: Data Gateway 框架(engine/gateway/core.py,唯一對外資料入口)
type: feat
priority: high
status: done
depends_on:
- T003-repository-api
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T004 - Data Gateway 框架

## 目標
所有對外資料請求的單一入口，負責抓取、快照、限速、重試、快取、來源登錄與時間戳。交付 `engine/gateway/core.py`、`engine/gateway/provider.py`（介面）、`engine/gateway/snapshot.py`、`engine/gateway/ratelimit.py`、`gateway.yaml`。

## 驗收標準
- [x] Provider 介面（Protocol）：`source_id`、`fetch(req: FetchRequest) -> list[RawDocument]`、`detect_schema_change(doc: RawDocument) -> SchemaCheck`
- [x] `RawDocument` 含 `source_url`、`content: bytes`、`content_type`、`published_at`（無法取得必須明確標記 `published_at_estimated=True`）、`retrieved_at`（系統時鐘 UTC）、`period_start`、`period_end`、`meta`
- [x] 流程：sha256 → 快照上傳 Object Storage（key 規則 `snapshots/{source_id}/{yyyy}/{mm}/{content_hash}`）→ 呼叫 `Repository.put_evidence`
- [x] `published_at` 規則：來源提供的時間優先；來源沒有則保守估計並標記（估計取較晚的合理時間，例如月營收取「次月 10 日」）；禁止以 `retrieved_at` 回填過去資料的 `published_at`，除非確實無法判斷且需標記
- [x] 限速：每個 provider 獨立設定（請求/秒、併發上限），可由設定檔覆寫；遵守來源的 `Retry-After`
- [x] 重試：指數退避 + 抖動，上限次數可設；區分可重試（5xx、逾時）與不可重試（4xx）
- [x] 快取：同一 `(source_id, url, params)` 在 TTL 內不重複請求；TTL 依 provider 設定
- [x] Schema 偵測：偵測到異常 → 不入庫、寫 `audit_log`（action=`schema_change_detected`）、拋 `SchemaChangeError`、輸出告警（Phase 0 先以 log + 非零 exit code，告警通道留給 Phase 4；見 T-403）
- [x] 所有請求與結果寫 `audit_log`（trace_id、provider、url、狀態、耗時、content_hash）
- [x] `gateway.yaml`：每個 source 的 tier、rate limit、TTL、重試設定、授權註記；啟動時與 `source` 表同步
- [x] 測試：假 provider 驗證限速、重試、快取、冪等入庫、快照雜湊與內容一致；`published_at_estimated` 規則；schema 異常時不入庫、有 audit、拋對應例外；以 import 掃描測試強制「Gateway 外不得有其他模組直接使用 `requests`/`httpx`」
- [x] 驗收：以假 provider 完成端到端：抓取 → 快照 → Evidence 入庫 → 以 as_of 讀回

## 備註
規格：ARCHITECTURE §3/§7、PHASE0 T-004。密鑰僅存 Control Plane，Research Engine 以短效 token 呼叫 Gateway。開發用 MinIO（T-000 的 docker-compose）。S3 相容 key 規則與 D-7 決策一致（DB 存雜湊與路徑）。
**PR 說明（commit eaea0c1）——實作要點：**
- `engine/gateway/provider.py`：Provider Protocol + FetchRequest/RawDocument/SchemaCheck（RawDocument.meta 承載 published_at_estimated 等標記；symbol 由 FetchRequest 傳入）。
- `engine/gateway/core.py`：Gateway.fetch_documents = 快取（ttl>0 才啟用）→ 限速 → 重試（內建 Timeout/Connection/OSError 與 5xx；4xx 不重試）→ schema 偵測（異常拋 SchemaChangeError 且全不入境+audit）→ sha256 → SnapshotStore.put → Repository.put_evidence；request/result/cache_hit/schema_change/published_at_estimated 全寫 audit_log。
- `engine/gateway/snapshot.py`：SnapshotStore Protocol；FilesystemSnapshotStore（開發/測試，相同 key 規則）+ S3SnapshotStore（boto3 延遲匯入，MinIO/AWS）。
- `engine/gateway/{ratelimit,cache}.py`：可注入 sleep/monotonic/clock 的限速器與 TTL 快取。
- `engine/gateway/config.py` + `gateway.yaml`：來源設定（tier/rps/併發/TTL/retries/授權註記）載入與 source 表同步。
- 測試：限速間隔、快取命中/過期/含 params 鍵、import 掃描（Gateway 外禁 requests/httpx）、假 provider 端到端（快照雜湊一致、冪等再抓、schema 異常不入庫、published_at_estimated audit、trace_id 串接）。
- spec 未明列之處依決策留存：snapshot 上傳由 Gateway 負責（T-004 指令 1）；published_at_estimated 落 audit_log（evidence 表無 meta 欄位，屬 D-7「DB 存雜湊與路徑」精神的延伸）。
