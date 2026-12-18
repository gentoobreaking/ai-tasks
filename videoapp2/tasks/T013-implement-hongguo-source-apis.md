---
id: T013
project: videoapp2
source_project: videoapp2
title: 紅果站源完整實作：內容 API 全串接（首頁/分類/搜尋/詳情/選集/播放地址）
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: high
type: feature
status: in-progress
created: 2026-12-18
updated: 2026-12-18
estimate: 5 天
depends_on: []
github_issue: ""
---

# T013 - 紅果站源完整實作：內容 API 全串接

## 目標

將 `source:hongguo` 從 TODO 存根改為完整可用的紅果短劇站源：六個 `SourceModuleContract` 方法全部串接真實 API，登入/註冊/驗證碼與既有 `HongguoApiClient` 整理為一致的會話流程。

## 背景

- 目前 `HongguoSourceModule` 的 `getFeaturedVideos / getCategoryVideos / searchVideos / getVideoDetail / getEpisodes / resolvePlayUrl` 全部回傳 `emptyList()` / `null`（程式碼內標註 TODO），紅果站源目前完全不可用。
- `HongguoApiClient` 已有 login / register / sendSms / getUserInfo 等基礎方法，需擴充內容類 API。
- 參照 **HGTV dev branch**（pan8664716/HGTV）：平台協議（介面、簽名、解析、加密、會話）全部封裝於站源模組內，殼層零業務邏輯 —— 本專案以 `source:hongguo` 模組承載相同職責，協議變更只改模組、不動殼層。
- 參照 **guoapp**（Xanerix/guoapp）內建紅果站源功能範圍：首頁推薦、分類、搜尋、詳情（集數/完結/分類/播放量/標籤/簡介）、選集（VIP 標記、續播定位）、播放地址解析、登入/註冊/驗證碼。
- 專案方向：合併三者為輕量但功能完整的 video player，**紅果為內建第一站源**，優先於其他站源可用。

## 驗收標準

- [ ] `HongguoApiClient` 擴充內容 API：首頁推薦、分類列表、分類影片（分頁）、搜尋、影片詳情、集數列表，全部為 suspend + 統一錯誤處理
- [ ] `HongguoSourceModule` 六個契約方法改為呼叫真實 API 並映射為 `core/model/Video`（含 episodes 的 videoId/index/durationMs/playUrl/isVip）
- [ ] `resolvePlayUrl` 回傳可播放直鏈（m3u8/mp4），失敗時回傳 `null` 不拋例外崩潰
- [ ] 登入/註冊/驗證碼流程可在 UI 觸發，成功後將 token 寫入 `SessionManager`（`shared/session/SessionManager.kt`），不另建儲存
- [ ] 站源管理介面（TvSourceManagerActivity / PhoneSourceManagerActivity）可看到紅果為「已安裝/啟用」狀態
- [ ] 功能驗證：以 log 或單元測試確認至少一個分類取得非空影片列表，且詳情頁含 ≥1 個可解析集數
- [ ] 所有 endpoint / 簽名 / header / 加密集中於模組內，殼層（app/feature-*）零紅果專屬程式碼

## 產出

- 修改 `android/source/hongguo/src/main/kotlin/com/videoapp2/source/hongguo/network/HongguoApiClient.kt`
- 修改 `android/source/hongguo/src/main/kotlin/com/videoapp2/source/hongguo/HongguoSourceModule.kt`
- 視需要新增 `android/source/hongguo/src/test/` 單元測試（JVM，MockWebServer 或固定 fixture）

## 備註

- 紅果 API 域名（`api5-normal-sinfonlineb.fqnovel.com`）與協議可能變動：所有連線細節封裝於 ApiClient，變更時只動模組。
- 維度控制在「輕量」：不實作 guoapp 的投屏、多用戶、備份等進階功能。
- token 過期重整（`AppConfig.Account.REFRESH_THRESHOLD_MIN`）可於登入流程先求有，再求完整。
- 與 T016（TV 播控）解耦：本任務只求站源資料層可用，UI 層由 TV 相關任務驗收。

---

## 執行紀錄（2026-12-18）

**已完成（commit bfc2cc4）**

線上實測（hgApi probe，未登入）確認可用端點：
- `GET /reading/bookapi/bookstore/homepage/v1/` → code=0，31 部影片（真實 book_id/封面/簡介/作者/分類）
- `GET /reading/bookapi/new_category/video/info/v1/` → code=0，224 個分類

已落地：
- [x] `HongguoApiClient.fetchHomepage/fetchCategories`（沿用 ss_queries/ttEncrypt 簽名鏈）
- [x] 六個契約方法：首頁/分類/搜尋/詳情走推薦流 + 10 分鐘 TTL 快取與本地過濾（分類內容與搜尋為「只搜當前站源」降級，行為同 guoapp）
- [x] `HongguoContent` 模型：可空降級 + 字串數字穩健解析
- [x] 登入/註冊成功後 token 寫入 `SessionManager`
- [x] `SourceModuleManager.registerBuiltinModule`：紅果登記為「已安裝/啟用」
- [x] 清理死碼：移除 `ui/` 套件與登入佈局（manifest 修正）
- [x] 6 項 JVM 單元測試全綠（fixture 為線上真實回應截錄）；`:app:assembleDebug` / `:app:lintDebug` 通過

**未完成（阻塞：播放鏈全部需登入態，線上實測為證）**

- [ ] `getEpisodes`：官方 `video_tab/video_detail`、`app/book/book_detail` 未登入回空/USER_NOT_LOGIN
- [ ] `resolvePlayUrl`：`media/play/strategy`、`shortbuy_api/get_feed` 未登入回 SERVICE_ERROR

後續（需登入態或真機驗證）：登入 UI（殼層）串接 → 以登入態補測
`video_detail → video_model → play strategy` 鏈（HGTV dev 協議：
`video_detail.data.video_data` 帶 contentType=1004 MotionComic / videoPlatform=3 Outer），
再由本模組實作 getEpisodes 與 resolvePlayUrl。