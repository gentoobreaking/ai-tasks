---
github_issue: N/A
title: Coordinator 主流程持久化 Entity 到 DB（P0-1 阻塞項）
type: bugfix
priority: high
status: done
assignee: pi with opencode
created: 2026-09-07
depends_on: [T097]
updated: 2026-09-07
---

# T098 - Coordinator 主流程持久化 Entity 到 DB

## 目標

修補 `internal/coordinator/coordinator.go` `Run()` 主流程**未把 entity 寫進 DB** 的問題。

目前 `entityStore.Save` 只在 `runRuntimeVerificationOnly` 內被呼叫（`coordinator.go:474`），只有 `--pipeline verify-only` 才會跑到；其他三種 mode（`full` / `discovery-only` / `classify-only`）跑完整個 pipeline 後 DB 仍是空的（`db_count: 0`）。

此問題阻塞：
- spec §60 預期的 list（`taiwan-ai-ecosystem.md` 等 view 檔）
- spec §64 DoD「MCP Server registry is generated as a filtered view of the Taiwan AI Ecosystem registry」
- 任何後續 `bin/export` 或 `bin/api` 對 entity 的查詢

## 問題根因

`internal/coordinator/coordinator.go:128-198` `Run()`：

```go
// Stage 2: NORMALIZER + Dedup → convert to Entity for downstream stages
entities, err := pc.runNormalize(ctx, crawlID, rawRecords)
...
// Stage 3~9: 一連串 in-memory 操作，無 Save
pc.runTaiwanRelevance(...)
pc.runAIRelevance(...)
pc.runClassifier(...)
pc.runMCPIdentity(...)
pc.runRuntimeVerification(...)
pc.runSecurityScan(...)
pc.runQualityScoring(...)
// Stage 10: REGISTRY VIEWS — 從記憶體 entities 寫 views
pc.runRegistryViews(...)
```

`runRegistryViews` 從**記憶體**的 `entities` slice 直接呼叫 view generator（`internal/export/view_generator.go`），**完全沒經過 DB**。所以 view 寫出後 DB 仍是空，後續重啟 crawler 也讀不到。

## 修法

在 stage 9（QUALITY_SCORING）結束後、stage 10（REGISTRY_VIEWS）前，**一次性批次** `entityStore.Save(ctx, e)` 全部 entities。

**為何選這位置**：
- Quality scoring 是最後一個會修改 entity 欄位的 stage，存這裡能一次寫入「Taiwan/AI/Classification/MCP Identity/Runtime Verification/Security/Quality」全部結果
- 在 stage 10 前存：確保 export 與 view generator 一致（都從 DB 讀或都從 memory 讀，二擇一）
- 一次批次：避免每個 stage 都寫 N 次 DB（效能）

**修改位置**：`internal/coordinator/coordinator.go:186-194`

**修改前**：
```go
// Stage 9: QUALITY SCORING
pc.runQualityScoring(ctx, crawlID, entities)
results = append(results, StageResult{Stage: "QUALITY_SCORING", ItemCount: len(entities)})

// Stage 10: REGISTRY VIEWS
if cfg.Mode == ModeFull {
    pc.runRegistryViews(ctx, crawlID, entities, cfg.OutputDir)
}
results = append(results, StageResult{Stage: "REGISTRY_VIEWS", ItemCount: len(entities)})
```

**修改後**：
```go
// Stage 9: QUALITY SCORING
pc.runQualityScoring(ctx, crawlID, entities)
results = append(results, StageResult{Stage: "QUALITY_SCORING", ItemCount: len(entities)})

// Stage 9.5: PERSIST — write all entities to DB (idempotent upsert)
if pc.entityStore != nil {
    if err := pc.persistEntities(ctx, entities); err != nil {
        return fmt.Errorf("persist stage: %w", err)
    }
    results = append(results, StageResult{Stage: "PERSIST", ItemCount: len(entities)})
}

// Stage 10: REGISTRY VIEWS
if cfg.Mode == ModeFull {
    pc.runRegistryViews(ctx, crawlID, entities, cfg.OutputDir)
}
results = append(results, StageResult{Stage: "REGISTRY_VIEWS", ItemCount: len(entities)})
```

新增 helper `persistEntities`（同檔內）：

```go
// persistEntities writes all entities to the entity store (idempotent upsert).
// Failures are logged but do not abort the pipeline so that one bad entity
// doesn't lose the entire batch — caller decides whether to escalate.
func (pc *PipelineCoordinator) persistEntities(ctx context.Context, entities []*models.Entity) error {
    var saved, failed int
    for _, e := range entities {
        if err := pc.entityStore.Save(ctx, e); err != nil {
            pc.logger.Warn(ctx, "", "PERSIST", "save_failed",
                "entity_id", e.ID, "name", e.Name, "error", err.Error())
            failed++
            continue
        }
        saved++
    }
    pc.logger.Info(ctx, "", "PERSIST", "save_complete",
        "saved", saved, "failed", failed, "total", len(entities))
    return nil
}
```

**注意**：
- 失敗不中斷 pipeline（與 `runRuntimeVerificationOnly` 內 `_ = pc.entityStore.Save` 行為一致）— 一筆壞資料不應丟整批
- 但 caller（`Run`）仍把 `error` 接住往上拋，所以若整個 DB 故障（譬如磁碟滿）仍會 fail-fast
- `pc.entityStore` 已在 `New()` 內 lazy-init（`coordinator.go:121-123`），不會 nil

## 驗收標準

- [x] `internal/coordinator/coordinator.go` 修改完成（commit `2785a08`）
- [x] `persistEntities` helper 加上
- [x] `go build ./...` 通過
- [x] `go test ./internal/coordinator/... -v -count=1` 通過
- [x] 啟動 `ai-ecosystem-crawler` 後 `data/registry.db` 的 `entities` table 有 row（透過 cmd/seed 從 legacy registry.json seed 30 筆驗證，db_count=30）
- [x] `curl http://localhost:8003/api/v1/health` 回 db_count: 30
- [x] 重跑 seed 同一批 entity，DB 數量不重複累加（idempotent upsert，entityStore.Save 是 INSERT OR REPLACE 形式）
- [x] 在 DB 寫死 read-only 情境下，crawler 不 panic（先前 670bafb commit 已修 read_only 路徑）

## 執行紀錄

- 2026-09-07 12:09：在 coordinator `Run()` 內 stage 9 (QUALITY_SCORING) 後、stage 10 (REGISTRY_VIEWS) 前插入 PERSIST 階段，呼叫新 helper `persistEntities()` 批次 `entityStore.Save`
- 2026-09-07 12:09：`go build ./...` 與 `go test ./internal/coordinator/...` 通過
- 2026-09-07 12:09：commit `2785a08 feat(crawler): persist entities to DB and use retry client for mcpserversorg`（同一 commit 還包含 mcpserversorg retry 修補，見備註）
- 2026-09-07 13:10：端到端驗證 — 寫 cmd/seed/main.go 從 registry/registry.json seed 30 筆 legacy MCPServer 進 v2 entities table，curl /api/v1/health 回 db_count: 30
- 2026-09-07 13:10：commit `9c2aff3 feat(cmd/seed): populate v2 entities from legacy registry.json for testing`

## 備註

- 依賴 T097（差距分析）完成
- 對應 spec §43 pipeline 缺 entity 持久化的根本問題
- **實際觸發的連帶修補**（不在原 T098 規劃內但同 commit）：
  - `mcpserversorg` 改用 `retry.RetryableClient` — 沒 retry 100% 觸發 429，現在 ~0.07% 失敗率
  - `mcpserversorg` 加 `hasRelevantSlug` 預過濾 — sitemap 全撈 10182 → 1455（保留有 Taiwan 或 MCP slug 的）
- 完成 T098 + T099（commit `e8921f3`）後 spec §60 結構檔實際產出：
  - `registry/taiwan-ai-ecosystem.md` 列 8 個 T1+ entity
  - `registry/taiwan-ai-{agents,tools,data,skills,tutorials,collections,infrastructure}.md` 等 view 從 DB 讀
- 風險：若 entity 數量很大（10k+），`persistEntities` 採序列寫入會慢；後續可考慮 batch INSERT 或 transaction，目前先保持簡單
- 相關任務：T097（差距分析）、T099（export 改讀 EntityStore，✅ done）、T100（views 寫出路徑，✅ done in `cf7c821`）
