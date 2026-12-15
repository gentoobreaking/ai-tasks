---
github_issue: N/A
title: 指數/大盤 provider 與法人大盤
type: feat
priority: high
status: done
depends_on:
- T502-s-002-data-sources
- T503-s-003-trading-calendar
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-27
---

# T504 - 指數/大盤 provider 與法人大盤

規格：SCOPE_v0.2 §3.2(新增 metric 詞彙)、§11(S-004)、DATA_SOURCES_SPEC §3.10(conformance 測試)、§5(資料集)。S-004 依賴 S-002(資料來源調查)與 S-003(交易日曆)。來源為 TWSE/TPEx 官方 OpenAPI（T0），若無結構化來源則降級 TD，條款不明則標 UNAVAILABLE。
