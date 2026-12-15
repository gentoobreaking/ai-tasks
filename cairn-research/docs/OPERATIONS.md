# OPERATIONS.md — Cairn Research 部署與維運規格(v0.1,初版)

數值標 `[待量測]` 者,必須在 M1 之後以實測資料填入,**不得預設猜測**。

## 1. 部署形態
- 單機部署(個人使用):Docker Compose 管理 PostgreSQL、S3 相容物件儲存(MinIO)、Engine worker。Control Plane(TS)到 Phase 3 才加入。
- 環境:`dev`(本機,fixture 與 FakeLLM)、`prod`(排程運行,live 來源與 LLM)。兩者資料庫與物件儲存分開。
- 時間:主機啟用 NTP 同步(時間戳是稽核與 `as_of` 的基礎);資料庫存 UTC,交易日與簡報時點以 Asia/Taipei 計算。

## 2. 排程
- Phase 3 前:systemd timer(或 cron)呼叫 `cairn run daily` 與 `cairn run briefing --kind pre|post`;每個 unit 設定逾時、失敗重試上限與失敗告警。
- Phase 3 起:Control Plane 排程接手(契約見 CONTROL_PLANE_CONTRACT.md);systemd 僅保留 Control Plane 與 worker 的服務管理。
- 簡報以「資料就緒檢查」觸發而非固定時間,並設最晚產出時點(見 SCOPE §8.1)。

## 3. 備份與還原
- **PostgreSQL:** 每日邏輯備份(`pg_dump`)加 WAL 歸檔(視資料量與容忍度決定是否啟用);備份加密並存放於不同磁碟或不同主機。
- **物件儲存:** 啟用版本控制,定期同步到另一個位置;快照一旦寫入不得覆寫(與 append-only 一致)。
- **保存期限 `[待決]`:** 資料庫與快照的保存年限、`snapshot_policy=derived_only` 來源的保存規則。
- **還原演練(T-011 驗收項):** 在乾淨環境還原最近備份,執行 `cairn store verify`(hash chain)與 `cairn integrity run`,確認不變條件通過、研究版本可讀。至少每季演練一次。
- **append-only 與還原:** 還原不得修改任何歷史列;若發現資料錯誤,以新版本補正並留下稽核紀錄。

## 4. 容量
- 快照儲存量以 Gateway 實測的「每資料集每日位元組數 × 啟用標的數」推估,記錄於 `docs/capacity.md` `[待量測]`。
- 設定磁碟用量告警(使用率門檻 `[待決]`)。

## 5. 日誌與指標
- 結構化 JSON 日誌(含 `trace_id`),輪替與保存期限 `[待決]`;不記錄密鑰與完整提示詞內容(提示詞以雜湊與 `llm_call` 紀錄)。
- 指標(Prometheus 格式匯出,可選):來源成功率與延遲、斷路器狀態、fallback 深度、Claim 駁回率、LLM token 與費用、任務預算使用率、簡報就緒延遲、資料缺口數。
- 告警(經 Telegram Notifier 的「維運」頻道):來源 UNAVAILABLE/DEGRADED、格式變更、預算 80%/超限、簡報逾時未就緒、完整性檢查失敗、備份失敗、磁碟用量、Gate 逾時。

## 6. 密鑰管理
- 密鑰(LLM API key、Telegram token 等)只放在部署環境(環境變數檔權限 0600 或 Docker secrets / SOPS),**不進版控、不寫入資料庫、日誌或快照**。
- Phase 3 前由 Engine 行程讀取環境變數;Phase 3 起由 Control Plane 啟動 worker 時注入。
- 定期輪替(週期 `[待決]`);金鑰外洩處置見 runbook。

## 7. 對外網路
- 出口網域允許清單由 `sources.yaml`、`domain_tiers.yaml` 與 LLM provider 設定彙整產生;Gateway 的 HTTP 用戶端封鎖私有與保留位址(SSRF,見 DATA_SOURCES_SPEC §4)。
- 若主機有出口限制或代理,於部署文件記錄並納入 conformance 的連線測試。

## 8. 升級與遷移
- migration 只增不改破壞性變更;升級流程:備份 → 套用 migration → `cairn store verify` → 冒煙測試 → 啟用排程。
- 版本相容:契約與 manifest 的版本欄位不相容時拒絕啟動。

## 9. Runbooks(待撰寫,每項一頁)
來源失敗或被拒、格式變更、預算超限、Gate 逾時、資料庫還原、hash chain 斷裂、金鑰外洩、簡報逾時未就緒、磁碟將滿。

## 10. 維運任務
併入 PHASE0 的 **T-011**:docker compose(postgres、minio)、備份與還原腳本與演練、結構化日誌、健康檢查;指標匯出與 runbooks 在 M4 前補齊。
