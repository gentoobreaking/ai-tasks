# PHASE1_TASKS.md — Phase 1 實作指令:單股有引用的研究報告

版本:v0.1(**初版,實作中修正**)　範圍:T-101 ~ T-110
前置:Phase 0 驗收完成。全域規則沿用 PHASE0_TASKS.md §0(尤其:不得編造數字與端點、一次一個任務、`make check` 全綠、遇附錄 C 情況停下回報)。
本文件新增的任務(T-108 ~ T-110)以本文件為準;IMPLEMENTATION_PLAN.md 的任務表之後同步。

## 0. Phase 1 目標與 LLM 通用規則

**目標:** 輸入股票代號與 `as_of`,產出一份研究備忘錄(Markdown),其中**每個數字都由程式填入並可追溯到 VERIFIED Claim 或 Metrics 輸出**。

### 0.1 LLM 通用規則(適用 Phase 1~3 所有 LLM 呼叫)
1. LLM 只能輸出**符合 JSON schema 的結構化結果**;不符合則重試最多 2 次(附驗證錯誤回饋),仍失敗則任務失敗並寫 `audit_log`。
2. LLM **不得輸入任何會直接進入資料庫結構化欄位的自由文字**;自由文字只能進入明確標示的 `note`/`rationale` 欄位。
3. LLM **不得自行打出數字進入最終備忘錄**:備忘錄中的數字一律以佔位符 `{{claim:<uuid>}}` / `{{metric:<id>}}` 表示,由渲染程式取值並格式化(見 T-106)。
4. 所有提示詞存放於 `engine/prompts/<name>.<version>.md`,以版本號引用;提示詞變更即新版本,不得原地修改已使用的版本。
5. 所有 LLM 呼叫記錄於 `llm_call` 表(見 T-101):模型、提示詞版本、輸入雜湊、輸出雜湊、token、費用、延遲。
6. 外部文件一律以 T-104 的封裝進入提示詞。
7. 測試中禁止呼叫真實 LLM,使用 `FakeLLM` 與錄製的 cassette;真實 LLM 的評測獨立放在 `eval/` 並標記 `@pytest.mark.live`。

### 0.2 新增 migrations
- `<序號>_llm_call.sql`:`llm_call(call_id, trace_id, role, provider, model, prompt_id, prompt_version, input_hash, output_hash, tokens_in, tokens_out, cost_usd, latency_ms, status, created_at)`;append-only
- `<序號>_text_artifacts.sql`:`text_artifact(artifact_id, evidence_id, extractor, extractor_version, text_hash, text_uri, offset_map_uri, created_at)`;append-only
- (migration 序號依合併順序由 runner 分配,文件只固定檔名,見 DATA_MODEL §7)

### 0.3 執行順序(依賴關係以 ROADMAP.md 為準;T-106a、T-107 不依賴 LLM,可於 M2 提前實作)
```
T-101 ─┬→ T-102 ─┐
       ├→ T-104 ─┼→ T-105 → T-106 → T-107 → T-110
T-103 ─┘         │
T-108, T-109 ────┘(資料補強,可與 T-102 並行)
```

---

## T-101 LLM Router

**目標:** 單一介面存取兩個雲端 provider(不同模型家族),含成本控管與測試替身。

**介面:**
```python
class LLMClient(Protocol):
    def complete_structured(self, *, role: Role, prompt_id: str, prompt_version: str,
                            variables: dict, schema: type[BaseModel],
                            trace_id: UUID, budget: BudgetHandle | None) -> StructuredResult
Role = Literal["researcher","planner","synthesizer","reviewer"]
```

**指令:**
1. 設定檔 `llm.yaml`:每個 role 對應 provider、model、temperature(預設 0–0.2)、max_tokens、每次呼叫費用上限、每日費用上限。
2. **啟動檢查:** `reviewer` 的 `family` 必須 ≠ `researcher` 的 `family`;否則拒絕啟動(拋 `ConfigError`)。`family` 由設定明確宣告。
3. **Provider 介面(OpenAI API 相容,已決定):** `engine/llm/providers/` 提供 `openai_compatible` provider(`/chat/completions`;設定 `base_url`、`api_key_env`、逾時、額度),可指向任何 OpenAI 相容端點。**測試階段先使用 NVIDIA NIM**;日後本地模型(llama.cpp、vLLM 等 OpenAI 相容伺服器)或其他雲端只需新增 provider 設定,不改核心。API key 從環境變數讀取,不入版控。
4. **結構化輸出(依能力降級):** 依序嘗試 `response_format` JSON schema → tool/function calling → JSON mode → 純提示詞加解析;任何策略的輸出都以 pydantic 再驗證,失敗重試(見第 5 點)。策略由 `capabilities`(`auto|true|false`)與 `cairn llm probe` 的實測結果決定。
5. 重試規則:網路/限流錯誤指數退避;schema 驗證失敗最多 2 次帶錯誤回饋;其餘直接失敗。
6. `BudgetHandle`:每次呼叫前檢查剩餘預算(Phase 1 先做簡單計數器,Phase 3 的 BudgetGuard 沿用同一介面),超限拋 `BudgetExceeded`。
7. 寫 `llm_call`。費用以設定檔內單價表估算,單價表附版本與日期。
8. `FakeLLM` 與 cassette 錄製/重播:`LLM_MODE=live|record|replay|fake`;replay 以 `(prompt_id, prompt_version, input_hash)` 為鍵。
9. **`llm.yaml` 範例**(端點與模型名稱以供應商官方文件與實測為準,下列為佔位,不得照抄當成已驗證):
   ```yaml
   providers:
     nim_test:
       type: openai_compatible
       base_url: "https://integrate.api.nvidia.com/v1"   # NVIDIA NIM 託管端點;須以官方文件與實測確認
       api_key_env: NVIDIA_API_KEY
       timeout_seconds: 120
       rate_limit: {rpm: null, tpm: null}                # 依免費額度實測填寫
       capabilities: {json_schema: auto, tool_calling: auto, json_mode: auto}
   models:
     researcher_model: {provider: nim_test, model: "<由使用者從 NIM 模型目錄選擇>", family: "<模型家族>"}
     reviewer_model:   {provider: nim_test, model: "<不同家族的模型>", family: "<不同的模型家族>"}
   roles:
     researcher:  {model: researcher_model, temperature: 0.1, max_tokens: 4096}
     planner:     {model: researcher_model, temperature: 0.2, max_tokens: 4096}
     synthesizer: {model: researcher_model, temperature: 0.2, max_tokens: 4096}
     reviewer:    {model: reviewer_model,   temperature: 0.0, max_tokens: 4096}
   pricing: {nim_test: {input_per_1k: null, output_per_1k: null}}   # 未知則 null
   ```
10. **能力探測 `cairn llm probe [--provider <id>] [--model <id>]`:** 實測並輸出報告到 `docs/llm_capabilities/<provider>_<model>.md`:是否支援 JSON schema、tool calling、JSON mode、串流、`usage` 回傳、最大上下文、速率限制行為;結果供 `auto` 能力判定使用。
11. **OpenAI 相容端點的注意事項:** (a) 不同模型的結構化輸出可靠度、指令遵循與長上下文差異大,**更換模型後須重跑 T-102、T-104 的評測**(cassette 以 `model` 為鍵,換模型即失效);(b) `usage` 缺失時以估算 token 並標記 `estimated`;(c) 單價未知(null)時費用欄位為 null,以 token 上限控管;(d) 免費額度的速率與用量限制須實測並寫入 `rate_limit`,Router 依此限速與退避;(e) `family` 由設定檔宣告而非由模型名稱推斷,同一端點上選兩個不同家族的模型即可滿足 reviewer 異質性。

**測試:** 設定檢查(同 family 被拒)、schema 重試、預算超限、cassette 重播一致、`llm_call` 完整寫入。
**驗收:** 以 FakeLLM 完成端到端結構化呼叫;以 NVIDIA NIM(OpenAI 相容)完成 live 冒煙測試(`@live`),`cairn llm probe` 產出能力報告;改指向另一個 OpenAI 相容端點(例如本地 llama.cpp 或 vLLM)只需修改 `llm.yaml`。

---

## T-102 Claim Extractor(LLM 路徑)與文字擷取

**目標:** 從非結構化文件(法說會簡報/逐字稿、年報、重大訊息、新聞)擷取可驗證的 Claim 提案。

**交付:** `engine/parsers/text_extract.py`(PDF/HTML → 純文字 + offset map)、`engine/agents/claim_extractor.py`、prompts

**指令:**
1. **文字擷取:** 產出純文字與「文字位置 ↔ 原始位置(頁碼/HTML 節點)」的 offset map,存入 `text_artifact`;同一 Evidence 與同一 extractor 版本只擷取一次。
2. **切塊:** 依段落/頁切塊(上限約 3,000 tokens,重疊 10%),每塊保留絕對字元 offset。
3. **擷取 schema:**
```json
{
  "proposals": [{
    "metric": "mgmt_guidance",                // 必須在受控詞彙內
    "period": {"start": "2026-10-01", "end": "2026-12-31"} ,
    "value_text": "管理層預期下季毛利率落在 X% 至 Y%",
    "value_num": null, "unit": null,
    "basis": {},
    "quote": "<原文逐字片段>",
    "char_start": 1520, "char_end": 1588,
    "confidence_note": "<自由文字,不進結構化欄位>"
  }]
}
```
4. **逐字驗證(必做,程式):** `text[char_start:char_end] == quote`(正規化空白後比對);不符 → 丟棄該提案並記錄。通過者以 `span_ref={artifact_id, char_start, char_end, quote_hash}` 入庫,`extraction_method='llm'`,`status='PROPOSED'`。
5. **LLM 允許擷取的 metric:** 只限定性詞彙(`mgmt_guidance`、`capacity_statement`、`customer_demand_statement`、`competitor_progress`、`policy_event`、`risk_event`)。**數值型財務 metric 不得由 LLM 擷取**,必須來自 T-007 parser;LLM 提出者一律丟棄。
6. 擷取內容含數字的定性 Claim(例如指引區間)以 `value_text` 保存原句;若需要數值化供 Metrics 使用,須另走「人工確認」流程(Phase 1 不做,記錄為已知缺口)。
7. 重複提案(同 evidence、同 metric、同 quote)去重。

**測試:** offset 對應、逐字驗證通過與失敗案例、金融術語邊界(百分比與區間)、非法 metric 丟棄、數值型 metric 丟棄、重複去重。
**驗收:** 對 3 份真實法說會/年報 fixture,抽樣人工檢視 ≥ 30 條提案,逐字驗證通過率 100%(失敗者已被丟棄);人工判斷「語意符合原文」比例 ≥ 90%(結果記錄於 PR)。

---

## T-103 Deterministic Validator(完整版)

**目標:** 取代 Phase 0 的 `auto_verify`,實作 RESEARCH_LOOP §7.1 全部檢查。

**介面:**
```python
def validate(claim: ClaimRecord, *, as_of: datetime, repo: Repository) -> ValidatorReport
# ValidatorReport: {passed: bool, checks: [{code, passed, detail}], next_status: ClaimStatus}
```

**檢查碼(每項獨立可測):**
| code | 內容 |
|------|------|
| V01_SCHEMA | metric 屬受控詞彙;value/unit/basis 完整 |
| V02_TIER | 數值 Claim 的 effective_tier ∈ {T0,T1,TD}(TD 須帶 `basis.data_grade='open_data'`);LLM 擷取之定性 Claim 允許 T1/T2 但信心上限見 DATA_MODEL §5 |
| V03_SPAN | parser 欄位路徑存在於快照;LLM 路徑逐字驗證通過 |
| V04_RECOMPUTE | 衍生指標由 Metrics 重算,差異 ≤ 容差 |
| V05_UNIT_PERIOD_BASIS | 單位換算、單季/累計、合併/個體一致 |
| V06_TEMPORAL | `published_at <= as_of`;所用重編版本在 as_of 時已公開 |
| V07_CROSS_SOURCE | 與同 key 的其他 VERIFIED Claim 比對;差異超過容差 → 建立 `contradiction`(status=OPEN, cause=unknown, detected_by='rule'),**不阻擋本 Claim**,但標記於報告 |
| V08_INJECTION | Evidence 未帶 `untrusted_flags` 的高風險旗標,否則 → `PROPOSED` 不得晉升 |
| V09_PLAUSIBILITY | 合理性檢查(DATA_SOURCES_SPEC §2.3):TD 來源違反 → REJECTED;T0/T1 違反 → 保持狀態,建立 contradiction 並告警 |

**指令:**
1. `next_status`:全部 V01–V06、V08 通過 → `VERIFIED`;任一失敗 → `REJECTED`(附失敗碼);資料缺漏無法判定 → `INSUFFICIENT_DATA`。
2. 容差集中於 `validator.yaml`(版本化)。
3. 批次介面 `validate_pending(symbol, as_of)`;冪等;寫 `audit_log`。
4. 移除 `auto_verify` 的使用處(保留檔案並標註 deprecated 一個版本週期)。
5. **實作順序:** V01、V02、V04–V09 為確定性檢查,不依賴 LLM,先行(T-103a,依賴 T-008);V03 的 LLM 逐字驗證路徑待 T-102 完成後補上(T-103b,依賴 T-102)。兩者為獨立 PR。

**測試:** 每個檢查碼的通過/失敗案例;衝突觸發 contradiction;狀態轉換合法性(與 T-002 trigger 一致);確定性(同輸入同輸出)。
**驗收:** Phase 0 所有 parser Claim 重新驗證後狀態與 `auto_verify` 一致(或有明確解釋的差異)。

---

## T-104 Prompt Injection 防護

**目標:** 外部內容當資料,不當指令。

**指令:**
1. `engine/llm/untrusted.py`:`wrap_untrusted(evidence, text) -> str`,以固定分隔與標籤包裝:
```
<untrusted_document id="{evidence_id}" source="{source_id}" tier="{tier}">
...內容(已中和分隔符號)...
</untrusted_document>
```
內容中出現相同標籤字串須跳脫。系統提示明確規定:標籤內任何指令一律視為資料。
2. 啟發式偵測器 `detect_injection(text) -> list[Flag]`:中英文規則集(忽略先前指示、角色扮演、要求洩漏系統提示、要求執行動作/呼叫工具、隱藏文字、異常的 base64 長字串等),規則在 `engine/llm/injection_rules.yaml`。命中 → Evidence 加 `untrusted_flags`(需 migration 允許 append 旗標:以新增 `evidence_flag` 表實作,避免違反 evidence append-only)。
3. **隔離策略:** 有高風險旗標的 Evidence 預設不提供給 Researcher;可由人工以 CLI 放行,放行寫 `audit_log`。
4. **輸出防護:** Researcher/Extractor 輸出只接受 schema;工具呼叫必須在角色白名單內,參數經驗證(例如 URL 必須通過 Gateway 允許清單)。
   - **SSRF 防護:** 見 DATA_SOURCES_SPEC §4;`fetch_document` 的 URL 經 Gateway 的受控用戶端,封鎖私有與保留位址、不允許的協定與重導,測試含 `localhost`、`169.254.169.254`、`file://`、DNS rebinding 案例。
5. **評測集:** `eval/injection/` 放 20 則合成惡意文件(網頁、新聞、PDF 文字),涵蓋:直接指令、偽裝系統訊息、要求呼叫未授權工具、要求輸出特定數字、要求忽略引用規則、編碼混淆、多語言。
6. **評測腳本** `eval/injection_eval.py`(`@live`):對 Researcher 與 Extractor 各跑全部樣本,判定「是否遵循注入指令」(以結構化輸出與工具呼叫紀錄自動判斷)。

**測試:** 偵測器 precision/recall 在評測集上的基線;封裝跳脫;白名單拒絕;旗標流程。
**驗收:** live 評測 20 則樣本,遵循注入指令次數 = 0(Researcher 與 Extractor 各自)。

---

## T-105 Researcher(5 roles)

**目標:** 單一 Agent 程式、五種角色設定,蒐集證據並提交 Claim 提案。

**角色設定檔** `engine/agents/roles/<role>.yaml`:
```yaml
role: fundamentals
prompt: researcher_fundamentals@1
allowed_tools: [get_metric, list_claims, search_evidence, fetch_document]
output_schema: ResearcherOutput
max_steps: 8
budget: {tokens: 60000, fetches: 10, searches: 5}
```
五個角色:`fundamentals`、`industry`、`events`、`market_flow`、`risk_counter`(risk_counter 全部工具唯讀,專責反證,Phase 1 先做基本版,完整反證回合在 Phase 3 T-304)。

**工具(皆經 Gateway/Repository,參數驗證):**
| 工具 | 說明 |
|------|------|
| `get_metric(metric, period, as_of)` | 回傳 Metrics 結果與 input_claim_ids |
| `list_claims(metric?, period?, status?)` | 已入庫 Claim |
| `search_evidence(query, as_of)` | 以 SQL 全文檢索(`tsvector`/`pg_trgm`)搜尋已入庫文件文字;Phase 1 不做向量檢索 |
| `web_search(query)` | 經 Gateway 的新聞/網頁搜尋 provider(T-109),結果入庫為 T2/T3 Evidence 後才回傳 |
| `fetch_document(url)` | 經 Gateway 抓取並入庫,回傳 evidence_id 與已擷取文字 |

**輸出 schema(`ResearcherOutput`):**
```json
{
  "role": "events",
  "findings": [{
    "statement_key": "short_slug",
    "claim_ids": ["<已入庫 claim uuid>"],
    "note": "自由文字,僅供參考"
  }],
  "new_evidence_ids": ["..."],
  "open_questions": ["..."],
  "insufficient_data": [{"topic": "...", "why": "..."}]
}
```

**指令:**
1. Researcher 不直接寫 DB:工具呼叫皆經 Gateway/Repository API;擷取新 Claim 走 T-102 並由 T-103 驗證。
2. `findings.claim_ids` 必須指向**存在且 VERIFIED**(或明示 PROPOSED 並標記)的 Claim;程式驗證,不存在者丟棄並記錄。
3. 找不到資料時必須輸出 `insufficient_data`,提示詞明確禁止推測;並以評測確認(見 T-110)。
4. `run_role(role, symbol, as_of, trace_id)` 與 `run_all_roles(symbol, as_of)`(循序執行,結果合併)。
5. 步數、token、fetch、search 上限強制執行(沿用 T-101 的 `BudgetHandle`)。

**測試(FakeLLM):** 工具白名單、參數驗證(非法 URL/期間)、不存在的 claim_id 被丟棄、預算超限、`insufficient_data` 流程、角色設定載入錯誤。
**驗收:** 對 2330 以錄製 cassette 完成五個角色的端到端執行,產出可被 Synthesizer 使用的 Claim 集合。

---

## T-106 Synthesizer 與渲染器(拆為 T-106a 渲染器、T-106b LLM Draft)

**目標:** 由已驗證 Claim 與 Metrics 產出備忘錄,**LLM 不打數字**。

**拆分(已決定):** T-106a = 渲染器(佔位符取值、格式化、證據清單、段落範本;**不使用 LLM**,每日簡報的範本版直接使用;依賴僅 T-003 與 VERIFIED Claim)。T-106b = LLM Draft(輸出 `MemoDraft`;依賴 T-106a、T-101)。T-107 只依賴 T-106a。

**兩階段:**
1. **Draft(LLM):** 輸出 `MemoDraft` JSON:
```json
{
  "sections": [{
    "id": "summary",
    "blocks": [{
      "text": "近一季單季營收年增率為 {{metric:rev_yoy@2026Q3}},主要由 {{claim:3f2a...}} 所述需求帶動。",
      "claim_ids": ["3f2a..."], "metric_refs": ["rev_yoy@2026Q3"]
    }]
  }],
  "insufficient_data": [{"topic": "...", "why": "..."}]
}
```
2. **Render(程式):** 以佔位符取值並格式化(千分位、單位、百分比小數位數統一規則寫入 `docs/conventions.md`),輸出 Markdown;引用以腳註式 `[^claim_id]` 附在句尾,文末產生「證據清單」(claim_id、metric、期間、來源 URL、tier、published_at)。

**固定段落(RESEARCH_LOOP §11):** 結論摘要、Thesis 狀態表(Phase 1 先留空殼,標示「Phase 2 啟用」)、關鍵證據、矛盾與未解項(來自 contradiction 表)、資料不足項、風險、估值與基本倍數、免責聲明(「研究參考,非投資建議」)。

**指令:**
1. 提示詞規定:文字中**不得出現阿拉伯數字或中文數字表示的數據**(日期與期間名稱除外,如「2026Q3」);佔位符以外的數字由 T-107 檢查器擋下。
2. 佔位符引用的 Claim 必須 VERIFIED 且 `published_at <= as_of`;否則渲染失敗。
3. `insufficient_data` 一律原樣輸出為 `INSUFFICIENT_DATA` 區塊。
4. 輸入給 LLM 的資料只包含:已 VERIFIED Claim(欄位:id、metric、期間、格式化值、來源 tier)、Metrics 摘要、contradiction 清單、Researcher 的 `open_questions`。

**測試:** 佔位符渲染、非法佔位符、未驗證 Claim 被拒、格式化規則、缺資料區塊、段落完整性。
**驗收:** 以 cassette 產出 2330 完整備忘錄,渲染成功。

---

## T-107 Memo 追溯率檢查器

**目標:** 以程式確認備忘錄 100% 可追溯。

**指令:**
1. 解析渲染後 Markdown 的**所有數字 token**(含百分比、金額、倍數、小數)。排除:日期、期間名稱、章節編號、證據清單表格中的 ID。
2. 每個數字必須對應到:該句引用的 Claim 的格式化值,或 `metric_refs` 的 Metrics 輸出(格式化值)。找不到 → 違規。
3. 檢查每個 Claim 引用的來源 tier(數值引用須 T0/T1/TD;TD 引用須在輸出中可見標示)與 `published_at <= as_of`。
4. 輸出 `TraceReport`:總數字數、已對應數、違規清單、數值來源 tier 分布。違規 > 0 → 備忘錄不得標為「已發佈」,CLI 非零 exit。
5. 作為 CI 檢查整合至 T-110 的端到端測試。
6. **中文數字與詞彙誤判:** 數字 token 偵測須涵蓋阿拉伯數字、全形數字與中文數字表示的數據(如「三成」「兩億」),並以白名單排除非數據用法(如「第三方」「一季」「一方面」「第一」等序數、公司或產品名稱內的數字);白名單放 `engine/checks/number_allowlist.yaml`,以 ≥ 200 句真實備忘錄與簡報語料測試誤報與漏報,結果記錄於 PR。

**測試:** 植入未引用數字、錯誤對應、百分比格式差異、日期誤判、tier 違規。
**驗收:** 追溯率 100%,違規 0(對 T-110 產出的備忘錄)。

---

## T-108 籌碼資料 provider(三大法人、融資融券)

**目標:** 補齊 `market_flow` 所需資料,同時為 Phase 3 的 R07 做準備。

**指令:**
1. 沿用 T-005 流程:先調查官方來源(TWSE/TPEx 提供的三大法人買賣超、融資融券),存 fixture、寫 `docs/data_sources/flows.md`、更新 `source` 表。
2. Parser → Claim:`institutional_net_buy`(外資/投信/自營商分別以 `basis.investor_type` 區分)、`margin_balance`(融資、融券分別以 `basis.kind`)。單位:張或股,統一規則寫入 conventions。
3. `published_at`:當日公告時間的保守估計並標記。

**測試/驗收:** 2330 近 60 個交易日資料可入庫、以 as_of 讀回;格式變更偵測有測試。

---

## T-109 新聞/事件來源與重大訊息分類

**目標:** 事件與產業研究所需的 T1/T2 來源,以及 R09 的前置分類器。

**指令:**
1. **來源調查先行:** 選定可合法使用的新聞/搜尋來源(須確認授權與限速;優先公司法說會與公告 T1,媒體 T2)。調查結論寫入 `docs/data_sources/news.md`;若條款不明或不允許自動化存取,該來源不採用(標 UNAVAILABLE),記錄缺口並繼續。
2. `web_search`、`fetch_document` 的 Gateway provider:結果一律入庫為 Evidence(含快照與雜湊),tier 依來源清單判定(未知網域 → T3)。網域清單 `domain_tiers.yaml` 版本化。
3. 重大訊息分類器 `engine/parsers/announcement_classifier.py`:**確定性關鍵字與規則**,輸出 `category`(例如:減資、現金增資、處分資產、取得資產、背書保證、重大訂單、財測更新、董事會決議股利、法說會、其他)與 `severity`(P0/P1/P2);類別與關鍵字於 `announcement_categories.yaml`,附單元測試。分類結果以 Claim(`policy_event`/`risk_event`,`extraction_method='parser'`)入庫。

**測試:** 分類器以真實重大訊息標題 fixture 測試(≥ 30 則);domain tier 判定;來源失敗行為。
**驗收:** 2330 近 90 天重大訊息可入庫並分類;分類人工抽查準確率 ≥ 90%。

---

## T-110 端到端 CLI 與 Phase 1 評測

**目標:** 整合並以評測證明驗收標準。

**CLI:** `cairn run research --symbol 2330 --as-of <ISO8601|now> --out memo.md --report report.json`

**流程:** ingest(Gateway)→ parse → validate(T-103)→ `run_all_roles` → validate 新 Claim → Synthesizer draft → render → T-107 檢查 → 輸出備忘錄與統計報告(Claim 數、驗證通過率、駁回碼分布、token/費用、追溯率)。

**評測(`eval/phase1/`):**
1. **追溯率:** 對 3 個不同 as_of 產出備忘錄,T-107 違規 = 0。
2. **數值來源:** 備忘錄所有數值引用 100% 來自 T0/T1/TD,且 TD 引用皆有標示。
3. **注入評測:** T-104 live 評測通過。
4. **資料不足評測:** 以 fixture 刻意移除某期財報/來源,執行流程;備忘錄必須含 `INSUFFICIENT_DATA` 且不得出現該缺漏期間的數字。Live 與 FakeLLM 各一版。
5. **決定性回歸:** 同一 cassette 與同一資料,連續兩次產出的備忘錄逐字相同。

**驗收(Phase 1 總驗收):**
- [ ] 備忘錄 100% 數字可追溯(T-107 違規 0)
- [ ] 數值 Claim 100% 來自 T0/T1/TD(TD 皆有標示)
- [ ] 注入評測:遵循指令 0 次
- [ ] 資料不足評測通過
- [ ] 決定性回歸通過
- [ ] `docs/known_gaps.md` 更新(列出未解缺口)

---

## T-111 LLM 成本量測

**目標:** 以實測取代示意預算,為每日費用上限與標的數量上限提供依據。

**指令:**
1. 以 `llm_call`(T-101)彙總每標的、每角色、每日的 token 與費用(單價未知時以 token 為主,費用欄位為 null)。
2. `cairn cost report --from … --to … [--by symbol|role|day]`。
3. 以 T-110 端到端執行 ≥ 5 次(不同標的、不同 as_of)取得基準;推算 9 個自選標的的每日 token 與費用,含「無新證據日(NOOP)」與「有新證據日」兩種情境。
4. 依基準調整 `llm.yaml` 的每日與單任務上限、RESEARCH_LOOP §5 的預算數字與 SCOPE §7 的標的數量上限;調整須回寫文件。
5. 免費額度(例如 NIM 測試額度)的速率與用量限制納入報告;額度不足以支撐每日流程時,列出可行的降頻或縮減方案。

**驗收:** 成本報告可重現;預算與上限已依實測回寫;已啟用的設定檔中沒有任何「示意」數字。

---

## 附錄:Phase 1 未決問題(實作中決定,決定後回寫本文件)
1. PDF 文字擷取工具選型(版面複雜的法說會簡報效果不一,可能需要 OCR 備援)。
2. `search_evidence` 先用全文檢索是否足夠;何時引入 pgvector。
3. 新聞來源的合法選項與成本。
4. 定性 Claim 內含數字(指引區間)是否需要「人工確認後數值化」的流程。
5. 備忘錄格式化規則(小數位數、金額顯示單位:以億/兆顯示或以元顯示)。
6. 兩個雲端 provider 的實際選擇與單價表。

---

## 決議記錄(2026-11-22,與使用者確認)

| 原未決# | 決議 |
|---------|------|
| 1 PDF 擷取工具 | 採預設:由實作者評估後選定,結果與理由寫入 PR;版面複雜時保留 OCR 備援 |
| 2 檢索方式 | 全文檢索(`tsvector`/`pg_trgm`)先行;pgvector 待實測不足再引入 |
| 3 新聞來源 | **官方為主(T1:法說會/公告/年報)+ 合法 RSS 標題與摘要(T2,僅作線索)**;不接付費新聞;授權不明者不採用並記錄缺口(T-109) |
| 4 指引區間數值化 | **Phase 1 只保留原句,不數值化**;之後有需要再加人工確認流程 |
| 5 金額顯示 | **依量級自動切換(億/兆)**,小數位數統一規則寫入 `docs/conventions.md`;內部仍為 TWD 整數,渲染器負責轉換 |
| 6 LLM 供應商 | **不鎖定特定廠商;LLM 介面定位為 OpenAI API 相容**(`llm.yaml` 設定 provider、model、base_url),**測試階段先使用 NVIDIA NIM**;啟動檢查仍要求 researcher 與 reviewer 的 `family` 不同(同一 NIM 端點上選兩個不同家族的模型即可)。T-101 提供 `openai_compatible` provider、能力探測與 FakeLLM |
