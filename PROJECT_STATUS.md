# 意嘉行 SEO/GEO 專案狀態

- 更新時間：2026-12-10（台灣時間）
- Source of Truth：GitHub `dsf430-stack/myfirstproject` 的 `main` + 本檔
- 網站：https://dsf430-stack.github.io/myfirstproject/
- 最新已驗證網站程式 commit：`201377a5d0a72a632a085d0dc9510be2f1238193`；其後 main 的提交為接力規則與 checkpoint 文件更新。
- Pages 部署：run `36789414029` **SUCCESS**
- SEO evidence integration：run `36789414271` **SUCCESS**；不是失敗。Crawl4AI 初始安裝時間較長，但安裝、上游測試、live crawl、Jev 與 Action Engine 都完成。
- 永久 checkpoint：`tools/seo-evidence/yao_geo/checkpoints/2026-10-01/`

## 2026-12-10 修復紀錄（收尾／驗收）

- 第二輪後續：首頁「關於意嘉行」段落 .head p 顏色由 #607685 改為 #40596b，提升該段在淺灰底上的對比度，待 PageSpeed 重跑確認無障礙分數。

- 改了什麼：首頁 H1 改為「高雄台南大量洗毛巾、洗衣服、床單床巾到府收送｜意嘉行」（原口號改為 H2 副標）；三組 FAQ 合併為一組，可見 9 題＝JSON-LD FAQPage 9 題；LocalBusiness 補 openingHours 08:00–18:00（無 dayOfWeek）；補烘乾說明；首屏＋頁尾 LINE 按鈕＋手機浮動按鈕。五張服務頁（clinic、aesthetic、longterm-care、salon-spa、rehab）補首屏＋頁尾 LINE CTA、浮動按鈕、統一頁尾；範例詢問句改為一鍵複製＋現有 LINE 連結；clinic 去復健內容、補「服務範圍在哪裡？」；salon-spa 新增 2 題 FAQ、rehab 新增 2 題。地區頁（高雄、台南）與兩指南頁補首屏＋頁尾 LINE、浮動按鈕、統一頁尾，修雙重編號、高雄 meta description、服務範圍澄清為只限高雄台南；兩指南頁文末加服務連結＋LINE 引導、表格已有 .table-wrap 橫向捲動；404 已擴充。sitemap 10 頁 lastmod 全數更新為 2026-12-10（含本次改動的 index 與五張服務頁）。浮動 LINE 按鈕統一為手機才顯示（與首頁 .mobile-cta 的 ≤820px 斷點一致）：service-pages.css 及兩指南頁各加一段 @media（min-width:821px）隱藏 inline position:fixed 浮動按鈕；此前除首頁外 9 頁桌機也會顯示浮動按鈕。
- 未修什麼：未新增未經確認的價格、設備品牌、消毒／醫療級效果承諾、營業日；營業日仍維持「出發前先透過 LINE 確認」，未編造週幾營業；未寫溫度數字、未編造 PageSpeed 分數。hero-laundry.svg 經逐頁核實全站 11 頁零引用（hero 圖片實際用 hero-laundry.webp），建議刪除，但本次未刪，待 GitHub 操作時刪除。未改動 .github/workflows、tools/、business-development/ 的 pipeline 設定；未 push、未做任何需要 GitHub 帳號的操作。
- 已知限制：根目錄 robots／sitemap 缺口無法由本 repo 修復（GitHub Pages 專案子路徑限制；Jev 以網域根目錄檢查造成的相關誤報已留 REVIEW，見下方）。PageSpeed 未實測、未編造分數。PageSpeed 提到的快取生命週期問題（首頁約 85 KiB 資源）是 GitHub Pages 平台層的快取設定，無法由本 repo 的檔案修復，列為已知限制、未修，不得假裝已修。LINE 預填連結因格式未確認，改用一鍵複製＋現有 LINE 連結 https://line.me/ti/p/~gov1977。本地驗收僅以文字讀取逐頁核對（H1、LINE 連結、FAQ 題數、內部連結），未執行建置、測試或部署驗證；部署後仍須確認 Pages 部署與 live 頁面。
- 圖片待辦（2026-12-10 核實）：hero-laundry.webp 僅首頁實際以 &lt;img&gt; 顯示（另 stain-removal-guide、laundry-ingredients-guide 兩頁僅 og:image／schema 引用，未渲染為圖片）；首頁 hero 已有 width/height 556×425、loading="eager"、fetchpriority="high"，無 lazy／尺寸缺失。檔案本身壓縮（PageSpeed 提示首頁約 30-35 KiB）需二進位圖片處理，文字工具無法執行，本輪未壓縮，列為待辦。
- 驗收結果（2026-12-10）：11 頁每頁皆有 LINE 連結且 ID 均為 gov1977；每頁有且只有一個 H1；可見 FAQ 與 JSON-LD FAQ 題數：index 9＝9、clinic 3＝3、aesthetic 2＝2、longterm-care 3＝3、salon-spa 3＝3、rehab 4＝4、kaohsiung 6＝6、tainan 3＝3、stain-removal-guide 3＝3；laundry-ingredients-guide 無 FAQPage（僅 Article schema，不比對）；404 無 FAQ。內部連結皆指向 repo 內存在的頁面；未見亂碼或重複編號。惟高雄、台南頁可見 FAQ 題序與 JSON-LD 題序不同（題目集合一致，僅順序不同），未調整。

## DONE

- 保留既有 Crawl4AI → Evidence → Yao GEO → Jev SEO → SEO/GEO Action Engine 流程，沒有建立第二套系統。PR #2（Yao 整合）及 PR #3（既有頁面修正）已合併 main。
- PR #3 將已確認的高雄／台南到府收送資訊及路線確認條件放在既有服務頁；加強既有污漬與洗衣成分指南；調整自然中文問題與去重。沒有新建 doorway pages，沒有把乾洗、洗鞋或特殊衣物服務寫成已提供。
- 工具版本：Crawl4AI `0.9.4`（官方 commit `133e1d92e37885dfccc03ea2e3687d06c98b7ceb`）；Jev SEO `0.1.1`；Yao GEO Skills pinned commit `0ab6432d51b5052ef7dbcb388b0a8f1e46c95e6f`。Crawl4AI 與 Jev 均使用隔離 Python venv，未污染系統 Python；DataForSEO、PageSpeed API、TypeSafe/付費 API 未使用。
- GitHub Actions：Crawl4AI 上游測試、專案 evidence 測試、Yao GEO validator/tests、Chromium/JavaScript smoke、Pages build 均 SUCCESS。
- Crawl4AI live crawl：11 個第一方 URL 全為 HTTP 200、0 錯誤；專案路徑 robots.txt 200、sitemap.xml 200（10 URLs）。原始、結構化、Markdown evidence 與 content hashes 已保存於 checkpoint。
- Query / Question Universe：116 題；107 COVERED、9 PARTIAL、0 MISSING。Action Engine：KEEP 107、MODIFY 0、CREATE 0、REVIEW 9。9 題只涉及尚未確認的乾洗／直接洗鞋服務事實；沒有將 PARTIAL 誤當成「未提供」。
- Yao GEO page/content audit：11 頁、0 findings。公開來源比較 **SUCCESS**：3 個競品頁與 4 個引用來源均成功抓取，無抓取失敗；僅比較主題與缺口，沒有複製競品文字。
- Jev audit 使用低成本離線模式：版本 0.1.1，score 60/C，20 個 crawl records、13 findings、11 technical actions。該分數受未使用付費/外部補充資料限制，不能代表搜尋排名、流量、Core Web Vitals 或 AI 引用表現。原生 audit.json、Markdown、HTML、PDF、XLSX 已永久保存在 checkpoint 報告目錄。
- Jev 對 GitHub Pages 專案子路徑以網域根目錄檢查，造成 root robots/sitemap、root .html 404、HTTP redirect、首頁 alias/canonical 等誤報。Action Engine 已把 11 個 Jev technical actions 全部設為 **REVIEW**；保留既有 project-path robots/sitemap、GSC、canonical 與首頁別名，不依這些 root-origin 誤報修改網站。

## FAILED

- 最新 main run 無失敗。歷史 run `36727771301` 曾因 CI 對官方引用頁收到 HTTP 403 而失敗；已改為明確記錄 probe 狀態並由其他證據流程繼續，後續 main run `36728426806` 與最新 run `36789414271` 均成功。不可把 403 偽裝為 HTTP 200。

## BLOCKED / REVIEW

- 尚待業主確認的服務事實：意嘉行是否提供乾洗、是否直接洗鞋、羽絨衣／西裝／絲／羊毛／皮革或麂皮的接件範圍，以及窗簾／制服／旅宿餐飲布品等項目的服務範圍和條件。未確認前維持 REVIEW，不宣稱有或沒有。
- Jev root-origin path mismatch 為工具範圍限制；不破壞既有 GitHub Pages 子路徑、GSC、SEO/GEO 設定來遷就該誤報。
- 本輪沒有 DataForSEO、PageSpeed、GSC performance data，亦沒有測量實際排名或 AI citation 增長。

## NEXT

1. 請業主確認上方列出的服務項目；對方競品提供的服務僅作研究線索，不能推論意嘉行也有或沒有。
2. 只把已確認的項目補進目前既有頁面與 FAQ/schema，沿用同一 Actions pipeline 做 build、crawl、Jev、Yao 與 Action Engine 驗證。
3. 有可用 Search Console 資料時納入後續 evidence；持續將 Jev 子路徑誤報留在 REVIEW，直到 Jev 能正確支援 project path。

## Checkpoint files

`tools/seo-evidence/yao_geo/checkpoints/2026-10-01/` 保存 `checkpoint.json`、Question-to-URL coverage、Action Engine decisions、Crawl4AI manifest/pages、Yao page audit、公開來源比較、Jev summary 及原生報告格式。GitHub Actions artifact `11131755678`（run `36789414271`）另保存完整 raw crawl evidence，artifact 到期日 2026-12-29。


## MarketingSkills integration

- 已接入 `coreyhaines31/marketingskills`，固定上游 commit `5b2c0007766c6a1cf1d53fd8fc73e979e0821022`。
- 啟用 6 個 skills：`seo-audit`、`ai-seo`、`competitor-profiling`、`cro`、`analytics`、`marketing-loops`。
- 定位為既有 pipeline 的 advisory / orchestration layer；不建立第二套 SEO 系統，不取代 Crawl4AI、Yao GEO、Jev SEO 或 Action Engine。
- CI 會 checkout 固定 commit 並驗證 6 個 `SKILL.md` contract 存在；本地 integration contract 另有 unittest。
- 商業目標：2026-10-15 前至少產生 1 個有效詢價；優先市場為長照護家／護理之家／住宿式長照。


## UI/UX Pro Max integration（2026-10-01）

- 已將 `nextlevelbuilder/ui-ux-pro-max-skill` 的 UI/UX 原則接入現有網站品質層，不建立第二套網站；參考上游 v2.x 的 accessibility、responsive、interaction、typography 與 pre-delivery anti-pattern checks。
- 首頁已完成第一輪 UI/UX 改善：44px+ 可點擊區、鍵盤 skip link / focus-visible、CTA hover feedback、手機固定「查看服務／LINE 詢價」、手機 safe-area、Hero 服務重點 chips、FAQ 卡片化、連結辨識、版面與字級響應式優化、reduced-motion 保留。
- 未修改既有 SEO title/meta/canonical/schema 內容、服務事實、URL 架構、Crawl4AI/Yao GEO/Jev/Action Engine；乾洗、洗鞋等未確認服務仍維持 REVIEW。
- UI commits：`a0d731c0b9348f7b48d07ff27809f09bebd0aea4`、`1d5d43d0013956d9a07a02059e920759b37a360c`。
- NEXT：等待 GitHub Pages 部署後做 live desktop/mobile smoke；若 CI 或 live render 有問題，僅修 UI 層，不回退已驗證 SEO/GEO。

## 2026-10-02 當日執行 checkpoint

- 商業目標不變：2026-10-15 前至少 1 個有效客戶詢價；尚未確認達標。
- GSC settled through：2026-09-29。15+ 字 query = 0；10+ 字 query = 0，因此依既定規則改優先處理收錄、曝光、頁面可發現性與 CRO。
- GSC page performance（近 28 settled days）：首頁 28 impressions / 0 clicks / avg position 3.79；clinic 8 / 0 / 2.50；kaohsiung-commercial 7 / 0 / 2.43。
- 長照頁 URL Inspection：NEUTRAL；coverage = URL is unknown to Google；last crawl = null。這是目前長照頁主要 SEO 阻塞，非 robots/noindex 或 CI build failure。
- sitemap 已於 2026-10-02 重新提交，0 warnings / 0 errors；本輪不重複提交。
- CRO 修改 commit：`c21cd7ffbcdf1845c4be0043c62bb5c799743cc2`。長照頁首屏新增直接 LINE 詢價入口與「地區＋主要布品＋大約數量＋每天/每週頻率」最小詢價格式；未新增未確認服務、價格、認證、消毒或效果承諾。
- Pages deployment run `36963259202`：SUCCESS。
- SEO evidence run `36963259864`：SUCCESS。
- NEXT：不要重複改長照頁文案或重送 sitemap；優先提升長照 URL 的站內發現訊號與追蹤 GSC 首次 crawl/indexing，待 query 出現後再依 15+ / 10+ 長尾與 position 10–20 規則做下一輪 on-page 修改。

### 2026-10-02 continuation — discovery signal

- Confirmed long-term-care URL already has internal links from homepage, Kaohsiung, Tainan and clinic pages; no missing-link fix was needed.
- Found sitemap freshness mismatch: long-term-care page changed on 2026-10-02 while sitemap lastmod still said 2026-09-30. Fixed only this evidence-backed mismatch in commit `96b5cce6084256d93c12ecb5d5e412ec16adcce5`.
- Public SERP research confirms the target market vocabulary includes 一般護理之家、住宿式長照機構、老人福利機構; official/public sources also show bed/linen storage and laundry-room context. Treat these as market/evidence vocabulary, not as claims that 意嘉行 provides any unconfirmed process or compliance service.
- Do not create extra doorway pages from these terms. Keep the existing long-term-care page as the primary target until Google first crawls/indexes it.
- NEXT: verify Pages deployment for `96b5cce`; after deploy, continue GSC inspection tracking. Do not resubmit sitemap unless evidence changes.

### 2026-10-02 continuation — homepage discovery path

- Latest prior Pages run `36979367475` for checkpoint `9b412b0`: SUCCESS. SEO evidence `36979368366` was still running when this continuation began.
- GSC recheck: long-term-care URL remains `URL is unknown to Google`, last crawl null. Settled through 2026-09-29; query rows remain 0; page rows remain homepage 28 impressions, clinic 8, Kaohsiung commercial 7, all 0 clicks.
- Existing homepage industry card already linked to long-term-care. Found an earlier high-priority audience block stating 長照護家／護理之家 are the priority audience but it was plain text. Added one descriptive first-party link from that priority block to the existing long-term-care canonical URL; no new page and no new service claim. Commit `40ccc782b85c816d30f374acae0dc49a9f44f845`.
- New runs: Pages `36979553647`; SEO evidence `36979554233`. Verify before further on-page changes.
- NEXT: after successful deploy/evidence, re-inspect long-term-care URL. Do not add more internal links unless crawl/index evidence still fails after Google has had time to process the deployed discovery signal.

## SEO Command Center integration — zero-spend mode (2026-10-02)

- Added `testedmedia/seo-command-center` as an optional quantitative intelligence layer, pinned to upstream commit `41b9603968588d9a6175248c653107b82173391a` (MIT).
- Integration contract: `tools/seo-evidence/seo_command_center/integration.json`.
- Mode is explicitly `zero-spend`: `enabled=false`, `paid_api_calls_allowed=false`. No DataForSEO credentials are stored and no DataForSEO API/setup balance call was executed.
- Position in the existing system only: SEO Command Center/DataForSEO → Crawl4AI → Yao GEO → Jev SEO → SEO/GEO Action Engine. It does not create a second SEO system and does not replace GSC/public evidence.
- Intended future capabilities if paid access is explicitly enabled later: rank tracking, keyword research, competitor gap, AI Overview visibility, site health, link gap, local map grid, Site Explorer.
- Integration commit: `5d619571ed99cecfb39e594cd4ed953bf53e26f5`.
- COST STATE: USD 0 incurred by this integration. Do not enable paid DataForSEO calls without an explicit future user instruction.

### 2026-10-02 continuation — validation and conversion measurement audit

- Latest zero-spend integration verification completed: Pages run `36985132566` SUCCESS; SEO evidence run `36985132959` SUCCESS. Earlier SEO evidence runs `36979554233` and `36979368366` also SUCCESS. Cancelled Pages runs were superseded by later commits, not build failures.
- GSC recheck remains settled through 2026-09-29: homepage 28 impressions / 0 clicks / avg position 3.79; clinic 8 / 0 / 2.50; Kaohsiung commercial 7 / 0 / 2.43; query rows 0.
- Long-term-care inspection remains `URL is unknown to Google`, last crawl null. Sitemap remains pending with 0 warnings / 0 errors. Because the 2026-10-02 discovery changes have not yet been processed, do not add more links/content or resubmit the sitemap this round.
- Conversion measurement audit found no repository code for gtag, Google Tag Manager, dataLayer, analytics, or conversion events. Therefore the site currently has no verified first-party event instrumentation for LINE CTA clicks. Do not claim LINE clicks or valid inquiries from SEO without an external verified source.
- No paid SEO API calls were made; SEO Command Center remains zero-spend and disabled for DataForSEO.
- NEXT: wait for new GSC maturity / first crawl signal before further long-term-care on-page changes. Separately, if an existing analytics property/measurement ID becomes available, add privacy-safe LINE CTA click measurement into the existing site rather than creating a second analytics system.

### 2026-10-02 continuation — homepage CTR intent alignment

- Checkpoint `e0118b42` triggered Pages run `36986368637` and SEO evidence run `36986369225`; both were still in progress at the start of this round.
- GSC remains settled through 2026-09-29 with no query rows and no first crawl for long-term-care. No further long-term-care edits or sitemap resubmission were made.
- CTR audit of the three pages with impressions found titles/descriptions already specific. Public SERP evidence repeatedly uses 到府收送 as a core Kaohsiung/Tainan laundry intent, and 意嘉行's Kaohsiung/Tainan pickup/delivery is already a confirmed business fact present in the homepage description.
- Changed homepage title only from `意嘉行｜高雄・台南洗毛巾、洗衣服、床單床巾送洗` to `高雄台南洗衣到府收送｜毛巾、衣物、床單床巾｜意嘉行`. Commit `c8f40edca523f5c2bc96ee71d04385caceffe897`.
- This is a CTR/search-intent alignment change, not a new service claim. Do not change it again until post-change GSC data matures enough to compare impressions/CTR.
- NEXT: verify Pages + SEO evidence for `c8f40ed`; then wait for settled post-change GSC data before judging title performance. Continue long-term-care crawl/index monitoring separately.

### 2026-10-02 continuation — sitemap coverage/freshness verification

- Checkpoint `80b72fb` Pages run `36986460270` completed SUCCESS. SEO evidence `36986461127` was still in progress at the start of this round; do not treat in-progress as failure.
- GSC remains settled through 2026-09-29; long-term-care remains unknown to Google with no crawl; sitemap remains pending with 0 warnings / 0 errors. No long-term-care content/link changes and no sitemap resubmission were made.
- Audited repository HTML vs sitemap: 12 HTML files exist; excluding `404.html` and the Google verification file leaves exactly 10 intended indexable pages, all 10 already present in sitemap. No missing-page discoverability defect found.
- Found one freshness mismatch caused by the immediately prior homepage title update: homepage sitemap `lastmod` was still 2026-09-30. Updated only homepage `lastmod` to 2026-10-02 in commit `a086b768f24b79c7ceb9a56103e2f49bc87a8da1`.
- Do not resubmit sitemap merely for this lastmod correction; let the already-pending submission process it.
- NEXT: verify current-head Pages/SEO evidence. Do not alter homepage title until post-change GSC data matures; do not alter long-term-care until first-crawl/index evidence changes.


## PERMANENT HANDOFF CHECKPOINT — 2026-10-02

This checkpoint is the authoritative handoff point for continuing the 意嘉行 SEO/GEO project after the current ChatGPT conversation is deleted. Always restore from latest GitHub `main` plus this `PROJECT_STATUS.md`; do not depend on chat history.

### DONE

- Existing execution chain remains one system: SEO Command Center (optional external intelligence, zero-spend) → Crawl4AI → Yao GEO → Jev SEO → SEO/GEO Action Engine, with MarketingSkills advisory/orchestration. Do not create a second SEO system.
- MarketingSkills pinned upstream: `coreyhaines31/marketingskills@5b2c0007766c6a1cf1d53fd8fc73e979e0821022`; enabled contracts: seo-audit, ai-seo, competitor-profiling, cro, analytics, marketing-loops.
- SEO Command Center pinned upstream: `testedmedia/seo-command-center@41b9603968588d9a6175248c653107b82173391a`. Integration contract: `tools/seo-evidence/seo_command_center/integration.json`.
- SEO Command Center is ZERO-SPEND: `enabled=false`, `paid_api_calls_allowed=false`; no DataForSEO credentials stored and no paid DataForSEO calls are permitted without explicit future user approval.
- Confirmed business facts allowed in copy: pickup/delivery in Kaohsiung and Tainan; recurring/high-volume laundry for confirmed business/institution audiences and confirmed washable items already represented in the site. Do not invent prices, certifications, disinfection, guarantees, or unconfirmed service categories.
- Long-term-care CRO improvement commit: `c21cd7ffbcdf1845c4be0043c62bb5c799743cc2`.
- Long-term-care sitemap freshness commit: `96b5cce6084256d93c12ecb5d5e412ec16adcce5`.
- Homepage long-term-care discovery-link commit: `40ccc782b85c816d30f374acae0dc49a9f44f845`.
- SEO Command Center zero-spend integration commit: `5d619571ed99cecfb39e594cd4ed953bf53e26f5`.
- Homepage CTR/search-intent title test commit: `c8f40edca523f5c2bc96ee71d04385caceffe897`. Current title: `高雄台南洗衣到府收送｜毛巾、衣物、床單床巾｜意嘉行`. Do not change again until post-change GSC data matures.
- Sitemap audit found exactly 10 intended indexable pages; no indexable page is missing. `404.html` and Google verification HTML are intentionally excluded.
- Homepage sitemap lastmod updated to 2026-10-02 in commit `a086b768f24b79c7ceb9a56103e2f49bc87a8da1`.
- Conversion instrumentation audit found no existing gtag/GTM/dataLayer/conversion event code. Do not claim LINE clicks or valid inquiries from SEO without a verified external source/analytics integration.

### VERIFIED STATE AT HANDOFF

- Current pre-handoff checkpoint commit: `cd2076a35492ed09f7fc3c2491ee5a5fc996587b`.
- Pages run `36986599893` for `cd2076a3`: SUCCESS.
- SEO evidence run `36986600224` for `cd2076a3`: IN_PROGRESS at handoff time; recheck it first on resume. In-progress is not a failure.
- SEO evidence runs `36986461127`, `36986447411`, `36986369225`, `36985132959`, and `36985117407`: SUCCESS.
- Cancelled Pages runs immediately superseded by later checkpoint commits are not site failures; latest successful Pages deployment is authoritative.

### GSC STATE AT HANDOFF

- Last verified settled-through date: 2026-09-29.
- Query dimension: 0 rows, including the established 15+ / 10+ long-tail rule; do not fabricate query conclusions.
- Page performance: homepage 28 impressions / 0 clicks / avg position 3.79; clinic 8 / 0 / 2.50; Kaohsiung commercial 7 / 0 / 2.43.
- Long-term-care URL inspection: `URL is unknown to Google`; last crawl null. This remains the primary crawl/index blocker.
- Sitemap submission: pending, 0 warnings, 0 errors. Do not resubmit unless evidence changes.
- Because discovery/internal-link/sitemap signals were changed on 2026-10-02, do not keep adding links/content while Google has not processed them.

### BLOCKED / WAITING ON EXTERNAL SIGNAL

- Google has not first-crawled the long-term-care URL.
- GSC data has not matured beyond 2026-09-29.
- Valid customer inquiry has NOT been verified yet.
- No analytics measurement ID/property is available in the repository, so privacy-safe LINE CTA event measurement cannot be wired into an existing analytics system yet.
- DataForSEO remains intentionally disabled to keep cost at USD 0.

### NEXT — RESUME WITHOUT CHAT HISTORY

1. Fetch latest GitHub `main` and `PROJECT_STATUS.md` first; newer commits/checkpoints override this snapshot.
2. Recheck SEO evidence run `36986600224` and latest Pages run. If failed, inspect root cause, minimally fix, rerun, verify; do not redo successful work.
3. Check GSC settled-through date, query rows, page performance, sitemap state, and long-term-care URL inspection.
4. If long-term-care is still unknown/no crawl and sitemap is still pending with no errors, WAIT for a changed Google signal; do not add duplicate internal links, resubmit sitemap, create doorway pages, or rewrite the page again.
5. If GSC query data appears, apply the existing rule: first regex `^.{15,}$`, then `^.{10,}$` if sparse; prioritize queries with average position 10–20 and meaningful impressions.
6. Do not judge or modify the new homepage title until post-2026-10-02 settled GSC data is available.
7. If a verified existing analytics property/measurement ID becomes available, add privacy-safe LINE CTA click measurement into the current site; do not create a parallel analytics stack. A click is not automatically a valid inquiry.
8. Commercial goal remains: at least 1 VERIFIED valid customer inquiry by 2026-10-15. When verified, record GOAL ACHIEVED and stop unnecessary changes.
9. Only stop/ask the user for login, 2FA, CAPTCHA, required permission, high-risk irreversible action, explicit paid-API approval, or a genuine external blocker.

### ONE-LINE NEW-CHAT RESUME COMMAND

`繼續意嘉行：讀取 dsf430-stack/myfirstproject 最新 main + PROJECT_STATUS.md 的 PERMANENT HANDOFF CHECKPOINT，直接從 NEXT 接手，不重做 DONE，不重試條件未變的已知失敗。`

### 2026-10-02 continuation — OpenSEO integration verification

- Latest main: `c60c85c3e9e8a102f215d28b5d38e5e4983df677`.
- PR #4 (OpenSEO market-data evidence layer) is merged at `3a2675094c1fb2c4205397893d3d39845d34df30`.
- OpenSEO remains `NOT_CONFIGURED`: `tools/seo-evidence/openseo/input.json` is an explicit placeholder; the repository records that no OpenSEO OAuth/API key is stored in GitHub. Do not infer or fabricate keyword volume, rankings, backlinks, SERP competitor metrics, or OpenSEO GSC metrics.
- Adapter tests are included in `tools/seo-evidence/tests/test_open_seo_evidence.py` and are run through the existing `unittest discover -s tools/seo-evidence/tests` workflow step. That step passed on the latest main run.
- PR merge Actions run `36807101502`: SUCCESS. Latest main SEO evidence run `36986849204`: SUCCESS, including OpenSEO normalization and joining its status into the existing Action Engine. Latest main Pages build `36986848204`: SUCCESS.
- No SEO/GEO workflow was rebuilt. Existing Crawl4AI, Yao GEO, Jev SEO, public-source evidence, and Action Engine continue to run without OpenSEO credentials. OpenSEO normalization accepts explicit states and supplied snapshots; it does not fetch live metrics itself.
- Minimal next step for live market data: authorize OpenSEO/provider access and supply a real source-backed snapshot to the existing adapter. For automated fetching, add the credential as a GitHub Actions secret and wire a fetch step; never commit credentials or fabricate missing values.
- No paid provider call or website content change was made in this continuation.


### 2026-10-02 daily optimization — metadata consistency

- GSC settled through 2026-09-29: 15+ 字 query = 0；10+ 字 query = 0。Page data remains homepage 28 impressions / 0 clicks / avg position 3.79; clinic 8 / 0 / 2.50; Kaohsiung commercial 7 / 0 / 2.43.
- Long-term-care URL Inspection remains NEUTRAL / `URL is unknown to Google`, last crawl null.
- Public SERP/competitor evidence continues to show commercial intent around 固定收送、大量清洗需求、床單／被套／毛巾與機構合作；official Tainan sources confirm the target market vocabulary includes 一般護理之家.
- Audited `longterm-care-laundry.html`: HTML title had already been upgraded to 護家／護理之家 intent, but Open Graph title/description and Schema `WebPage.name` still used older generic wording. Fixed only this metadata/schema consistency gap; no new page, no unverified service claim, no sitemap resubmission.
- Commit: `1e329af3fbca5c53c87067537c09bc1d36a0a5d5`.
- NEXT: verify Pages + SEO evidence for this commit, then continue monitoring first Google crawl/indexing before further on-page edits.

### 2026-10-02 continuation — GSC and competitor evidence refresh

- Latest main at review: `b2ca29b33293311c4756287602999f1973dff338`. Its SEO evidence run `36987461097` and Pages run `36987461003` both completed SUCCESS.
- Connected GSC property is readable and owner-authorized. Latest settled Search Console date remains `2026-09-29`; first incomplete date is `2026-09-30`.
- Query report returned 0 rows. In the settled 28-day window, homepage had 28 impressions / 0 clicks / avg position 3.79; clinic page 8 / 0 / 2.50; Kaohsiung commercial page 7 / 0 / 2.43. The long-term-care page had no impressions in its page report.
- Fresh URL Inspection for `longterm-care-laundry.html`: verdict `NEUTRAL`, coverage `URL is unknown to Google`, `lastCrawlTime=null`, no referring URLs returned by the inspection API. Sitemap remains pending with 0 warnings and 0 errors. Do not resubmit it or add repeated links/content while Google has not processed the deployed discovery/metadata updates.
- Fresh public SERP samples found a care-specific commercial laundry landing page at https://daweiwash.com/industries/elderly-care/ (claims about daily collection, tracking, and audit documentation belong to that competitor only); a Tainan-area commercial laundry at https://www.superclean352.com.tw/about-us.html; and a Kaohsiung commercial laundry describing hotel/restaurant textile service at https://acewash.com.tw/about/. These are market-language/competitor references only, not evidence that 意嘉行 offers the same services, certifications, processes, or guarantees.
- No new site content, service claim, sitemap submission, or paid API call was made in this check. Hold further on-page edits until first crawl/indexing or new settled GSC query evidence appears; then continue in the existing SEO/GEO Action Engine.


### 2026-10-03 continuation — resumed GSC verification

- Latest main at resume: `2d75a073aa498cd99810f5a8f908a75576911bbc`. SEO evidence run `36988066118` and Pages run `36988065245` both completed **SUCCESS**; the previously in-progress SEO evidence run `36986600224` is **SUCCESS**.
- Fresh GSC query/page reports are unchanged: settled through `2026-09-29`, first incomplete date `2026-09-30`; query dimension returned 0 rows. Homepage: 28 impressions / 0 clicks / avg position 3.79; clinic: 8 / 0 / 2.50; Kaohsiung commercial: 7 / 0 / 2.43.
- Long-term-care URL tracker already had a fresh check on 2026-10-03: `not_indexed`, coverage `URL is unknown to Google`, `lastCrawlTime=null`. No redundant URL inspection was requested in this resume.
- Sitemap remains pending with 0 warnings and 0 errors. No site content, title, internal links, sitemap submission, or paid API setting was changed. Keep waiting for first crawl/indexing or new settled GSC evidence before another on-page change.
- GA4 Wizard reports no connected Google Analytics scope/property for this connection. This does not establish whether an Analytics property exists elsewhere; LINE CTA event measurement remains unverified until the existing GA4 connection/measurement is available.
- NEXT: continue from the same wait condition; do not repeat the completed long-term-care page, sitemap, homepage-title, or zero-spend SEO Command Center work. Preserve zero-spend mode.

### 2026-10-04 continuation — conversion evidence audit

- Commercial target remains at least 1 valid customer inquiry by 2026-10-15. This audit found **no verifiable first-party evidence of a qualified inquiry** in the accessible GA4/GSC/Drive sources. This is an evidence gap, not proof that no inquiry arrived through the business LINE or phone channels.
- GSC is readable; current live report is settled through 2026-09-29 (first incomplete date 2026-09-30): site total 28 impressions / 0 clicks. The long-term-care page had 0 impressions in the 28-day report. The stored URL Inspection from 2026-10-03 remains URL is unknown to Google, with lastCrawlTime=null. Search visibility figures are not inquiry evidence.
- GA4 Wizard currently reports no Analytics scope/property for this connection (connected=false, no properties; key-event and event reports return notConfigured). This does not rule out a property configured under another Google identity. No GA4 CTA event or completed conversion can be verified here.
- Current index.html and longterm-care-laundry.html contain direct LINE CTAs to the business account. The long-term-care CTA tells institutions to send region, linen types, approximate quantity, and daily/weekly frequency. Source review of these two pages found no gtag, GTM, dataLayer, or form-submit measurement code. The CTA's presence does not prove it was clicked or that a qualified inquiry was received.
- Targeted accessible Drive searches did not surface a relevant inquiry/lead record; returned semantic matches were unrelated documents and the exact filename search for 詢價 returned no documents. This is not proof that no inquiry exists outside the searched records.
- NEXT: validate the commercial outcome against the business LINE/phone inbox using an anonymized record (date, organization type, region/service need, and whether follow-up confirmed a real prospect). For automated measurement, connect the existing GA4 property to the GSC Wizard account that has access, then add/verify one outbound LINE CTA event in the existing site. Do not count impressions, clicks, or CTA presence as valid inquiries; do not repeat already-successful SEO, Pages, sitemap, or long-term-care content work.

### 2026-10-04 — owner confirmation of inquiry status

- The owner confirmed: no qualifying long-term-care / nursing-home / commercial-laundry inquiry has been received as of 2026-10-04. The 2026-10-15 target is therefore **not yet met**, and remains in progress because the deadline has not passed.
- This direct confirmation supersedes the prior evidence-only uncertainty for current inquiry count. Continue to count a conversion only when an actual inbound LINE/phone inquiry is received and the relevant business need is confirmed; impressions, clicks, and CTA presence do not count.
- NEXT: on the first real inquiry, log an anonymized date, organization type, region, linen/service need, approximate quantity/frequency, and follow-up status. GA4 click measurement remains a separate instrumentation gap until the existing property is connected to an accessible Analytics scope; no new website edits are needed for the current CTA copy.

### 2026-10-04 continuation — short-term prospect research

- Because the owner confirmed zero qualifying inquiries so far and the 2026-10-15 target is near, researched a small, publicly listed nursing-home prospect set from current Kaohsiung and Tainan government directories. Candidate names and public switchboard numbers are provided in the conversation; directory presence/bed capacity is only a prioritization clue and does not establish outsourced-laundry demand.
- No institution was contacted and no service fit, purchasing need, or inquiry was assumed. The existing site and SEO/GEO pipeline were not changed.
- NEXT: use the shortlist to verify whether each facility outsources washable linens and whether its area/items/volume/frequency fit the confirmed pickup and delivery arrangements. Count only a real request for service or quotation as an inquiry; store only anonymized lead details in project records.


### 2026-10-06 continuation — prospect verification shortlist

- 初次恢復查核時 main 為 `d38143273a31b80633ed4f6874a04866aecfdc93`；研究期間 main 新增 `2a44e7152424ddb4e1de38cfd94c9da621388f37`（同步首頁 Open Graph／WebPage schema 標題），之後本 shortlist 提交為 `160cc8071c2aedff9efcbc8b5b7ff4b862955e28`。 Two targeted Google Drive searches for inquiry/prospect records modified after 2026-10-04 returned no matching files; this does not rule out unrecorded LINE/phone inquiries.
- Workflow verification on 2026-10-06: target SEO evidence run `36986600224` completed **SUCCESS** (it was still in progress at the 2026-10-02 handoff); the newer `2a44e71` Pages run `37451671544` and SEO evidence run `37451672086` both completed **SUCCESS**. For this shortlist commit, Pages run `37451838662` is **SUCCESS** and SEO evidence job `crawl-audit-decide` in run `37451839221` completed **SUCCESS** (run summary endpoint had not yet refreshed when checked).
- Recovered the previously researched public shortlist and rechecked institution names and public phone contacts against the current official city lists: Tainan Health Bureau list updated 2026-08-18; Kaohsiung Health Bureau list updated 2026-09-16 (page updated 2026-09-23).
- Candidate list below is for asking whether external laundry is used. **No candidate has been contacted; outsourced-laundry demand, items, volumes, frequency, purchasing timing, and service fit are all UNCONFIRMED.** Directory listing, bed capacity, or public contact details do not imply laundry demand or an inquiry.

| Region | Facility | Type | Public contact | Evidence / status |
|---|---|---|---|---|
| Tainan, Guanmiao | 吉安醫療社團法人附設護理之家 | Residential nursing home | 06-602-5556; no facility email confirmed | Tainan official list; need/volume/frequency unconfirmed; not contacted |
| Tainan, Guanmiao | 一粒麥子基金會附設臺南市私立關廟社區長照機構 | Community day-care / long-term-care facility; not a residential nursing home | 06-595-5633; vip@wheat.org.tw (foundation shared inbox) | Foundation official page; need unconfirmed; not contacted |
| Tainan, Guiren | 均安護理之家 | Residential nursing home | 06-239-2669; smallnew83@yahoo.com.tw (third-party directory; verify by phone) | Tainan official list for facility/phone; email is from 中華黃頁; need unconfirmed; not contacted |
| Tainan, Rende | 臺南市私立聖祐護理之家 | Residential nursing home | 06-266-8705; tugu0606@gmail.com (third-party business listing; verify by phone) | Tainan official list for facility/phone; email is from 1111; need unconfirmed; not contacted |
| Tainan, North District | 聖公護理之家 | Residential nursing home | 06-259-1081 | Tainan official list; need unconfirmed; not contacted |
| Tainan, South District | 天慈護理之家 | Residential nursing home | 06-292-1088 | Tainan official list; need unconfirmed; not contacted |
| Tainan, East District | 美佑護理之家 | Residential nursing home | 06-260-3355 | Tainan official list; need unconfirmed; not contacted |
| Kaohsiung, Sanmin | 護祐護理之家 | Residential nursing home | 07-381-2808; no facility-specific email confirmed | Kaohsiung official list; a group-level contact is not treated as this facility's verified email; need unconfirmed; not contacted |
| Kaohsiung, Sanmin | 永健護理之家 | Residential nursing home | 07-396-2958; lnh3962958@yahoo.com.tw (facility website) | Kaohsiung official list and facility contact page; need unconfirmed; not contacted |
| Kaohsiung, Sanmin | 文雄醫院附設護理之家 | Hospital-attached residential nursing home | 07-316-5978 ext. 720; no facility-specific email confirmed | Kaohsiung official list; do not substitute a hospital management email; need unconfirmed; not contacted |

- Primary directories: [Tainan City Health Bureau — nursing-home register, updated 2026-08-18](https://health.tainan.gov.tw/download.asp?orcaid=C4C869F8-920A-4626-B8BC-029A2233CEEC); [Kaohsiung City Health Bureau — nursing-home register, updated 2026-09-16](https://health.kcg.gov.tw/News_Content.aspx?n=40BF8A0AB5BCED61&s=68DC12BFB96CC231&sms=5AA08E21D3DF62E7). Specific email sources: [Wheat Foundation official page](https://www.wheat.org.tw/OnePage.aspx?id=165&tid=161), [Yongjian official contact page](https://www.lnhcare.com/%E8%81%AF%E7%B5%A1%E6%88%91%E5%80%91), [Chunghwa Yellow Pages listing for 均安](https://www.iyp.com.tw/ltc/A31400092), and [1111 listing for 聖祐](https://trade.1111.com.tw/web/company/zang-iou/).
- Minimum verification questions, to be asked only after reaching the organization's appropriate administrative/purchasing contact: (1) Are linens/towels currently self-washed or outsourced? (2) If outsourced, which items and approximate amount per week? (3) Pickup/delivery frequency and service address? (4) Is the organization reviewing vendors or requesting a quotation now? Record only the date, organization type/region, requested items and rough volume/frequency, and follow-up status; count a conversion only for an actual request for service/quotation.
- Next: use the Guanmiao/Guiren/Rende cluster first because it matches the previously requested locality; then the existing Tainan city and Kaohsiung Sanmin candidates. No outreach has been sent or made from this checkpoint. Keep existing site/SEO/GEO, Pages, sitemap, and CTA unchanged.


### 2026-10-06 continuation — metadata and discovery follow-up

- Current main at resume: `160cc8071c2aedff9efcbc8b5b7ff4b862955e28`; latest current-head Pages run `37451838662` and SEO evidence run `37451839221` both completed SUCCESS. The current-head status commit is documentation-only.
- Website change commit: `2a44e7152424ddb4e1de38cfd94c9da621388f37`, limited to aligning the homepage `og:title` and JSON-LD `WebPage.name` with the already-live `<title>`: `高雄台南洗衣到府收送｜毛巾、衣物、床單床巾｜意嘉行`. No page title, body copy, service facts, URLs, or pricing changed. The change is present in the parent of current main and Pages run `37451671544` is SUCCESS.
- The connected GSC Wizard tools returned `payment_required` on 2026-10-06 because the trial ended/no active subscription. No subscription was purchased and no further GSC URL inspection, search analytics, or sitemap read could be performed. Preserve the last verified values as historical only: inspection on 2026-10-03 showed `URL is unknown to Google`, last crawl null; GSC settled through 2026-09-29; sitemap pending with 0 warnings/errors.
- Public search samples on 2026-10-06 did not surface the site pages for the exact site/domain queries tested; this is a limited public-query observation, not a substitute for current GSC indexing evidence. Competitor pages rank for similar local commercial-laundry terms, but their prices, processes, certifications, and service claims must not be attributed to 意嘉行.
- A public third-party directory record presents different business location/contact details from the owner-confirmed website address. Treat it as a citation-consistency lead, not a verified correction: do not edit third-party listings or add a public phone to site/schema without owner confirmation.
- No qualifying inquiry has been verified as of the owner's 2026-10-04 confirmation; the 2026-10-15 goal remains in progress. No prospect was contacted; no outward message or paid API action was made.
- NEXT: preserve the corrected metadata; get fresh GSC evidence only after GSC access is restored (do not pay/subscribe without explicit instruction). In the meantime, continue free public discovery checks and existing evidence pipeline. For local SEO, first confirm which public phone/location should be canonical, then correct inconsistent directory citations with owner access; do not infer outreach authorization from the website-growth request.


### 2026-10-06 continuation — scheduled SEO follow-up resumed

- User requested continued follow-up. Resumed the existing 6-hour automation `意嘉行 SEO 持續執行` (ID `6abb3ed149148191884f4bbc59068064`); cadence unchanged, no duplicate schedule created.
- Updated the existing prompt to preserve current source-of-truth and no-repeat rules, treat GSC `payment_required` as a blocker without paying/retrying, continue with free public and GitHub evidence, avoid unconfirmed business claims, and prohibit contacting prospects without explicit authorization.
- Verified via private automation lookup: `is_enabled=true`; last recorded run remains `2026-09-30T04:14:05Z`. The automation service returned `next_run_time=null`, so do not claim a specific next execution time; verify future run activity on the next handoff.


### 2026-10-06 missed report and schedule recovery

- User reported no SEO follow-up report was received today. Private automation lookup found the existing task `意嘉行 SEO 持續執行` (ID `6abb3ed149148191884f4bbc59068064`) enabled, but its recorded last run was still `2026-09-30T04:14:05Z` and `next_run_time=null`. This establishes a reporting gap; it does not establish why the scheduler failed to invoke it.
- Today's project check: latest main `e20233b207f1c80e02eae50f495586b78f27c884`; Pages run `37452897820` **SUCCESS**; SEO evidence run `37452898305` **SUCCESS**. The target run `36986600224` and subsequent relevant runs are verified successful in earlier entries.
- Current SEO/GEO checkpoint: no new qualifying inquiry is verified after the owner's 2026-10-04 confirmation; no prospect contact is authorized or made. Public query samples on 2026-10-06 did not surface tested site pages, which is a limited observation, not GSC indexing evidence. GSC is **BLOCKED** by `payment_required` after trial expiry; do not purchase or retry until access conditions change.
- Existing 6-hour automation schedule was reset (without creating a duplicate) to DTSTART 2026-10-07 00:00 Asia/Taipei, every 6 hours. The automation update was accepted and remains enabled. The service still returns `next_run_time=null` and the stale last-run timestamp, so the next execution is **UNCERTAIN** until a new run is observed.
- Schedule update error/fix: initial update attempts were rejected because the VEVENT header was malformed (missing the colon after `BEGIN`); corrected to a valid `BEGIN:VEVENT ... END:VEVENT` payload, which the service accepted. Do not repeat the malformed form.
- Today's user-provided SEO/SEM strategy is advisory context only. No Google Ads campaign, spend, keyword bids, or ad results were accessed or changed.
- NEXT: verify actual automation execution after 2026-10-07 00:00 Asia/Taipei. If it still has no new last-run record, use an available supported recovery path or report the scheduler as BLOCKED; do not represent an accepted schedule update as proof of delivery. Continue free evidence checks and existing pipeline without repeating successful website/SEO/GEO work.


### 2026-10-07 00:00 scheduled continuation — evidence-only hold

- Resume source: latest `main` commit `2bdccbd2e454484bfcd6cf66efb4f11b9f6568e4` and this file. No `AGENTS.md` exists at repository root; `README.md` and the latest checkpoint were read before action.
- Current-head verification: Pages run `37486061279` **SUCCESS**; SEO evidence integration run `37486064456` **SUCCESS**. No failed current-head workflow requires repair or retry.
- GSC availability remains **BLOCKED** by the previously recorded `payment_required` condition. The condition has not changed, so GSC was not retried and no subscription/payment action was taken. Preserve the latest verified values strictly as historical: settled through 2026-09-29; homepage 28 impressions / 0 clicks; clinic 8 / 0; Kaohsiung commercial 7 / 0; query rows 0; long-term-care inspection on 2026-10-03 was `URL is unknown to Google` with no last crawl; sitemap was pending with 0 warnings / 0 errors.
- Free public search samples on 2026-10-07 for exact `site:dsf430-stack.github.io/myfirstproject` brand and long-term-care queries returned no project page. Similar public results continue to show that nursing homes and competing commercial laundries discuss recurring clothes, towels, sheets/duvets and pickup/delivery. This supports the existing market vocabulary only; it is not current GSC index evidence, search-volume evidence, ranking evidence, or proof of an inquiry.
- Repository source verification: homepage and long-term-care canonical URLs, robots directives, JSON-LD, and sitemap entries remain present. The sitemap still contains exactly the 10 intended indexable URLs. No new source defect or freshness mismatch was found.
- **NO SITE MODIFICATION** this round. Reason: the latest Pages/evidence workflows are healthy, the discovery/CRO/title changes are already deployed, public search supplied no new actionable page-level evidence, and GSC access/index state has not changed. Re-editing titles, adding more internal links, resubmitting the sitemap, or expanding keyword text would repeat completed work and risk unsupported optimization.
- Conversion status: no new verified service or quotation request was available. The 2026-10-15 target remains **IN PROGRESS**; impressions/clicks/directory listings are not counted as inquiries. No prospect was contacted and no external message was sent.
- NEXT: at the next continuation, first check for a newer main commit and current-head Actions. Recheck GSC only if access conditions have actually changed. Otherwise continue free public discovery and technical evidence checks; modify the site only when a concrete new defect or source-backed opportunity is found. Before any local-citation correction, obtain owner confirmation of the canonical public phone/location and required account access.


## 2026-10-07 continuation — entity/index evidence hold

- Resumed from latest main commit `4279906102200ab0c76f49c5f4c1b634b5af8660`; no successful SEO/GEO work was rebuilt.
- Public Google-visible search check: third-party business-directory evidence can surface 意嘉行 and the registered 三民區鼎金後路13號 address, while targeted `site:dsf430-stack.github.io/myfirstproject` / brand-service searches did not return the first-party site in this check. Treat this only as public SERP evidence, not GSC index coverage or ranking measurement.
- Homepage technical/entity audit: canonical points to the GitHub Pages project URL; robots meta is index/follow; existing LocalBusiness JSON-LD already contains name 意嘉行, first-party URL, confirmed 三民區鼎金後路13號 address, Kaohsiung/Tainan areaServed, and LINE contactPoint. Therefore no duplicate schema/entity block was added.
- Third-party directory currently exposes potentially inconsistent business/contact presentation (including a separate 仁武 contact address / phone context). Per owner rule, do NOT copy those third-party contact details into first-party schema or edit external profiles until owner-confirmed phone/address evidence is available.
- GSC Wizard remains BLOCKED by the previously recorded `payment_required` condition; no paid retry was made. Preserve the last verified GSC values/date as historical evidence only.
- CHANGE DECISION: no website content/schema change this round. Reason: the safe entity fields already exist; adding duplicate keywords/schema or unverified third-party contact data would not be evidence-backed and could create NAP inconsistency.
- NEXT: keep first-party indexing/entity discovery as the priority. On the next changed signal, verify Pages/SEO Actions and public SERP again; only add `sameAs`/telephone or reconcile NAP after the exact owner-confirmed public business profile/phone is verified. Do not create doorway pages or resubmit sitemap without changed evidence.


## 2026-10-07 06:00 continuation — verified entity identifier added

- Resume source: latest main `24de05674038261f61a63eb0e550e3d2e2424782`; its Pages run `37532825986` and SEO evidence run `37532826810` were both **SUCCESS**. No successful site work was rebuilt.
- Fresh public search on 2026-10-07 still did not surface the first-party GitHub Pages site for exact domain/brand samples. It did surface independent registry-derived records that consistently associate `意嘉行`, `高雄市三民區鼎金後路13號`, the laundry category, and business/tax identifier `36916858`. The separate directory presentation of a 仁武 address and phone remains unconfirmed and was not copied.
- Schema.org currently defines `taxID` as an Organization identifier and `legalName` as the official organization name; `LocalBusiness` inherits these Organization properties. This provides a standards-based way to connect the first-party entity to the consistent public registration identifier without inventing services or contact details.
- Website change commit: `99ae163e000482ef8efba6bd053ddf62f66d8aa0`. Added visible footer text `統一編號 36916858` and added `legalName: 意嘉行` plus `taxID: 36916858` to the existing homepage `LocalBusiness` JSON-LD. No title, description, keyword body copy, service scope, telephone, price, certification, process, address, or URL changed.
- Verification: Pages run `37537399363` **SUCCESS**; SEO evidence integration run `37537400154` **SUCCESS**. The full existing Crawl4AI → Yao GEO → Jev SEO → Action Engine pipeline passed after the change.
- GSC remains **BLOCKED** by the previously recorded `payment_required` condition; it was not retried and no paid action was taken. Preserve the last verified GSC metrics and dates as historical only.
- Conversion status: no new verified service/quotation request was available; the 2026-10-15 inquiry target remains **IN PROGRESS**. No prospect was contacted and no external message was sent.
- NEXT: allow the identifier change to be crawled; do not add duplicate entity schema or repeatedly edit metadata. Continue current-head Actions and free public discovery checks. Add telephone, `sameAs`, or reconcile the conflicting directory contact/location only after the owner confirms the canonical public phone/profile and access required to edit it.


### 2026-10-07 — first-party search remains absent

- Public web search for the site/domain and brand surfaced third-party directory/company records; no first-party GitHub Pages result was returned in this check. This is a search-result observation only, not a current GSC coverage verdict.
- Source audit: homepage remains `index,follow`, canonical points to the project URL, `robots.txt` allows all crawlers and references the project sitemap, and sitemap lists 10 intended URLs. No robots/canonical exclusion was found.
- The latest homepage content change (commit `99ae163e000482ef8efba6bd053ddf62f66d8aa0`) added verified business identifier `36916858`; sitemap homepage `lastmod` had remained `2026-10-02`. Corrected it to `2026-10-07` in commit `eaeed6b5bacedd41e263b0da624d27328b35ef46`. This metadata correction does not prove Google has crawled or indexed the page.
- GSC Wizard remains blocked by the recorded `payment_required` condition. No paid retry was made. Last verified GSC coverage remains historical only; current first-party index state and exclusion reason are **UNCONFIRMED**.
- NEXT: obtain a fresh URL Inspection and sitemap status from Search Console when the existing free property access is available. Until then, do not present third-party listings, public query samples, or the `lastmod` correction as first-party index progress; avoid further metadata edits without new evidence.


### 2026-10-07 12:00 continuation — crawl observation window

- Resume source: latest main `cbde916ab2150f8ce7cdf4b6ff1d5bd6e0b51532`. Current-head Pages run `37553653848` and SEO evidence run `37553653696` both completed **SUCCESS**. The cancelled Pages run `37553555004` was superseded by the later successful head run and is not treated as a site failure.
- Fresh public search samples on 2026-10-07 for the exact project domain, brand, and the new homepage title still returned third-party company records and competitors, not the first-party GitHub Pages site. This remains a limited public-result observation, not GSC coverage evidence.
- No new technical exclusion was found after the verified entity-identifier change and sitemap lastmod correction. The latest evidence pipeline is healthy. Because those changes were deployed only hours ago, another title/schema/content/internal-link change now would prevent a clean crawl/index observation and would repeat completed work.
- **NO SITE MODIFICATION** this round. Do not create an extra doorway/about page solely to force indexation, add unconfirmed phone/address, use competitor prices or claims, resubmit the unchanged sitemap, or add duplicate schema.
- GSC remains **BLOCKED** by the previously recorded `payment_required` condition; no retry or paid action was made. Preserve historical GSC values only. The current Google exclusion/index reason remains **UNCONFIRMED** until free property access is restored.
- Conversion status is unchanged: no verified request for service or quotation with institution, region, items, and basic demand was available. No prospect was contacted and no external message was sent.
- NEXT trigger: a new first-party public result, restored free GSC URL Inspection/sitemap access, an Action failure, or an owner-confirmed canonical phone/business profile. Until one occurs, keep the deployed entity and sitemap signals stable and continue observation rather than generating more unmeasured changes.


### 2026-10-07 18:00 continuation — no changed trigger

- Resume source: latest main `211ac5614f85e978e893624726a07b30019b0abb`. Current-head Pages run `37569489409` and SEO evidence integration run `37569490007` both completed **SUCCESS**; no failure or regression requires repair.
- Fresh public searches on 2026-10-07 for the exact project domain, brand, and homepage title returned competing laundry sites rather than the first-party GitHub Pages site. No new first-party visibility signal is available. This observation does not replace Search Console URL Inspection.
- **NO SITE MODIFICATION**: the verified entity identifier and sitemap freshness changes remain newly deployed, canonical/robots/sitemap/evidence remain healthy, and no new defect or source-backed opportunity appeared. Further title, schema, internal-link, content, or sitemap changes would repeat completed work and contaminate the current crawl/index observation window.
- GSC access remains **BLOCKED** by the unchanged recorded `payment_required` condition. No retry, purchase, or subscription action was performed; last verified GSC values remain historical only.
- Conversion status remains unchanged: no verifiable service/quotation request identifying institution, region, items, and basic demand was available. No prospect was contacted and no external message was sent.
- NEXT trigger remains one of: first-party public result appears; free GSC access returns; a current-head Action fails; or the owner confirms the canonical phone/business profile. Until then, preserve the deployed signals and do not generate unmeasured site changes.


### 2026-10-08 00:00 continuation — first-party visibility still absent

- Resume source: latest main `92a1ee758ef5beaed9c6d0282265a5e71bbb489f`. Current-head Pages run `37604396617` and SEO evidence integration run `37604397281` both completed **SUCCESS**; no current workflow failure requires intervention.
- Fresh public search samples on 2026-10-08 for the exact project domain, brand plus tax identifier, and homepage title still returned the third-party business directory and competing laundry sites, not the first-party GitHub Pages site. This is a limited public-result observation only and does not establish the Google coverage reason.
- **NO SITE MODIFICATION**: canonical, robots, sitemap, entity identifier, homepage lastmod, and the full evidence pipeline remain healthy. No new defect or trustworthy keyword/conversion evidence appeared. Re-editing metadata, adding duplicate schema, copying competitor service claims/prices, or creating extra landing pages would be unsupported and would reset the observation window.
- GSC remains **BLOCKED** by the unchanged `payment_required` condition. No paid retry was made; the most recent verified GSC figures remain historical only.
- Conversion status remains **NOT VERIFIED**: no actual request for service/quotation identifying institution, region, items, and basic demand was available. No prospect was contacted and no external message was sent.
- NEXT: keep the deployed first-party entity/sitemap signals stable. Act only when a first-party result appears, free GSC URL Inspection/sitemap access returns, a current-head Action fails, or the owner confirms the canonical public telephone/business profile needed for citation reconciliation.


### 2026-10-08 06:00 continuation — observation unchanged

- Resume source: latest main `710134369f04a140d522b1574335e2ed060feabf`. Current-head Pages run `37649256752` and SEO evidence integration run `37649257776` both completed **SUCCESS**; no current workflow failure requires intervention.
- Fresh public search samples on 2026-10-08 for the exact project URL, site-restricted brand query, and brand + tax identifier + homepage title still returned the third-party [中華黃頁 record](https://www.iyp.com.tw/073749112) and competing laundry sites, not the first-party GitHub Pages site. This remains a limited public-result observation and does not identify the Google coverage reason.
- **NO SITE MODIFICATION**: no new source defect, Action regression, first-party visibility signal, or verified search/conversion evidence appeared. Canonical, robots, sitemap, entity identifier, homepage freshness, and the existing Crawl4AI → Yao GEO → Jev SEO → Action Engine evidence path remain at the last verified healthy state. Rewriting titles/body copy, duplicating schema, creating doorway pages, or copying competitor claims would be unsupported and would disturb the current crawl/index observation window.
- GSC remains **BLOCKED** by the unchanged recorded `payment_required` condition. It was not retried and no payment/subscription action was taken. Preserve the most recent verified GSC figures and dates as historical only; current Google index/coverage status remains unconfirmed.
- Conversion status remains **NOT VERIFIED**: no actual service/quotation request identifying institution, region, items, and basic demand was available. No prospect was contacted, no external message was sent, and third-party business data was not edited.
- NEXT trigger remains: a first-party public result appears; free GSC URL Inspection/sitemap access returns; a current-head Action fails; or the owner confirms the canonical public telephone/business profile needed for citation reconciliation. Until then, keep the deployed signals stable and avoid unmeasured changes.


### 2026-10-08 12:00 continuation — no changed trigger

- Resume source: latest main `ff0306bce9e325d9a699cf5aa21386f373d3e735`. Current-head Pages run `37693499476` and SEO evidence integration run `37693500337` both completed **SUCCESS**; the full existing evidence job had no failed step.
- Fresh public search samples on 2026-10-08 for the site-restricted brand query, exact project URL + homepage title, and brand + tax identifier + commercial-laundry term still returned competing laundry pages rather than the first-party GitHub Pages site. No new first-party visibility signal was found. This public sample is not Search Console coverage or ranking evidence.
- **NO SITE MODIFICATION**: no Action regression, crawl/extraction failure, technical exclusion, verified query demand, or conversion evidence appeared. The verified entity identifier, canonical, robots, sitemap and homepage freshness signals remain newly deployed and healthy. Editing titles, body copy, schema, internal links, or sitemap again would repeat completed work and reset the observation window without evidence of benefit.
- GSC remains **BLOCKED** by the unchanged recorded `payment_required` condition. No retry, purchase, or subscription action was performed. Keep the last verified GSC values/dates as historical only; the current Google coverage reason remains unconfirmed.
- Conversion status remains **NOT VERIFIED**: no actual request for service or quotation identifying institution, region, items, and basic demand was available. No institution was contacted, no external message was sent, and no third-party business record was edited.
- NEXT: act only on a changed trigger: first-party result appears; free GSC URL Inspection/sitemap access returns; a current-head Action fails; or the owner confirms the canonical public telephone/business profile needed for citation reconciliation. Otherwise preserve the deployed signals and continue measured observation.


### 2026-10-08 18:00 continuation — stable hold, first-party result still absent

- Resume source: latest main `baa7fc1988f08fd570a70082e72fc716a96be432`. Current-head Pages run `37725839285` and SEO evidence integration run `37725839863` both completed **SUCCESS**; no failed workflow or evidence step requires repair.
- Fresh public search samples on 2026-10-08 for the site-restricted brand query, exact project URL, and brand + tax identifier + high-intent commercial-laundry term still returned third-party company records and competing laundry sites, not the first-party GitHub Pages site. The third-party records continue to corroborate the already-used name, registered address, laundry category and tax identifier; they provide no new safe field to add. This is not Search Console coverage or ranking evidence.
- **NO SITE MODIFICATION**: no technical regression, crawl/extraction failure, new first-party visibility signal, trustworthy query-demand evidence, or conversion evidence appeared. Canonical, robots, sitemap, verified entity identifier and homepage freshness remain at the last verified healthy state. Another metadata, schema, copy, internal-link or sitemap edit would repeat completed work and interrupt the observation window.
- GSC remains **BLOCKED** by the unchanged recorded `payment_required` condition. No retry, purchase or subscription action was performed. Preserve the last verified GSC values/dates strictly as historical; current Google coverage reason remains unconfirmed.
- Conversion status remains **NOT VERIFIED**: no actual request for service/quotation identifying institution, region, items and basic demand was available. No prospect was contacted, no external message was sent, and no third-party business record was edited.
- NEXT trigger is unchanged: a first-party public result appears; free GSC URL Inspection/sitemap access returns; a current-head Action fails; or the owner confirms the canonical public telephone/business profile needed for citation reconciliation. Until then preserve the deployed signals and avoid unsupported changes.


### 2026-10-09 00:00 continuation — four-trigger check unchanged

- Resume source: latest main `3db4ba2fa6e06f8deecac98efe8c221f22c07733`. Current-head Pages run `37760628821` and SEO evidence integration run `37760629487` both completed **SUCCESS**; no current-head Action failure exists.
- Trigger 1 — first-party result: fresh public searches on 2026-10-08/09 for the site-restricted brand, exact project URL + brand, and brand + high-intent commercial-laundry term still returned third-party company records and competitors, not the first-party GitHub Pages site. **UNCHANGED**. This is a public search sample, not GSC coverage evidence.
- Trigger 2 — free GSC access: the last recorded connector condition remains `payment_required`; no evidence of restored free URL Inspection/sitemap access was present. Per checkpoint rule, GSC was not retried and no payment/subscription action was taken. **BLOCKED / UNCHANGED**. Preserve the last verified figures and dates as historical only.
- Trigger 3 — current-head Action failure: neither Pages nor SEO evidence failed. **UNCHANGED / HEALTHY**.
- Trigger 4 — owner-confirmed public telephone/business profile: no new owner-confirmed phone or editable canonical business-profile evidence was added to main or PROJECT_STATUS.md. The third-party 仁武 phone/address presentation remains unconfirmed and was not copied or edited. **UNCHANGED**.
- **NO SITE MODIFICATION**: none of the four authorized triggers changed. Repeating metadata, schema, sitemap, content or internal-link edits would be unsupported and would disturb the ongoing index observation window.
- Conversion status remains **NOT VERIFIED**: no actual request for service/quotation identifying institution, region, items and basic demand was available. No prospect was contacted and no external message was sent.
- NEXT: continue checking only these four triggers. Apply the smallest safe fix only when one changes; otherwise preserve the deployed site and evidence pipeline.


### 2026-10-09 06:00 continuation — four triggers remain unchanged

- Resume source: latest main `60fcd6f3e0f154c779fd81f286f9f888509db8b8`. Current-head Pages run `37805290796` and SEO evidence integration run `37805291466` both completed **SUCCESS**; no current-head Action failure exists.
- Trigger 1 — first-party result: fresh public searches on 2026-10-09 for the site-restricted brand, exact project URL + brand, and brand + high-intent commercial-laundry term still returned third-party business records and competitors, not the first-party GitHub Pages site. **UNCHANGED**. This public sample does not prove the current Google coverage reason.
- Trigger 2 — free GSC access: the recorded connector state remains `payment_required`; no new evidence shows restored free URL Inspection/sitemap access. It was not retried and no payment/subscription action was taken. **BLOCKED / UNCHANGED**. Historical GSC figures remain historical only.
- Trigger 3 — current-head Action failure: Pages and the full Crawl4AI → Yao GEO → Jev SEO → Action Engine workflow both passed. **UNCHANGED / HEALTHY**.
- Trigger 4 — owner-confirmed public telephone/business profile: no new owner-confirmed phone or editable canonical profile evidence appears in main or PROJECT_STATUS.md. The third-party 仁武 phone/address remains unconfirmed and was not copied or edited. **UNCHANGED**.
- **NO SITE MODIFICATION**: none of the four authorized triggers changed. Repeating metadata, schema, content, internal-link or sitemap edits would be unsupported and would disturb the index observation window.
- Conversion remains **NOT VERIFIED**: no actual service/quotation request identifying institution, region, items and basic demand was available. No prospect was contacted and no external message was sent.
- NEXT: continue checking only the four triggers; apply the smallest safe fix when one changes, otherwise preserve the deployed site and evidence pipeline.


### 2026-10-09 12:00 continuation — triggers unchanged; brand SERP watch item

- Resume source: latest main `89807e08d1cdfe7c29b782b154377e8b77b3ce85`. Current-head Pages run `37850201775` and SEO evidence integration run `37850202752` both completed **SUCCESS**; no current-head Action failure exists.
- Trigger 1 — first-party result: fresh public searches on 2026-10-09 still did not return the first-party GitHub Pages site for the site-restricted brand, exact project URL + brand, or brand + commercial-laundry sample. **UNCHANGED**.
- New brand-SERP watch item: the public search sample surfaced an official National Fire Agency incident page naming “意嘉行洗衣店” and a 仁武區倉庫 fire, with the snippet stating the fire was extinguished and no injuries occurred. The page could not be opened during this run because the public fetch timed out, so its event/publication date and whether it refers to the same registered business remain **UNCONFIRMED**. Do not add, rebut, suppress, or republish this incident on the site without verified identity/date and owner direction. It does not establish a service defect, current operating status, inquiry, or NAP correction.
- Trigger 2 — free GSC access: recorded state remains `payment_required`; no evidence of restored free URL Inspection/sitemap access. No retry or paid action was made. **BLOCKED / UNCHANGED**.
- Trigger 3 — current-head Actions: both required workflows passed. **HEALTHY / UNCHANGED**.
- Trigger 4 — owner-confirmed telephone/business profile: no new owner-confirmed phone or canonical editable profile evidence appears in main or PROJECT_STATUS.md. Third-party 仁武 contact data remains unconfirmed and was not copied or edited. **UNCHANGED**.
- **NO SITE MODIFICATION**: none of the four authorized triggers changed, and the newly surfaced incident snippet is insufficient evidence for a factual or reputation-content change. Repeating SEO, schema, sitemap, internal-link or copy edits remains unsupported.
- Conversion remains **NOT VERIFIED**: no actual service/quotation request with institution, region, items and basic demand was available. No prospect was contacted and no external message was sent.
- NEXT: keep the four-trigger watch. Separately recheck the official incident page only through free public access to confirm event date/entity match; treat it as a SERP reputation observation, not a reason to alter business facts.


### 2026-10-09 18:00 continuation — root-cause diagnosis and sitemap discovery repair

- Resume source: latest pre-change main `16f3c60755c801d847df9b0035432bb68c613585`. Its Pages run `37881581395` and SEO evidence run `37881581752` both completed **SUCCESS**. Artifact `11594307261` is preserved.
- The repeated “Actions success but no first-party search result” is now separated into two different layers. Crawl4AI proved 11 live URLs were fetchable with 0 errors; homepage returned HTTP 200, an indexable title/canonical/H1, 24 internal links and 5,342 extracted Markdown characters. This proves technical fetchability, not Google indexing, rankings, clicks or inquiries.
- The same successful run's Jev log contained the previously overlooked line: `robots.txt missing; sitemap URLs 0`. Jev correctly looked for the standard host-root file at `https://dsf430-stack.github.io/robots.txt`. The repository file is deployed at `/myfirstproject/robots.txt`; a project-path robots file is directly retrievable but is not the host-root robots location used to govern the `dsf430-stack.github.io` origin. Therefore its `Sitemap:` line must not be treated as a reliable standard sitemap-discovery signal. The earlier checkpoint description that dismissed this entirely as a Jev path “misreport” is corrected here.
- This is a **discovery weakness, not a robots block**: absence of a host-root robots file does not disallow crawling, and the homepage plus internal links remain crawlable. The exact current Google indexing decision still cannot be proven without Search Console URL Inspection. Google documents that meeting the minimum requirements and submitting a sitemap do not guarantee indexing, and that `site:` results are not exhaustive.
- Root robots cannot be repaired from this project repository because it controls only the `/myfirstproject/` project path, not the shared `dsf430-stack.github.io` origin root. The smallest safe repair inside the authorized repository was applied: homepage now has a standard crawlable link to `sitemap.xml` (commit `3915e89111837f77a8ca025b009e9d23db20ee55`). Homepage sitemap `lastmod` was aligned to 2026-10-09 (commit `667faf14512b475c135c18d03f5ff6b5f03535d2`). No new landing page, keyword block, service claim, price, certification, process or third-party business-field change was added.
- Why the commercial target is still not successful: historical GSC through 2026-09-29 showed some Google visibility (homepage 28 impressions, clinic 8, Kaohsiung commercial 7) but 0 clicks; the long-term-care URL was unknown to Google with no crawl. With no organic clicks and no verified first-party conversion instrumentation, the repository cannot evidence a qualified inquiry. Workflow success was incorrectly being used as a proxy for search/business success; it is only a deployment and evidence-pipeline health signal.
- GSC remains **BLOCKED** by the recorded `payment_required` condition. It was not retried, and no subscription or paid call was made. Preserve the last verified values above as historical only. Current coverage/exclusion reasons remain unconfirmed until free URL Inspection access returns.
- Entity/citation consistency remains a separate **BLOCKED** factor: public third-party results expose 仁武 contact/location data while the site uses the verified registered 三民 address and LINE. No telephone, `sameAs`, or third-party edit was made because the canonical public phone/profile still lacks owner confirmation.
- Conversion status remains **NOT VERIFIED**: no actual service or quotation request identifying institution, region, items and basic demand was available. No prospect was contacted and no external message was sent.
- NEXT: verify Pages and SEO evidence for current head. Preserve this sitemap discovery change long enough to be crawled. When free GSC access is restored, inspect the homepage and long-term-care URL and record the precise status (discovered/crawled/indexed/canonical), rather than inferring it from Actions or public `site:` samples. If the owner later controls a `dsf430-stack.github.io` user-site repository, place the origin-level robots/sitemap declaration there; do not create or alter that separate property without explicit authority.

- Verification after the repair: Pages run `37967785380` completed **SUCCESS** and SEO evidence run `37967785435` completed **SUCCESS** for head `201377a5d0a72a632a085d0dc9510be2f1238193`. The sitemap link and freshness change are deployed without breaking the existing Crawl4AI → Yao GEO → Jev SEO → Action Engine path.


## 2026-11-25 continuation — GitHub handoff setup and SEO trigger review

- Resume source: latest GitHub `main`; the latest pre-continuation commit was `180526e1c5fe032538e46591141ed9082c08157b` (agent-rules documentation). The repository was re-read before changes: `README.md`, `AGENTS.md`, and this status file.
- Added the GitHub × GPT × Codex/Work handoff protocol to `AGENTS.md` (commit `83c3267789b3648abe87c292a3fd97b791127eb3`).
- Added a secret-safe `.gitignore` (commit `45beeeef72698b1f02c77a7fedbd2c6394193d5f`) and `.env.example` (commit `0ccc66701100683fdcce08cae9f3f1ddfe606cde`). This static GitHub Pages site currently has no required environment variables; no secret values were added.
- Rechecked the four authorized continuation triggers:
  1. **First-party public result — NOT OBSERVED:** current public search samples for the brand, exact project URL and commercial-laundry terms did not return the first-party GitHub Pages site. This is a limited search sample, not proof of Google's indexing reason.
  2. **Free GSC access — BLOCKED:** GSC Wizard `list_sites` returned `payment_required / subscription_required`; no further GSC reads, payment, or subscription action were attempted.
  3. **Current-head Actions failure — NOT ESTABLISHED:** the last recorded site verification remains Pages run `37967785380` and SEO evidence run `37967785435`, both SUCCESS for site commit `201377a5d0a72a632a085d0dc9510be2f1238193`. No newer site-code commit or current-head failure evidence was found in this review. Do not represent the old run as a new 2026-11-25 test.
  4. **Owner-confirmed canonical phone/business profile — NOT PROVIDED:** no phone or editable canonical business profile was newly confirmed. Do not copy the unconfirmed third-party 仁武 phone/address into site/schema.
- Re-read current GitHub `index.html`, `sitemap.xml`, and `robots.txt`. The homepage canonical/title and existing sitemap discovery link remain in source; sitemap still lists the same 10 intended pages and the homepage lastmod remains 2026-10-09. No site content, SEO metadata, schema, URL, sitemap, or robots change was made.
- Public web fetch of the GitHub Pages URL and its sitemap was unavailable in this review environment; therefore live rendering/HTTP status was **NOT VERIFIED** in this session. The GitHub source files were readable. Do not confuse source readability with live deployment verification.
- **Decision: HOLD SITE CODE.** None of the four authorized triggers changed. Do not repeat SEO/GEO/page/sitemap edits or create new doorway pages. No external customer was contacted and no inquiry/conversion is claimed.
- **NEXT:** continue only when a trigger changes: first-party result appears; GSC access is restored; a current-head Actions failure is evidenced; or the owner confirms the canonical public phone/business profile. At that point inspect the exact evidence and make the smallest supported correction. For business growth work that does not depend on site-code changes, maintain the separate weekly Kaohsiung/Tainan long-term-care market lead watch; do not send outreach without authorization.


## 2026-11-25 continuation — Long-term-care prospect research

- Re-read current GitHub `main` `README.md`, `AGENTS.md`, and `PROJECT_STATUS.md` before continuing.
- Added `business-development/2026-11-25-long-term-care-leads.md` with source-linked prospect candidates from the latest available official Kaohsiung and Tainan facility lists, plus announced future capacity projects.
- Current shortlist includes Kaohsiung facilities with published open-bed counts and public contact windows (including Liu Jiaxiu 187, Bozheng 154, St. Joseph 153, Chongyou 128) and Tainan facilities (Yifu 145, Shangri-La 127, Jingtai 85). These are prospecting candidates only; open-bed counts do not prove laundry outsourcing, current occupancy, actual wash volume, or purchase intent.
- Future opportunities recorded: Chianan Psychiatric Center Anding 200-bed project (target completion end of 2027), Sinying Hospital Liuying 100-bed project (reported 2027 opening), and Sambo Genki complex long-term-care project in Tainan South District (target 2028 opening). These are longer-term monitoring targets, not immediate leads.
- Official source evidence: Kaohsiung Health Bureau list updated 2026-11-05 with data through 2026-09-30; Tainan Health Bureau roster updated 2026-09-17; MOHW / Tainan City Government / news reports linked in the prospect file.
- No outreach, calls, emails, LINE messages, paid services, website code changes, or claims of conversion were made.
- **NEXT:** qualify the shortlist against actual collection routes and minimum viable wash volume; confirm whether each institution self-washes or outsources, then obtain authorization before any contact. Continue to keep GSC/indexing evidence blocked until a free/authorized GSC inspection path is available. No SEO/GEO rebuild or new doorway pages.
