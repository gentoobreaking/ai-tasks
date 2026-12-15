---
github_issue: N/A
title: 簡報 LLM 解讀(可選;仍須通過追溯檢查)
type: feat
priority: medium
status: done
updated: 2026-11-27
depends_on:
- T511-s-011a-briefing-template
- T106-synthesizer-renderer
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-27
---

# T512 - 簡報 LLM 解讀(可選)

## 目標
實作簡報 LLM 解讀（可選；仍須通過追溯檢查 T-107）。LLM 僅負責解讀與文字，數字以佔位符渲染並經 T-107 追溯檢查。stance 階段 2（方向性結論）僅於經前向校準並由使用者核可後才開啟。

依據 SCOPE_v0.2_MULTI_ASSET.md §8.4(stance 階段 2)、§11(S-011b)、ROADMAP.md。

## 驗收標準
- [ ] LLM 解讀輸出為 MemoDraft 與簡報文字，數字以 `{{claim:<uuid>}}` / `{{metric:<id>}}` 佔位符表示
- [ ] 渲染失敗條件：佔位符引用的 Claim 必須為 VERIFIED 且 `published_at <= as_of`；否則渲染失敗
- [ ] T-107 追溯檢查：備忘錄 100% 數字可追溯到 VERIFIED Claim 或 Metrics Engine 輸出；違規 > 0 → 簡報不得標為「已發佈」
- [ ] stance 階段 2(經前向校準並由使用者核可後才開啟)：開啟 `偏多 / 中性 / 偏空 / 資料不足`；開啟條件全部成立：(1) stance 已持續事前登記(寫入 `prediction`, `target_metric='stance:<symbol>'`, 含資料快照、評估期間與評估指標)；(2) 累積至少 N 個交易日紀錄[暫定:60]與足夠樣本；(3) 校準報告(命中率、相對基準、各分數區間實際分布)經使用者核可；(4) 簡報須附該階段的前向命中率與樣本數
- [ ] 每個結論附失效條件(量化,可由程式檢查)
- [ ] 資料不足項超過門檻 → `資料不足`；LLM 只能撰寫解讀文字，不得自行打出數字
- [ ] `stance.yaml`(版本化)明列各項權重與門檻；權重與門檻為[暫定]，不宣稱預測效力
- [ ] 測試：佔位符渲染；未驗證 Claim 被拒；stance 階段 1 不輸出單一方向；T-107 違規擋下未追溯數字
- [ ] `make check` 全綠

## 備註
規格：SCOPE_v0.2 §8.4(stance 分階段開放)、§11(S-011b)。S-011b 依賴 S-011a(簡報範本版)與 T-106b(LLM Draft)。預測追蹤規則：預測必須事前登記(`prediction` 表)，歷史重播評估禁止作為預測準確度證據(RESEARCH_LOOP §12)。
