---
github_issue: N/A
title: 來源獨立性與轉載偵測(證據叢集,evidence_cluster)
type: feat
priority: medium
status: pending
depends_on:
- T109-news-event-sources
- T201-thesis-fsm
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T209 - 來源獨立性與轉載偵測

## 目標
信心等級中的「獨立來源數」以證據叢集計算，避免同一來源被轉載多次而灌水。交付 `engine/gateway/clustering.py`（或對等模組）、migration（實作時下一個可用編號：`evidence_cluster` 表）。

## 驗收標準
- [ ] `evidence_cluster(cluster_id, evidence_id, method, similarity, created_at)`：append-only、衍生資料
- [ ] 叢集規則（任一成立即歸同叢集）：同一發布者網域（`domain_tiers.yaml` 正規化後）；文字相似度 ≥ θ（文字以 NFKC 正規化、去除站台樣板後，取字元 5-gram shingles，以 MinHash/SimHash 計算；暫定 θ=0.8，待評測調整）；明確的轉載標記（如標題或首段註明轉載自某來源）→ 歸入被轉載者所在叢集
- [ ] T0/T1 官方文件各自獨立成叢集（不與媒體合併）
- [ ] `confidence.py`（T-201）的「獨立來源」改為不同叢集數
- [ ] 評測集：≥ 10 組植入轉載/改寫（含完全轉載、標題改寫、節錄）與 ≥ 10 個非轉載的相似主題文章（負例）
- [ ] 驗收：植入集上 precision 與 recall 皆 ≥ 90%；θ 與樣板處理規則寫入 `docs/known_gaps.md`；翻譯與語意層改寫的轉載偵測列為已知限制

## 備註
規格：PHASE2 決議 1 與 T-209。叢集結果影響 T-201 信心等級與 T-304 矛盾處理（source_error 判定）。網域正規化沿用 T-109 的 `domain_tiers.yaml`。