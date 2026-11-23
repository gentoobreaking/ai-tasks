---
github_issue: N/A
title: cmd/crawler runExport 改讀 EntityStore（P0-2 阻塞項）
type: bugfix
priority: high
status: done
assignee: pi with opencode
created: 2026-09-07
depends_on: [T097, T098]
updated: 2026-09-07
---

# T099 - cmd/crawler runExport 改讀 EntityStore

## 目標

修補 `cmd/crawler/main.go` `runExport` 從 legacy `Store.GetServers()` 讀 MCPServer 的問題，改成從 `EntityStore.List()` 讀 Entity，產出符合 spec §60 的 view 檔。

目前 `runExport` 仍透過 `store.GetServers()`（= legacy MCPServer）取資料，再呼叫 `serverToEntity()` 強轉型，但 `EntityStore` 才是 spec §43 pipeline 真正的目的地——前者已被淘汰，後者才有 Taiwan/AI/MCP identity/Runtime verification/Security/Quality 等完整欄位。

此問題阻塞：
- spec §60 list（`taiwan-ai-ecosystem.md` 等）
- spec §64 DoD「MCP Server registry is generated as a filtered view of the Taiwan AI Ecosystem registry」
- 任何後續 export pipeline（`bin/crawler export` 應與 `bin/export` 一致）

## 問題根因

`cmd/crawler/main.go:444-488` `runExport`：

```go
func runExport(cmd *cobra.Command, _ []string) error {
    store, err := openStore()
    ...
    servers, err := store.GetServers(context.Background())  // ← legacy MCPServer
    ...
    entities := make([]*models.Entity, 0, len(servers))
    for i := range servers {
        entities = append(entities, serverToEntity(&servers[i]))  // ← 強轉型，欄位空
    }
    ...
    if markdownExport {
        // TODO: generate REGISTRY.md using ViewGenerator  ← 從未實作
        fmt.Println("Registry markdown export: placeholder")
    }
    fmt.Println("Export complete: " + expDir)
    return nil
}
```

**對照 `cmd/export/main.go:39-86` `runExport`（正確版本）**：

```go
entityStore := storage.NewEntityStore(db.DB())
entities, err := entityStore.List(ctx, storage.EntityFilter{})  // ← 直接讀 v2 entity
...
vg := export.NewViewGenerator(export.ViewConfig{...})
viewsDir := filepath.Join(outputDir, "views")
...
if err := vg.GenerateViews(entities, viewsDir); err != nil { ... }  // ← 真正產 view
```

兩者功能重疊、實作分叉。T099 要把 `cmd/crawler runExport` 對齊 `cmd/export` 的正確實作。

## 修法

**方案 A（推薦）：直接複製 `cmd/export` 的實作到 `cmd/crawler runExport`，刪除重複程式**

理由：
- 兩個 binary 同一團隊維護，邏輯應該只有一份
- `cmd/export` 已驗證可用
- 修改範圍小（~30 行），不引入新概念

**修改位置**：`cmd/crawler/main.go:444-488`

**修改後**（與 `cmd/export/main.go:runExport` 對齊）：

```go
func runExport(cmd *cobra.Command, _ []string) error {
    store, err := openStore()
    if err != nil {
        return err
    }
    defer store.Close()

    ctx := context.Background()
    entityStore := storage.NewEntityStore(store.DB())
    entities, err := entityStore.List(ctx, storage.EntityFilter{})
    if err != nil {
        return fmt.Errorf("list entities: %w", err)
    }

    vg := export.NewViewGenerator(export.ViewConfig{
        SchemaVersion:  "2.0",
        CrawlerVersion: "dev",
    })

    // 寫到 registry/ 根目錄（spec §60），不寫到 registry/views/
    expDir := "registry"
    if err := os.MkdirAll(expDir, 0755); err != nil {
        return fmt.Errorf("create export dir: %w", err)
    }
    if err := vg.GenerateViews(entities, expDir); err != nil {
        return fmt.Errorf("generate views: %w", err)
    }

    // 惡意報告（保留既有功能）
    if maliciousReport {
        if err := generateMaliciousReport(entities, maliciousDir, maliciousThreshold); err != nil {
            fmt.Fprintf(os.Stderr, "Warning: malicious report generation failed: %v\n", err)
        }
    }
    if injectionReport {
        if err := generateInjectionReport(entities, injectionDir); err != nil {
            fmt.Fprintf(os.Stderr, "Warning: injection report generation failed: %v\n", err)
        }
    }

    fmt.Printf("Exported %d entities to %s/\n", len(entities), expDir)
    entries, _ := os.ReadDir(expDir)
    for _, entry := range entries {
        if !entry.IsDir() {
            fmt.Printf("  - %s\n", entry.Name())
        }
    }
    return nil
}
```

**同步刪除**：
- `serverToEntity` helper（`cmd/crawler/main.go:491-509`）—不再需要
- `markdownExport` flag 與 placeholder（`main.go:480-484`）—已被 ViewGenerator 取代

**注意**：
- 路徑從 `registry/views/` 改為 `registry/` 根目錄（spec §60 結構）。**這項屬於 T100 的範疇，但因為改動點跟 export 同步，這裡順手做**。
- 若想分兩次 commit，可改為 `expDir := filepath.Join("registry", "views")` 留給 T100 改路徑。

**方案 B（保留兩個 binary 的差別）**：
- `cmd/crawler export`：保留既有 malicious/injection report 邏輯，**加上** view generation
- `cmd/export`：維持現狀（純 view generation）

兩者最終呼叫 `vg.GenerateViews(entities, dir)` 同一行。差異只剩「是否同時產 malicious/injection 報告」。T099 採方案 A 即可。

## 驗收標準

- [x] `cmd/crawler/main.go:runExport` 改為讀 `EntityStore.List`（commit `e8921f3`）
- [x] `cmd/crawler/main.go:runCrawl` 結尾的 malicious/injection report 區段也改讀 `EntityStore`（避免 legacy `GetServers` 來源）
- [x] `serverToEntity` 函式**保留**（依使用者要求 — 雖然目前 cmd/crawler 內無呼叫，但 `internal/coordinator/coordinator.go:572` 仍有同名 method 與之對應，外部仍可能參考）
- [x] `markdownExport` flag 與 placeholder **保留**（依使用者要求 — `--help` 仍會列此 flag，避免破壞 CLI 介面）
- [x] `go build ./...` 通過
- [x] `go test ./cmd/... ./internal/export/... ./internal/coordinator/... -v -count=1` 通過
- [x] 跑 `crawler export`（DB 有 entity 前提下）會在 `registry/` 產出至少 20 個 view 檔（已實測）：
  - `taiwan-ai-ecosystem.md`（列 8 個 T1+ entity）
  - `taiwan-mcp.md`
  - `taiwan-ai-agents.md`
  - `taiwan-ai-tools.md`
  - `taiwan-ai-data.md`
  - 加上 `collections` / `infrastructure` / `skills` / `tutorials` / `mcp-candidates` 等
- [x] malicious / injection report 仍正常產出（log 用 Warn 取代 fail-fast，避免單一報告失敗丟整個 export）
- [x] view 寫入路徑改為 `/data/registry`（commit `cf7c821`），透過 docker-compose bind mount 同步到 host
- [x] 端到端驗證：seed 30 筆 → 跑 `crawler export` → host 看到 20 個 §60 結構檔

## 執行紀錄

- 2026-09-07 12:50：改 `cmd/crawler/main.go:runExport` 與 `runCrawl` 結尾區塊，把 `store.GetServers()` + `serverToEntity()` 替換為 `entityStore.List(ctx, storage.EntityFilter{})`
- 2026-09-07 12:50：commit `e8921f3 feat(crawler): export and post-pipeline reports read from EntityStore`
- 2026-09-07 13:00：發現 view 寫到 `registry/`（相對 `/app`）在 container 內消失於 host，修正 coordinator `runRegistryViews` fallback 與 cmd/crawler `OutputDir` 預設改為 `/data/registry`，加上 malicious/injection report 子目錄也跟著改
- 2026-09-07 13:00：commit `cf7c821 fix(crawler): write registry views and reports to /data/registry`
- 2026-09-07 13:10：寫 `cmd/seed/main.go` 從 `registry/registry.json` seed 30 筆 legacy MCPServer 進 v2 entities，run `crawler export` 端到端驗證
- 2026-09-07 13:10：commit `9c2aff3 feat(cmd/seed): populate v2 entities from legacy registry.json for testing`
- 2026-09-07 13:12：host `./registry/` 出現 20 個 spec §60 結構檔，`taiwan-ai-ecosystem.md` 內含 8 個 T1+ entity 列表

## 備註

- 依賴 T097（差距分析）與 T098（coordinator 存 entity）完成
- 對應 spec §60 list 與 §64 DoD「MCP Server registry is generated as a filtered view of the Taiwan AI Ecosystem registry」
- **實際執行時的決策差異**：
  - 原本任務書規劃刪除 `serverToEntity` 與 `markdownExport`，實際**保留**（依使用者要求，避免破壞既有依賴與 CLI 介面）
  - 原本規劃 `expDir := "registry"` 寫到當前目錄，實際改成 `/data/registry` 對齊 docker-compose bind mount（commit `cf7c821` 額外處理）
- 風險：兩條 export 實作（cmd/crawler vs cmd/export）功能仍重疊，未來可考慮整合；現階段不影響產出
- 後續 T107（FP rate 驗證）會用到這條 export pipeline：跑 `cmd/migrate` 把 561 legacy reclassify 後，`crawler export` 就能產出 §60 list 含真實 Taiwan 分類
- 相關任務：T097（差距分析）✅、T098（persist entities）✅、T100（views 寫到 `registry/` 根目錄）— 已在 `cf7c821` 併入完成
