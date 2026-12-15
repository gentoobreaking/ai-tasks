# CONTROL_PLANE_CONTRACT.md — Control Plane(TypeScript)與 Engine(Python)介面契約(v0.1,草案)

狀態:**Phase 3 開始前定稿**。在此之前系統為 Python 單體,排程由 systemd timer 與 `cairn` CLI 負責;TS 專案(`cairn-control-plane`)於 Phase 3 開始時才建立。

## 1. 責任邊界
| 項目 | Control Plane(TS) | Engine(Python) |
|------|---------------------|-----------------|
| 排程、事件觸發 | 負責 | 提供 `cairn run …` 入口 |
| 任務佇列所有權與預算硬上限 | 負責(監控與終止) | 以 `BudgetGuard` 自我限制 |
| Human Gate 推播與回覆接收 | 負責(Telegram) | 套用決定(經 FSM 重新檢查規則) |
| 領域資料寫入(Evidence、Claim、Thesis、版本) | **不寫入** | **唯一寫入者** |
| 研究、驗證、FSM | — | 負責 |

**單一寫入者原則:** 領域表只由 Engine 寫入;Control Plane 只寫佇列與營運表,並透過 Engine CLI 傳遞 Gate 決定。

## 2. 通訊
- PostgreSQL 為唯一共享狀態;權威紀錄是 `task_event` 與營運表。
- worker 的 stdout JSON 事件僅供即時觀察,不作為權威。
- 契約版本:`contract_version`(semver)出現在任務 payload 與 worker 握手;不相容時 Control Plane 拒絕派發。

## 3. 任務生命週期
`QUEUED → LEASED → RUNNING → VALIDATING → DONE`;例外:`FAILED`、`ABANDONED`(預算或逾時)、`CANCELLED`。
- 領取:`UPDATE research_task SET status='LEASED', lease_owner=…, lease_expires_at=… WHERE task_id = (SELECT task_id FROM research_task WHERE status='QUEUED' ORDER BY priority, score DESC FOR UPDATE SKIP LOCKED LIMIT 1) RETURNING *`
- 租約:worker 定期延長 `lease_expires_at`(心跳只更新租約,不寫事件);租約逾期且 `attempts < max_attempts` → 重新排入 `QUEUED`,否則 `FAILED`。
- 需新增欄位:`lease_owner`、`lease_expires_at`、`attempts`、`max_attempts`、`contract_version`(於 Phase 3 migration)。

## 4. 預算
- 預算寫在任務 payload(tokens、searches、fetches、wall_seconds、max_depth、max_children)。
- worker 每次呼叫前檢查 `BudgetGuard`;Control Plane 另行監控 `llm_call` 彙總與牆鐘時間。
- 超限處置:先 SIGTERM 並給寬限時間,逾時 SIGKILL;任務標 `ABANDONED`,`abandon_reason ∈ {budget_exceeded, timeout}`,寫 `task_event`。
- 每日上限與 P0 保留額度由 Control Plane 於派發時檢查。

## 5. 事件(`task_event.type`)
`LEASED`、`STARTED`、`STEP`、`BUDGET_WARN`(80%)、`BUDGET_EXCEEDED`、`CHILD_CREATED`、`VALIDATION_FAILED`、`COMPLETED`、`FAILED`、`ABANDONED`、`CANCELLED`。`detail` 為 JSON,各類型的 schema 於定稿時列出。

## 6. 錯誤碼
`E_BUDGET`、`E_TIMEOUT`、`E_SCHEMA_CHANGE`、`E_SOURCE_UNAVAILABLE`、`E_LLM_SCHEMA`、`E_VALIDATION`、`E_CONTRACT_VERSION`、`E_INTERNAL`。

## 7. Human Gate 協定
1. Engine 建立 `gate_request(PENDING)`。
2. Control Plane 推播訊息(含一次性 token,HMAC 簽章、綁定 `request_id`、24 小時有效)。
3. 使用者按鈕回覆 → Control Plane 驗證 token 與白名單 → 呼叫 `cairn thesis gate decide <id> --decision approve|reject --decided-by <id> --note …`。
4. Engine 套用(FSM 重新檢查規則;不合法轉換即使被核准也拒絕),寫 `audit_log`。
5. 逾時 72 小時視為駁回;24 與 48 小時提醒。

## 8. 排程契約
- 排程設定為 YAML(版本化);每次觸發帶**冪等鍵**(`symbol + trading_date + kind + input_hash`),Engine 以此避免重複執行。
- 觸發方式:建立任務列,或直接呼叫 `cairn run daily|briefing`(兩者皆允許)。

## 9. 密鑰
Control Plane 持有 Telegram token;LLM 金鑰於啟動 worker 時以環境變數注入,不經資料庫與日誌。

## 10. 待決(定稿前)
1. `task_event.detail` 各類型 schema。
2. worker 是長駐行程還是每任務一個行程。
3. Control Plane 的部署形態(與 Engine 同機)與重啟策略。
