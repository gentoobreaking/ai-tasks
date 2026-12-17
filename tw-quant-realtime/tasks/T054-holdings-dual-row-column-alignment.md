---
id: T054-holdings-dual-row-column-alignment
title: 持股頁雙軌列欄位對齊修正（L2 每個值對齊 L1 對應欄位下方）
status: done
depends_on:
- T050-holdings-layout-two-line
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17
---

## 問題（使用者截圖回報）
持股頁個股列雙軌排版有三個缺陷：
1. L2 註解沒有對齊 L1 欄位：`(-13.39%)`、`（每股 0.138）` 全擠在左側，
   而 L1 的對應欄位（未實現損益、預計月配息）在右側。
2. L1 的「未實現損益」格把 `(-17.54%)` 括號註解也塞進去、「預計月配息」格塞了
   `（每股 0.138）`——既超寬溢出，又和 L2 職責重疊。
3. 十欄總寬超過視窗時 `flex-wrap` 整排換行，欄位位置漂移；且無橫向捲動。

根因：`.hd-head` / `.hd-sub` 用 `min-width` + `flex-wrap:wrap`，L2 只靠 4 個
min-width 無法對應 L1 十欄的實際位置。

## 修法
- 改用**固定寬度格子**（`flex:0 0 Wpx` + `nowrap` + 溢位省略），三行（標題列／L1／L2）
  共用同一組欄寬規格 `hdColW`，L2 沒有值的欄以同寬空格佔位（缺資料顯示 —），
  確保數值落在 L1 同一欄正下方。
- L1 只放金額（`未實現損益`＝金額、`預計月配息`＝總額），括號註解歸 L2。
- `#hd-rows` 加 `overflow-x:auto`：窄視窗改橫向捲動而非換行，標題列同寬一起滾。
- 展開的交易明細列（hdDetail）一併改固定寬度，避免橫滾時左縮破型。
- 欄寬／字級／間距微調：十欄總寬 914px，一般視窗完整入鏡、無截斷。

## 附帶修掉的回歸（本次重構引入）
`renderHoldingsTable` 內新的表格欄位陣列原本取名 `hdCols`，與模組層級
`let hdCols`（欄位顯示狀態）**同名遮蔽**，導致自訂檢視的 `.hd-col` change
監聽器賦值時噴 `TypeError: Assignment to constant variable`——勾選完全失效。
已改名 `hdColSpec` 修正。

## 驗收
- [x] L1/L2 每欄 left 座標逐一相等（8 列全測，誤差 0）
- [x] 無內容被截斷（含 0050 的 `104.90 TWD`）
- [x] 自訂檢視隱藏欄位（shares/avg/day/txn）後剩 6 欄，L2 三值仍各自對齊、localStorage 有存、0 console error
- [x] node --check；go test / gofmt / go vet 全綠

## 結案紀錄（2026-12-17）
- 雙軌列對齊完成；另修 `hdCols` 同名遮蔽導致自訂欄位勾選失效的回歸。
- live 截圖確認：00406A 等 8 列十欄完整可見、L2 值精準落在 L1 同欄下方。