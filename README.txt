ALPHAYANTRA - installable web app (PWA) - 26 Nov 2026 build (revamped viewer)

UPLOAD (replace) these into the same https folder as before, e.g. https://alphayantra.in/app/
  index.html         app shell - now iframes app.html?v=20261126d
  app.html           the NEW viewer (revamped UI), data as of 26 Nov 2026 baked in
  sw.js              service worker - cache ay-viewer-v131 (old cache is dropped automatically)
  manifest.json      name, icons, full-screen mode (background now #000000)
  trend-states.json  per-stock trend file for 26 Nov 2026 (S = daily, L = last completed week)
  sec-map.js         sector / industry map (Chembond = Chemicals / Chemicals, NSDL = Finance / Depository Services)
  saf-screens.js     unchanged copy
26 Nov (b): LONG TERM - the 30-week EMA exit is removed everywhere (stocks, funds, world, Global X, indices). A long uptrend
  now ends only on the SMA + relative-strength exit. Screeners (desktop, stocks) show an INDUSTRY column.
  IMPORTANT: export the daily pack with the NEW ALPHAYANTRA-Exporter.html from now on - a pack from the old exporter still
  carries the EMA exits and would bring them back.
26 Nov (c) - end of day build:
  LONG "since change" now runs to the latest price (was stuck at last week's close); LONG "In screener" for stocks = last 4 weeks.
  TrendMatrix: Industry column, one-line toolbar (U / D labels), retrigger diamonds, bar hover / tap shows trend start + retriggers
  with dates, prices and % change; export = the original 15-column .xlsx. Peers show U / D since. Icons for Pullback / Extended /
  Bearish engulfing. Landscape: bigger fixed chart, left-only notch gap. Phone: fixed tab bar with Rotation, readable names.
  Funds are LONG only in this viewer. Light mode bars are green / red.
KEEP on the server as they are: icon-192.png, icon-512.png, apple-touch-icon.png and any other icon files.
Always upload index.html, app.html and sw.js TOGETHER.

DAILY DATA WITHOUT RE-UPLOADING app.html
  The viewer looks for fresh data every time it opens (online):
   1. pack.csv in this same folder  - the file from the Exporter (EXPORT OUTPUT CSV), renamed to pack.csv
   2. the AY_OUTPUT Google Sheet     - if the export is pasted there and the sheet is shared "anyone with the link"
  If either is newer than what the phone has, it is applied and remembered on the phone (works offline afterwards).
  If neither is reachable the baked-in 26 Nov data is shown.
  To check on a phone: type ??data in the search box - it lists the sources and what was loaded.

NEXT CODE UPDATE: replace app.html, then change BOTH the ?v=... in index.html and in sw.js, and bump ay-viewer-v131 -> v132.
PHONES: users get the new version on the next open while online (one automatic reload). Nothing to reinstall.
  If a phone still shows the old screen: close the app fully and open again while online.

Requirements: https only; all files in the same folder; keep the file names exactly as above.

==================== OLDER NOTES (previous viewer) ====================
ALPHAYANTRA — installable web app (PWA)

UPLOAD everything in this folder to one https folder on alphayantra.in, e.g.
  https://alphayantra.in/app/
so that https://alphayantra.in/app/ opens index.html.

Files:
  index.html            app shell (registers the service worker, hosts the viewer)
  app.html              the viewer itself (= ALPHAYANTRA Viewer Standalone.html, renamed)
  manifest.json         name, icon, colours, full-screen mode
  sw.js                 service worker — offline cache, network-first updates, notifications
  push.js / push-config.js   watchlist alert client + your VAPID key / Apps Script URL (see NOTIFICATIONS)
  push-relay-worker.js  Cloudflare Worker source (NOT uploaded to alphayantra.in — pasted into Cloudflare, see NOTIFICATIONS)
  push-backend.gs       Apps Script source (NOT uploaded — pasted into Google Sheets → Apps Script)
  trend-states.json     tiny per-stock trend file (SHORT/LONG) — regenerated with every data rebuild
  icon-*.png            app icons

INSTALL on Android: open the URL in Chrome → menu ⋮ → "Install app" (or "Add to Home screen").
iPhone (iOS 17 / 18): use SAFARI (not Chrome/Brave), open the FOLDER url exactly —
  https://alphayantra.in/app/  (with the trailing slash — the page that shows the app) —
  wait for it to fully load, then Share → "Add to Home Screen" → Add.
  If an earlier icon opens in Safari: delete that icon, then Settings → Safari → Clear History
  and Website Data (or at least reload the page once online), and add it again.
  iOS 26: the Add sheet shows an "Open as Web App" switch — leave it ON.
  Check the hosting serves manifest.json as application/json (open it in the browser: it must
  display the JSON, not download or 404).

UPDATING: replace app.html (new viewer standalone) and bump the cache name in sw.js (ay-viewer-v1 → v2).
Users get the new version the next time they open the app while online.

Optional APK: paste the URL into https://www.pwabuilder.com → Android → download the .apk/.aab.

Requirements: https only; all files in the same folder; keep the file names exactly as above.
13 Oct 2026 build: app.html = viewer with data as of 12 Oct 2026 (stocks, MF, world markets, Global X). sw.js cache ay-viewer-v16, index.html iframes app.html?v=20261013. Upload index.html, app.html, sw.js together (replace).

13 Oct 2026 (2nd) build: app.html = viewer with the 30W-EMA long-entry gate, data as of 12 Oct 2026. sw.js cache ay-viewer-v17, index.html iframes app.html?v=20261013b. Upload index.html, app.html, sw.js together (replace).

13 Oct 2026 (3rd) build — WATCHLIST ALERTS: sw.js cache ay-viewer-v19, index.html iframes app.html?v=20261013d. Upload index.html, app.html, sw.js, push.js, push-config.js, trend-states.json together.

==================== NOTIFICATIONS (watchlist trend-change alerts) — NO FIREBASE ====================
What the user sees: Settings (gear, phone) → ALERTS → TURN ON (then SEND TEST to check this phone). Every day around 08:30 IST,
ONE notification lists the watchlist stocks (up to 50) that turned uptrend / downtrend (SHORT and LONG) in the newest data.
Stocks only. Nothing is sent on days with no new data or no changes.
Works on Android (Chrome, installed or in the browser) and iPhone (iOS 16.4+, installed from SAFARI to the Home Screen —
Settings → Notifications → ALPHAYANTRA must be allowed). Without the setup below, Android still gets a best-effort local check
(Chrome decides the time); iPhone needs the full setup.

HOW IT WORKS: the phone subscribes with standard Web Push (VAPID). Apps Script (free, on a Google Sheet) runs the 08:30 job and
hands the messages to a tiny Cloudflare Worker (free) that encrypts them and delivers to Apple / Google push servers
(Apps Script alone cannot — Apple needs HTTP/2). No Firebase, no app store, no paid service.

ONE-TIME SETUP (about 15 minutes):
 A. CLOUDFLARE WORKER (the relay)
    1. https://dash.cloudflare.com → sign up (free) → Workers & Pages → Create → Hello World → name "alphayantra-push" → Deploy.
    2. Edit code → delete everything → paste push-relay-worker.js → Deploy.
    3. Open  https://alphayantra-push.<your-account>.workers.dev/keygen  in a browser → it shows publicKey + privateKey. Keep them.
    4. Worker → Settings → Variables and Secrets → add 4 entries, then Deploy again:
         VAPID_PUBLIC   = publicKey        VAPID_PRIVATE = privateKey (Secret)
         VAPID_SUBJECT  = mailto:you@alphayantra.in
         RELAY_SECRET   = a long random string (Secret) — you will paste the same into Apps Script
 B. GOOGLE APPS SCRIPT (the daily job + phone registry)
    5. Google Sheets → new sheet "AY Push" → Extensions → Apps Script → paste push-backend.gs.
       Project Settings (gear) → Script properties → add
         STATES_URL   = https://alphayantra.in/app/trend-states.json   (your real folder URL)
         RELAY_URL    = https://alphayantra-push.<your-account>.workers.dev/send
         RELAY_SECRET = same as the Worker
       Run setup() once (authorise). Deploy → New deployment → Web app · Execute as Me · Who has access: Anyone → copy the /exec URL.
 C. THE APP
    6. push-config.js → vapidKey = publicKey (step 3), pushApi = /exec URL (step 5). Upload push-config.js with the rest of this folder.
    7. On a phone: open the installed app → Settings → ALERTS → TURN ON → SEND TEST. The notification should arrive within seconds.
       (Apps Script editor → sendTest() sends a test to every registered phone; the Log tab shows what happened.)

EVERY DATA REBUILD: upload the new trend-states.json together with app.html (it is what the 08:30 job compares).
The job only notifies when the file's asOf date changed since its last run — upload before 08:30 IST for same-morning alerts.
To change the time: edit SEND_HOUR / SEND_MIN in push-backend.gs and run setup() again (Apps Script fires within ±15 min).
Phones that uninstalled / revoked are switched to Active = FALSE automatically in the Push tab.
If you ever regenerate the VAPID keys, every phone must TURN ON again.

15 Oct 2026 build: app.html = viewer with data as of 14 Oct 2026 (all universes). sw.js cache ay-viewer-v21, index.html iframes app.html?v=20261015. Upload index.html, app.html, sw.js, trend-states.json together.

15 Oct 2026 (2nd) build: sector map update (93 symbols, 2 new industries), POST IPO 2-3 YEARS screen now = curated list. sw.js cache ay-viewer-v22, index.html iframes app.html?v=20261015b. Upload index.html, app.html, sw.js.

15 Oct 2026 (3rd) build: POST IPO lists survive the SAF sheet override. sw.js cache ay-viewer-v23, index.html iframes app.html?v=20261015c. Upload index.html, app.html, sw.js.

15 Oct 2026 (final) build: data pack rebuilt from the 15 Oct export (2230 stocks incl. new BSE listings, as of 14 Oct). sw.js cache ay-viewer-v30, index.html iframes app.html?v=20261015j. Upload index.html, app.html, sw.js, trend-states.json.

16 Oct 2026 build — PUSH WITHOUT FIREBASE: standard Web Push via Cloudflare relay; watchlist up to 50; SEND TEST button. sw.js cache ay-viewer-v52, index.html iframes app.html?v=20261016e. Upload index.html, app.html, sw.js, push.js, push-config.js, trend-states.json together. Set up the Worker + Apps Script per NOTIFICATIONS (the old Firebase project is no longer used).

26 Oct 2026 build — EXTENDED ⚑ (LONG, stocks: uptrend + close ≥60% above the 30-week EMA) chip/flag/filter next to PULLBACK; tighter mobile legend so SCREENER fits the top row. sw.js cache ay-viewer-v54, index.html iframes app.html?v=20261026a. Upload index.html, app.html, sw.js.

5 Nov 2026 build (b) → 9 Nov 2026 build: major + factor index constituents updated to NSE lists of 9 Nov 2026 (38 factor indices, NSE names), Nifty Healthcare Index added; 11 Nov: 20 more major indices (57 total) so every Ratio Charts index is in TrendMatrix, ICICIPRULI renamed ICICILIFE, Embassy REIT as 542602, BAGMANE/BIRET dropped. 11 Nov build (g): viewer baked from the 11 Nov 12:38 export - stocks as of 11 Nov, funds 9 Nov (72 new NSE listings added), world markets + Global X as of 10 Nov, daily breakouts to 11 Nov, weekly to 6 Nov; VIEWER IS NOW FULLY PACK-DRIVEN — stocks, prices, mcap, index lists, sector map, SAF screens, breakouts, ratio charts all come from the master export (Alphayantra Output csv); the baked copies are only fallbacks. Data: (funds, world markets, Global X, breakouts, VCP volume), Strategic Alpha screens rebuilt (saf-screens.js — upload it too), Ratio Charts (87 indices in BROAD / SECTORAL / THEMATIC / FACTOR categories + ALL, NIFTY 500 / NIFTY 50 base toggle), 8:30 AM ALERTS / push notifications REMOVED (push.js, push-config.js no longer loaded — delete them from the server). app.html = viewer with the Nov 5 pack, professional palette (cool-neutral light, lifted dark panels, neutral brief cards), TODAY’S STORY (auto-plays once per data date), RATIO CHARTS tab (desktop; phone: Settings → ANALYTICS) from the Ratio Charts sheet (all universes as of 4 Nov 2026), redesigned DAILY/WEEKLY BRIEF (uptrend-only cards, all four universes, phone/landscape compact), charcoal + gold theme (dark & light), viewer pack-load race fix. sw.js cache ay-viewer-v106, index.html iframes app.html?v=20261125a, manifest/index theme colour #0d0e11. Upload index.html, app.html, sw.js, trend-states.json, manifest.json, saf-screens.js together (replace).

13 Nov 2026 build (b): viewer baked from the 13 Nov 13:00 export (VCP volume to 13 Nov) - stocks as of 13 Nov, funds / world markets / Global X as of 12 Nov, daily breakouts to 13 Nov, weekly to 13 Nov, Ratio Charts to 13 Nov; all 34 Strategic Alpha screens rebuilt from the 13 Nov screener exports (saf-screens.js - upload it too). sw.js cache ay-viewer-v108, index.html iframes app.html?v=20261125a.

17 Nov 2026 build (a): viewer baked from the 17 Nov 06:33 export (all universes as of 16 Nov). FIX: the export wrote Ratio Charts (ratio.csv, ~200K chars) and the SAF screen list (saf.csv, ~70K) as single cells; Google Sheets caps a cell at 50,000 characters, so the viewer never received new Ratio Charts from the output sheet. Both are now exported as 30K chunks (ratio.csv#0.., saf.csv#0..) and the viewer joins them (old single-cell packs still read). Re-export from the master and re-import the sheet once. sw.js cache ay-viewer-v109, index.html iframes app.html?v=20261125a. Upload index.html, app.html, sw.js, trend-states.json together.

18 Nov 2026 build (b): viewer baked from the 18 Nov 03:49 export (all universes as of 17 Nov, daily breakouts to 17 Nov, weekly to 13 Nov, Ratio Charts to 17 Nov); DVH (DEEP VALUE HOLDINGS) replaced with the Clovek Deep Value rebalance list of 20 (saf-screens.js - upload it too). sw.js cache ay-viewer-v110, index.html iframes app.html?v=20261125a.

18 Nov 2026 build (c): ROTATION (desktop, stocks) - the IN UPTREND label is now a chip; click it to switch to IN DOWNTREND (groups whose composite trend is down, momentum order unchanged) and the sort chip becomes FRESH DOWNTREND (newest downtrend first; MOMENTUM stays the default). Phone/landscape, funds and world markets unchanged. sw.js cache ay-viewer-v112, index.html iframes app.html?v=20261125a.

18 Nov 2026 build (d): SCREENER > INDICES - new sub-tab (before VCP SCREENER) screening the 87 Ratio Charts indices (BROAD / SECTORAL / THEMATIC / FACTOR chips on desktop, CATEGORY facet in the phone filters; BROAD default). SHORT = daily rule set on a daily grid (3 months), LONG = weekly + monthly rule set on a weekly grid (13 weeks); index volume = sum of member-stock volumes from the VCP sheet, threshold = per-stock volume x members with data. Rows come from the master export (idxs rows in the pack); click a row = TrendMatrix members. sw.js cache ay-viewer-v113, index.html iframes app.html?v=20261125a.

29 Nov 2026 build (revamp): NEW-LOOK viewer + new-look Exporter. Data as of 27 Nov 2026 for stocks (2,275), 26 Nov for funds, 25 Nov for world / Global X; ADX highs and lows to 27 Nov for every stock. sw.js cache ay-viewer-v158, index.html iframes app.html?v=20261129e. Upload ALL files in this folder: index.html, app.html, sw.js, manifest.json, trend-states.json, sec-map.js, saf-screens.js. Icons already on the server stay as they are.
What changed since the 26 Nov package:
- RETRIGGER: fires on the day the close crosses a new pivot, and only if that pivot is at least 10% (SHORT) / 20% (LONG) above the last retriggered pivot or the pivot that started the uptrend. Funds, world and Global X use 5% / 10%.
- SAF: all screens rebuilt from the 27 Nov screener exports; new screen NANOCAP MULTIBAGGERS; DVH, Recently Listed and Post IPO Master untouched. Sector map: 22 stocks added.
- PRE-CLOSE tab (stocks): potential uptrends, retriggers and downtrends from same-day prices. Opens 3:00 to 3:30 PM IST on trading days, only when the Intraday Prices sheet (1t2grDQxYMwOzx4iy-ng4PYZ_70bQJ5dm_FbwbbyxQ4s, first tab) carries a date later than the stock closes date. A1 = date (e.g. Nov 30), B1 = Weekly Close on the week's last trading day (LONG is enabled only then), C1 = Nifty 50 level. Stocks not in that sheet are left out. On phone and landscape the tab is under Settings.
- TRENDMATRIX EXPORT: ADX 14 is calculated from the ADX High Low sheet; a session missing from that sheet (e.g. Muhurat) is skipped.
- IN SCREENER flag next to the stock name everywhere a stock is listed.
- Every dropdown has a search box; on desktop just start typing.
- Dashboard tiles (sectors, industries, fresh uptrends from In Screener stocks, Strategic Alpha Framework, watchlist).
- Theme: sliding switcher highlight, glass tab bar and search bubble at the bottom on phone, glass rail with search under the tabs in landscape (same seven tabs in every market), tilt / glare on cards, bars fill in.
- Desktop top bar is fixed: the search slot keeps one width and nothing moves between tabs, markets or on typing.
- Ratio Charts: the index list opens on positive momentum only, with Show more.
- Viewer: funds are LONG only. No pinch or focus zoom on phone.

29 Nov 2026 build 20261129t (cache ay-viewer-v171)
- index.html is now the app itself. There is no inner frame any more; the page scrolls natively.
- app.html is only a small redirect to index.html, kept so old home-screen installs and bookmarks keep working. Upload it too.
- Upload every file in this folder and replace the old ones. sw.js must be replaced so phones pick up the new build.

30 Nov 2026 build 20261130g (cache ay-viewer-v178)
- TrendMatrix export: industry rank is given only for industries with at least 3 stocks (unchanged rule).
- Industry names that differed only by spacing, case or punctuation are merged (Diamond & Jewellery was listed twice). sec-map.js is updated - upload it too.

2 Dec 2026 build 20261202b (cache ay-viewer-v207), stocks to 1 Dec 2026
Upload index.html, app.html, sw.js, trend-states.json and sec-map.js together (manifest.json and saf-screens.js are unchanged copies).
- Data: stocks to 1 Dec 2026; funds, world and Global X to 30 Nov 2026 (output file built 1 Dec 17:52 IST).
- Dashboard tiles: Fresh uptrends, Fresh retriggers, Fresh downtrends (phone drops the In uptrend tile); each shows how many are from the watchlist.
- Ticker: fresh uptrends with % since change, flag and days / weeks since the change.
- Pre-Close: a star marks stocks that are in the watchlist.
- Ratio Charts (desktop, stocks): Sectors and Industries, an equal-weight average of the members (at least 3 with prices for the period).
- Search: the last 5 searches are remembered on the device, separately for Stocks, Funds, World and Global X; tapping one opens it (the list no longer closes or moves before the tap lands).
- Watchlist: the whole Matrix / Table switch is clickable now.
- Weekly trend marks dated on the last session of a short week are no longer dropped.

2 Dec 2026 build 20261202c (cache ay-viewer-v208), stocks to 1 Dec 2026
Upload index.html, app.html, sw.js and trend-states.json together (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
- Data: unchanged dates (stocks to 1 Dec 2026; funds, world and Global X to 30 Nov 2026).
- Dashboard (stocks), all layouts: "In uptrend now" cards for the sectors and industries in uptrend, each with its own animated drawing.
  Desktop and landscape: ten cards, 5 sectors + 5 industries by momentum (industries fill in when fewer than 5 sectors are in uptrend).
  Phone: six cards (3 + 3, same rule). Desktop: pointing at a card shows its top 5 stocks; phone and landscape: a tap turns it over.
  A stock line opens Analysis; anywhere else on the card opens the group in TrendMatrix. The daily-brief text is gone from phone and landscape.
- TrendMatrix: when one sector or one industry is selected, its drawing plays (behind the table on desktop, in a strip on phone and landscape).
- Tile arrows: Fresh uptrends opens TrendMatrix on U starts; Strategic Alpha Framework opens the SAF screens. The SAF mark sits behind the SAF card.
- Analysis (stocks): a TradingView link beside the star.
- Pre-Close: renamed "Trend changes in the making" (Uptrends / Retriggers / Downtrends forming).
- Industries: "Enviromental Services" in the source sheet is merged into Environmental Services (6 stocks). The merge is done inside the app; sec-map.js is unchanged.
- A sector or industry needs at least 3 stocks to be listed on the dashboard. The SAF screen list now opens above the preset and filter rows.
- Fixes found in the full check: card backs for groups with no colour family (Miscellaneous, Other) were see-through; Screeners month labels overlapped when a month had one column; the Momentum heading on the Fresh uptrends / SAF tables ran into the next column.

2 Dec 2026 build 20261202d (cache ay-viewer-v209), all four universes to 1 Dec 2026
Upload index.html, app.html, sw.js and trend-states.json together (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
- Data only: output file built 2 Dec 14:04 IST. Stocks are still to 1 Dec 2026; funds, world and Global X move from 30 Nov to 1 Dec 2026.
- The app itself is the same as build 20261202c.

2 Dec 2026 build 20261202e (cache ay-viewer-v210), all four universes to 1 Dec 2026
Upload index.html, app.html, sw.js and trend-states.json together (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
- iPhone: the page now starts below the whole status-bar strip, so the moving ticker is no longer under the blur iOS puts on that strip.
- Ticker: the edge fade no longer uses a mask over the moving text.
- Pre-Close: "Retriggers forming" also counts a pivot that is confirmed and crossed on the same session (same rule as the new Exporter).
- Data is unchanged from build 20261202d. The trend marks in this build are still from the old retrigger rule; they change after the next export with the new Exporter.

2 Dec 2026 build 20261202f (cache ay-viewer-v211), all four universes to 1 Dec 2026
Upload index.html, app.html, sw.js and trend-states.json together (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
- iPhone installed web app: the ticker at the top was blurred. iOS 26 treats anything fixed or sticky at the top of the page as a toolbar and blurs the page just below it. On touch devices the fixed cover over the status-bar strip is removed, and the floating summary pill only exists after the page has been scrolled, so nothing sits at the top edge while the ticker is on screen.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

2 Dec 2026 build 20261202g (cache ay-viewer-v212)
Upload index.html, app.html, sw.js and trend-states.json together.
- iPhone installed web app on iOS 26 / 27: the status bar is now an ordinary solid bar ("black" instead of "black-translucent"), so the page sits below it and nothing of the page lies under the bar for iOS to blur.
- iOS reads this setting only when the web app is added to the Home Screen: delete the Alphayantra icon and add it again from Safari (Share > Add to Home Screen) after uploading.

2 Dec 2026 build 20261202h (cache ay-viewer-v213), stocks to 2 Dec 2026; funds, world and Global X to 1 Dec 2026
Upload index.html, app.html, sw.js and trend-states.json together (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
- Data is from the new Exporter, so retriggers follow the corrected rule (a pivot confirmed and crossed on the same session or week fires).
- Dashboard: the fresh uptrends table is removed. Strategic Alpha Framework is on the left and the watchlist on the right (phone: SAF full width, watchlist below). SAF shows "25 leaders by momentum" in small text, no rank numbers; on phone all 25 scroll inside the tile after ten rows.
- Names are the same everywhere: Uptrend starts, Retriggers, Downtrend starts.
- The share of stocks in uptrend is no longer shown for any sector, industry or category.
- Loaded date: shown at the top of the dashboard on every layout, and in the ticker strip on desktop and landscape.
- Phone: solid bottom bar; the SHORT / LONG switch sits at the right end of the ticker strip; slimmer top block; smaller ticker text.
- TrendMatrix, Screeners and Rotation: one legend line or column headings; clipped labels fixed.
- Search: after picking a result the search box closes; recent searches show only when the empty box is clicked afresh.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

3 Dec 2026 build 20261203a (cache ay-viewer-v214), same data as 20261202h
Upload index.html, app.html and sw.js (trend-states.json is unchanged).
- Fix: the Rotation controls (Indices / Factor indices / Sectors / Industries, In uptrend / In downtrend, sort) could not be clicked on desktop and landscape and were missing on phone in build 20261202h. They work again on all three.
- Phone: the SHORT / LONG switch is inside the bottom bar (always in reach); search is a smaller button at the bar's height; the bar highlight no longer moves when the switch is tapped.
- Checked: every button, tab, switch and row on every tab, layout and universe can be reached by a click or tap.

3 Dec 2026 build 20261203b (cache ay-viewer-v215), same data as 20261202h
Upload index.html, app.html and sw.js (trend-states.json is unchanged).
- Guide: a new tab that explains the app tab by tab, in tab order, with every flag and marker for SHORT and LONG. It follows the Stocks / Funds / World / Global X switch. Desktop: Guide tab. Phone: More. Landscape: Settings.
- Dashboard: Theme flow, Market breadth and Longest uptrends are removed on every layout; the watchlist has its own tile; the heatmap stays.
- TrendMatrix: on desktop, hovering a bar part shows when that uptrend or downtrend started (from full history), its retriggers and the % move, ongoing or completed. On phone and landscape the same details open with a tap and close with a tap elsewhere.
- Charts: drag the price axis or the date axis to stretch or squeeze, drag the chart to move through time (with room after the latest bar), and use the reset button at bottom right to return to the default view. Click one day, then a later day, to see the % move between them. Hovering a day shows its date and price.
- The chart button in Analysis uses a plain chart icon.
- Analysis peers: when no other stock shares the industry, peers come from the same sector.
- Desktop: SHORT and LONG show "daily" and "weekly" under them; the tabs are spaced so all ten fit on common laptop widths.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

3 Dec 2026 build 20261203c (cache ay-viewer-v216), same data as 20261202h
Upload index.html, app.html and sw.js (trend-states.json is unchanged).
- Pre-Close: a stock opened from the Pre-Close tab gets the previous / next bar in Analysis (like TrendMatrix), stepping through Uptrends forming, Retriggers forming and Downtrends forming in the order shown. Tap "Pre-Close" in the bar to go back.
- Those stocks show a large "Trend change forming" note with the change that is forming, the Pre-Close price, change and time, and that it is not final until the close. The price at the top shows the Pre-Close price, and the chart adds the Pre-Close day as a forming bar marked in amber.
- Opening the same stock from anywhere else shows the normal view.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

4 Dec 2026 build 20261204a (cache ay-viewer-v217), data to 4 Dec 2026 (stocks) and 3 Dec 2026 (funds, World, Global X)
Upload all four files: index.html, app.html, sw.js and trend-states.json (the data changed).
- Dashboard, desktop, Stocks: "In uptrend now" is a spotlight. One sector or industry is shown big with its animation, its stocks sit beside it in a table (Price, 1D, MCap, In trend, Supp / res, Vs level, Since change), and the next ones play as smaller cards in a moving strip with "Next in 7s" and a timer on each card. It moves on every 9 seconds, holds while the pointer is over it, and has previous, pause and next. Phone and landscape keep the cards.
- Stocks in each sector and industry on the dashboard are listed by momentum only (on every layout).
- Dashboard leaders tile (Strategic Alpha Framework and Leaders) uses the TrendMatrix table columns on every layout.
- Landscape table view (TrendMatrix and the leaders tile): a new column with the sector and the industry under it.
- BSE 500143 now shows as AHB Capital everywhere (same code, new name).
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

4 Dec 2026 build 20261204b (cache ay-viewer-v218), same 4 Dec data with market caps and names from the Complete Stocks sheet (Sheet2)
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Market cap and company name now always come from the Complete Stocks sheet. AHB Capital (500143) shows 453 cr, as in the sheet.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

6 Dec 2026 build 20261206a (cache ay-viewer-v219), data to 4 Dec 2026 for Stocks, Funds and World; Global X to 3 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json (the data changed).
- Screeners, desktop and landscape: a Price column on every row (NAV for Funds). Phone is unchanged.
- Funds and World now run to 4 Dec. Global X stays at 3 Dec: the 5 Dec export had lost the Global X categories, so that part was not used.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

6 Dec 2026 build 20261206b (cache ay-viewer-v220), same data as 20261206a: Stocks, Funds and World to 4 Dec 2026, Global X to 3 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- No change to the viewer itself since 20261206a; rebuilt so it matches Exporter build "6 Dec 2026 b".
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

6 Dec 2026 build 20261206c (cache ay-viewer-v221), data to 4 Dec 2026 for all four universes
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Global X now runs to 4 Dec with its 22 categories, computed from the World Markets sheet by Exporter build "6 Dec 2026 b".
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

7 Dec 2026 build 20261207a (cache ay-viewer-v222), data to 4 Dec 2026 for all four universes
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Phone dashboard: "In uptrend now" is one big card with its animation, its top five stocks under it, and Before / Next cards with the timer, in the same space the six cards took. A small Sectors / Industries switch sits on the card.
- Landscape dashboard: the same, with the big card on the left and the stocks table on the right; the Daily Brief is one line (about a quarter of its earlier height).
- Desktop is unchanged. The Model Portfolio page is in the Exporter only and is not part of the website.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

8 Dec 2026 build 20261208a (cache ay-viewer-v223), stocks to 7 Dec 2026; funds, world and Global X to 4 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Phone and landscape tables show In trend (the up / down days chip) where Vs level was; desktop keeps Vs level.
- Screeners: a small Table switch at the right end of the months row. The columns up to the dots stay in place; On swaps the dots for more columns, in the screener's own order.
- Funds only: support, resistance and the distance from that level are no longer shown anywhere (tables, Analysis chart and panel, Guide). The funds tables carry a 1D (SHORT) / 1W (LONG) change column on desktop and landscape.
- In trend chip: a change on the latest date now reads 0D; one from the day before reads 1D.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

9 Dec 2026 build 20261209a (cache ay-viewer-v224), stocks to 7 Dec 2026; funds, world and Global X to 4 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Analysis, next to the symbol: the date the current trend began and the % since that change (for example "UPTREND since 3 Dec 2026 -2.7% since change"). The session count is gone.
- Analysis chart: when the uptrend-start line and the support or resistance line are close, the lower line's label sits under its line, so the two no longer print on top of each other.
- A stock opened from Pre-Close: the large "Trend change forming" block is now one slim strip that says what is forming, that it is not final, and the close it needs ("Needs a close above 647.20 to confirm"; below for a downtrend start). The header's trend chip is dropped there, and on phone and landscape the chart ends above the bars at the bottom.
- Nothing leaves the screen on phone or landscape: the Analysis blocks are capped at the screen width.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

9 Dec 2026 build 20261209b (cache ay-viewer-v225), stocks to 7 Dec 2026; funds, world and Global X to 4 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Pre-Close: a retrigger is shown as forming only on a level that formed after the uptrend began. A level from before the uptrend start no longer counts.
- Past retrigger marks on the charts follow the same rule from the next output CSV exported with Exporter build 9 Dec 2026 b.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

10 Dec 2026 build 20261210a (cache ay-viewer-v226), stocks to 7 Dec 2026; funds, world and Global X to 4 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Filters keep their place. In Screeners and TrendMatrix the search box, the dropdowns, the preset chips, Clear and Export no longer change size or move when a filter is picked. Clear holds its spot and only shows once a filter is set.
- TrendMatrix: the sector / industry heading now sits under the filter controls, right above the list, instead of pushing the controls down.
- Charts: hovering (or touching) shows the date and price at the foot of the hover line, on the date axis.
- Funds search: the suggestions show the whole fund name (it wraps instead of being cut) with the category under it; the list is wider on desktop. Same in the Watchlist add box.
- Trend start date: Rotation shows a Since column with the date the uptrend or downtrend began (desktop and landscape). The Dashboard shows the date next to the sessions / weeks on all screen sizes.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

10 Dec 2026 build 20261210b (cache ay-viewer-v227), stocks to 7 Dec 2026; funds, world and Global X to 4 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Stock charts (Analysis): a small flag button beside the 1Y / 2Y / ALL buttons. Click it and every day the stock was in the screener is marked with a light dotted line (every week in LONG). Click again to hide them. The choice is remembered.
- The screener history from 2023 to 8 Dec 2026 is built into the page (daily and weekly). Newer days come from the output CSV as before.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

11 Dec 2026 build 20261211a (cache ay-viewer-v228), stocks to 7 Dec 2026; funds, world and Global X to 4 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- No change to the website screens in this build. It goes with Exporter build 11 Dec 2026, which lists stocks that have no sector or industry.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

11 Dec 2026 build 20261211b (cache ay-viewer-v229), stocks to 7 Dec 2026; funds, world and Global X to 4 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- No change to the website screens. It goes with Exporter build 11 Dec 2026 b (Modern Insulators, Uday Jewellery, Ennature Bio Pharma, Cospower Engineering and Quick Heal now have a sector and industry; they reach the website through the output CSV).
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

11 Dec 2026 build 20261211c (cache ay-viewer-v230), stocks to 7 Dec 2026; funds, world and Global X to 4 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- No change to the website screens. It goes with Exporter build 11 Dec 2026 c, where idle cash in the Model Portfolio earns 6.5% a year, credited for every calendar day.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

12 Dec 2026 build 20261212a (cache ay-viewer-v231), stocks to 7 Dec 2026; funds, world and Global X to 4 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Strategic Alpha screens rebuilt from the 12 Dec screener exports. Every screen now keeps only stocks that are in the RS rating file (1,067 stocks). Deep Value Holdings is unchanged.
- Seven screens have no stock left after that and are not listed: Above 200 DEMA, Interesting SME Companies, Low Equity Low Free Float Rounding Bottom, Magic Formula, Nanocap Multibaggers, Penny Stocks Rounding Bottom, Undervalued Rounding Bottom.
- It goes with Exporter build 12 Dec 2026 and the SAF sheet file "SAF Sheet 12 Dec 2026.csv".
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

12 Dec 2026 build 20261212b (cache ay-viewer-v232), stocks to 11 Dec 2026; funds to 10 Dec 2026; world and Global X to 11 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Built from the Alphayantra Output of 12 Dec 2026 6:39 AM (2,276 stocks), made with Exporter build 12 Dec 2026 and the new SAF sheet.
- Strategic Alpha screens are the 12 Dec ones (only stocks in the RS rating file; Deep Value Holdings unchanged).
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

12 Dec 2026 build 20261212c (cache ay-viewer-v233), stocks, funds, world and Global X all to 11 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Built from the Alphayantra Output of 12 Dec 2026 7:30 PM (2,276 stocks; funds now to 11 Dec).
- Funds, World and Global X dashboards now have the same "In uptrend now" board as Stocks, each category, region and theme with its own animated drawing. With nothing in uptrend the plain tile shows (0 in uptrend, None right now).
- Overlaps fixed: an open sort or filter list is no longer drawn over by the search box and filters below it; the day count in a Matrix bar no longer sits under a retrigger diamond or uptrend-start line; the top search list is no longer hidden on the Watchlist tab.
- It goes with Exporter build 12 Dec 2026 · b.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

13 Dec 2026 build 20261213a (cache ay-viewer-v234), stocks, funds, world and Global X all to 11 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Same data as 20261212c (Alphayantra Output of 12 Dec 2026 7:30 PM, 2,276 stocks).
- Phone only: tapping search opens a Search page (last 5 searches as chips with Clear all, a Go to list, market switch, Home circle + search field + mic at the bottom). Typing shows results on the same page.
- Phone only: the bottom bar folds into one Home circle while scrolling; it opens again on tapping the circle or on pulling further at the top or bottom of the page.
- Desktop and landscape are unchanged.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

13 Dec 2026 build 20261213b (cache ay-viewer-v235), stocks, funds, world and Global X all to 11 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Same data as 20261213a.
- Phone search page with the keyboard up: the page is now fitted to the part of the screen above the keyboard, so the results stay in view. The big "Search" title hides while the keyboard is up; Home, the search field and the mic sit just above the keyboard.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

13 Dec 2026 build 20261213c (cache ay-viewer-v236), stocks, funds, world and Global X all to 11 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Same data as 20261213a / b. Speed build for the phone.
- Fault in 20261213b fixed: with the keyboard up on the search page the app kept working without pause, which made everything lag. It is now idle there.
- Typing in search: the letter shows at once and the results follow; the page behind the search page is not drawn while it is open.
- Dashboard: no continuous re-layout while idle; a card change no longer redraws the whole board for 1.4 s; timer ring, moving parts of the drawings and the pulsing dot now run without redrawing the page.
- Phone and landscape only: card comes in with a short fade (no blur), colour glow behind the board is still, stocks table is plain (not frosted), the two small Before / Next tiles show their drawing without motion. Drawings pause while a finger is on the screen and when off screen.
- Parts of the dashboard that only show on desktop are no longer built on phone and landscape.
- Desktop looks and behaves as before.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

14 Dec 2026 build 20261214a (cache ay-viewer-v237), stocks, funds, world and Global X all to 11 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Recent-IPO engine restored. On 12 Dec the RECENTLY LISTED and POST IPO master lists were cut to the RS rating file, and those two lists decide which stocks run on the fast engine for young listings (SMA 5/9, RS 21, pivot 4/4, 22-bar warm-up, hand-over from session 120). 153 recent listings were therefore on the standard engine or had no trend. Their SHORT trends are recalculated here with the Exporter's own engine on the 12 Dec 7:30 PM prices; everything else in that export is unchanged.
- 61 of them had no trend and now show one (23 uptrend, 38 downtrend); CORDELIA is now in uptrend and MILKYMIST in downtrend. 11 Dec downtrend starts: 18 (was 14).
- Pre-Close now runs the same recent-IPO engine, so young listings are no longer left out of it.
- SAF screens on screen are unchanged (still RS stocks only).
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

14 Dec 2026 build 20261214b (cache ay-viewer-v238), stock prices, funds, world and Global X to 11 Dec 2026; daily screener to 14 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Built from Alphayantra Output of 14 Dec 2026 1:37 PM (Exporter build 14 Dec 2026): daily screener now includes 14 Dec, two fund NAVs and the sector map updated. Stock prices and stock trends in it are the same as the 12 Dec 7:30 PM export.
- That export was still made with the old SAF sheet (RECENTLY LISTED 28, POST IPO master 103, no RS list), so the recent-IPO engine pool was the small one again. The same correction as in 20261214a is applied here: the 153 recent listings' SHORT trends come from the Exporter's own engine run with the full lists.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

16 Dec 2026 build 20261216a (cache ay-viewer-v239), stocks to 15 Dec 2026; funds, world and Global X to 14 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Built from Alphayantra Output of 15 Dec 2026 7:57 PM (Exporter build 15 Dec 2026). That export was still made with the old SAF sheet, so the recent-IPO correction is applied again (the 153 recent listings' SHORT trends).
- Daily screener: every session shown (5 Aug to 15 Dec 2026, 90 sessions) is exactly the list in the backtest file "Backtest Strong Stocks Breakout" given on 16 Dec. The screener sheet's lists for those days are no longer used. In Screener flags, the Screeners tab and the chart screener marks all follow it. 8 Nov 2026 (Sunday session) is in the backtest file but not in the price sheet, so it is not shown.
- An export made with Exporter 16 Dec 2026 (20261216a) or later carries the same lists. An export from an older Exporter still carries the screener sheet's lists.
- Sector "Electicals" corrected to Electricals, DHOOTTRANS under Electricals / Cable, Modern Insulators (515008) added.
- Screen changes of 15 Dec are in this build: column headings stay frozen on phone and landscape lists; the phone bottom bar always stays as the full bar; charts measure a move only while you hold and drag; the chart screener flag starts off; headings are back on every dashboard list.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

16 Dec 2026 build 20261216b (cache ay-viewer-v240), stocks to 15 Dec 2026; funds, world and Global X to 14 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Everything in 20261216a, plus the recent-listing logic for every stock with less than 6 months of prices.
- Before, a stock got the recent-listing logic (SHORT) only if the SAF sheet listed it. Now every stock with fewer than 126 sessions of closes gets it from the prices themselves, whatever the SAF sheet holds. 18 young stocks that no list had are now on it.
- A stock that passes 6 months is handed over by the 120-session rule; it is not recalculated on the standard logic alone.
- The 122 stocks under 6 months: 33 in uptrend, 49 in downtrend, 40 with no trend yet (your 7:57 PM export had 12, 8 and 102).
- Pre-Close uses the same pool; the export now carries it.
- An export made with Exporter 16 Dec 2026 (20261216b) or later gives these trends on its own, with the SAF sheet as it is. LONG is unchanged.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

18 Dec 2026 build 20261218a (cache ay-viewer-v241), stocks to 15 Dec 2026, daily screener to 16 Dec 2026; funds, world and Global X to 15 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Built from Alphayantra Output of 16 Dec 2026 11:49 AM (Exporter build 20261216b). The recent-listing logic and the backtest screener lists are already in that export; the SAF screens are the 14 Dec SAF lists.
- Dashboard (stocks): "In uptrend now" has a third tab, Indices: the 57 major indices (no factor indices), each with its own animation. Sectoral and thematic indices use the animation of the sector or industry they track; 22 were drawn new.
- LONG speaks in weeks everywhere: in-trend ages read like 33W (lists, matrix strips, hover text, Analysis, Rotation, Ratio Charts). While this week's close is not in yet, weeks are counted to the last completed week, the brief reads "Week ended <date>" and that week's changes are tagged "last week". Prices and % changes in LONG still run to the latest day.
- Rotation: "Min 3 stocks" is on Sectors as well as Industries (stocks only), on by default.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

18 Dec 2026 build 20261218b (cache ay-viewer-v242), stocks to 15 Dec 2026, daily screener to 16 Dec 2026; funds, world and Global X to 15 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Everything in 20261218a (Indices tab on the stocks dashboard, LONG in weeks, Min 3 stocks on Sectors).
- Market cap: exports made between 16 Dec evening and 18 Dec carry no market cap for any stock (an Exporter fault once the new stocks sheet was in use, fixed in Exporter 20261218a). When the site loads such an export, or already has it saved on the device, each stock now keeps the market cap built into these files (as of 15 Dec 2026), so the market cap column, the cap filters and the SAF leaders are not left empty. An export that carries market caps is used as it is.
- The Breadth figures that depend on market cap are worked out when an export is read, so for those older exports they stay as they are until an export from Exporter 20261218a is in the output sheet.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

19 Dec 2026 build 20261219a (cache ay-viewer-v243), stocks to 15 Dec 2026, daily screener to 16 Dec 2026; funds, world and Global X to 15 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Everything in 20261218b.
- Screeners, SAF (desktop only): two more filters on the line of the SAF dropdown. RS Rating: above 70, above 80, above 90. RSI above: 50, 60, 70, 80, 90 (press the selected one again to turn it off). Clear resets both. Phone and landscape are unchanged.
- Both are worked out in the browser from the price history of whichever data the site is showing (the built-in data or the export in the output sheet), the first time the SAF screener is opened on a desktop.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

24 Dec 2026 build 20261224a (cache ay-viewer-v244), stocks to 15 Dec 2026, daily screener to 16 Dec 2026; funds, world and Global X to 15 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Everything in 20261219a.
- Week end before a Friday holiday: when Friday is a market holiday, Thursday is now taken as the week's last trading day, so LONG (weekly) runs to that week instead of stopping at the week before. Thu 24 Dec 2026 closes the week because Fri 25 Dec 2026 is a holiday. Fridays covered: NSE 2 Oct 2026, 25 Dec 2026, 26 Mar 2027, 29 Oct 2027; for world and Global X the NYSE ones (25 Dec 2026, 1 Jan 2027, 26 Mar 2027, 18 Jun 2027, 24 Dec 2027).
- Screeners, SAF: the RS Rating and RSI filters are also in landscape, on the line of the SAF dropdown.
- TrendMatrix and Watchlist (desktop, stocks): RS Rating, RSI above, Export, sort and Matrix/Table are held at the right of the presets, on one line, at the same place in SHORT and LONG. The preset labels shorten on narrower windows; below about 1430 px wide the right-hand group takes a second row. Export has a green outline and a download icon.
- TrendMatrix for funds, world and Global X has no Export.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

24 Dec 2026 build 20261224b (cache ay-viewer-v245), stocks to 15 Dec 2026, daily screener to 16 Dec 2026; funds, world and Global X to 15 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Everything in 20261224a.
- Holiday calendar: the full list of exchange trading holidays is now built in, not only the Fridays. A week counts as complete on its last trading day: its Friday, or earlier when every weekday left up to Friday is a holiday.
  NSE/BSE (stocks, funds, indices): 25 Dec 2026; in 2027: 26 Jan, 10 Mar, 22 Mar, 26 Mar, 14 Apr, 15 Apr, 19 Apr, 17 May, 16 Jun.
  Fri 29 Oct 2027 (Diwali Laxmi Pujan) is treated as a working day because Muhurat trading is held that day, so that week ends on the 29th.
  NYSE (world, Global X): 25 Dec 2026; in 2027: 1 Jan, 18 Jan, 15 Feb, 26 Mar, 31 May, 18 Jun, 5 Jul, 6 Sep, 25 Nov, 24 Dec.
- Pre-Close: no countdown and no price pull on an NSE holiday; the LONG lists open on the week's last trading day by the calendar as well as by the "Weekly Close" mark in the sheet.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

24 Dec 2026 build 20261224c (cache ay-viewer-v246), stocks to 15 Dec 2026, daily screener to 16 Dec 2026; funds, world and Global X to 15 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json.
- Everything in 20261224b.
- World and Global X: the NYSE holiday list from the NYSE page is built in for 2026, 2027 and 2028 (2028: 17 Jan, 21 Feb, 14 Apr, 29 May, 19 Jun, 4 Jul, 4 Sep, 23 Nov, 25 Dec; no New Year's Day holiday in 2028).
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

28 Dec 2026 build 20261228a (cache ay-viewer-v247), stocks, funds, world and Global X to 24 Dec 2026; daily screener to 28 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
- Built from Alphayantra Output of 28 Dec 2026 11:04 AM (Exporter build 27 Dec 2026, which takes Deep Value Holdings from the SAF sheet; this export carries the 20-stock list of 19 Dec).
- Rotation: no momentum % is shown. Each row keeps the momentum bar, without the number. The dashboard rotation card is the same.
- Ratio Charts: the momentum figure is gone from the header; the ranked list shows a bar in place of the number (green above zero, red below).
- It goes with Exporter build 28 Dec 2026.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

28 Dec 2026 build 20261228b (cache ay-viewer-v248), stocks, funds, world and Global X to 24 Dec 2026; daily screener to 28 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
- Built from Alphayantra Output of 28 Dec 2026 11:04 AM.
- Aligned: a blue mark beside a stock when the stock, its industry and its sector are in uptrend, on daily and weekly. A switch beside In screener lists only these, the Analysis trend card shows the four parts, and the legends carry the mark.
- Uptrend only: every sector, industry and index dropdown has a second entry (Uptrend sectors only, Uptrend industries only, Uptrend indices only) in TrendMatrix, Watchlist, SAF screens and Screeners. Funds, World and Global X have the same for categories, regions and themes.
- Rotation: the In downtrend list is sorted strongest momentum first.
- Analysis chart, light theme: the in-screener lines shown by the flag button are dark amber and heavier so they can be seen.
- It goes with Exporter build 28 Dec 2026 (20261228f).
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

28 Dec 2026 build 20261228c (cache ay-viewer-v249), stocks, funds, world and Global X to 24 Dec 2026; daily screener to 28 Dec 2026
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
- Built from Alphayantra Output of 28 Dec 2026 11:04 AM, with the bearish engulfing rows (be|meta, be#0 to be#5) that Exporter 20261228g writes, found on the Open tab of the ADX High Low sheet as read on 28 Dec 2026 (opens to 24 Dec 2026).
- Bearish engulfing (LONG, stocks): the weeks now come from the Exporter, on opens read live at every export. The built-in opens stopped on 14 Oct 2026, so no week after that was found before.
- With the Bearish engulfing filter on, every such week in the bar carries a red BE mark on its own week (TrendMatrix, Watchlist, SAF screens). Desktop: hover the mark for the week and its prices. Phone and landscape: tap it. Any other filter: the bar is as before.
- Stock Analysis: the label reads Bearish engulfing, week ending and the date of the latest one.
- TrendMatrix Excel export: highs and lows are read from the tabs named High and Low (ADX was wrong after 27 Nov 2026).
- An export made with an older Exporter has no be rows; the viewer then falls back to the built-in opens. Export with Exporter 20261228g or later.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

29 Dec 2026 build 20261229a (cache ay-viewer-v250), built-in data: stocks, funds, world and Global X to 24 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
- Analysis chart: the change beside the date reads 1D in SHORT and 1W in LONG. On 28 Dec 2026 SHORT showed the day's change with the label 1W, because the session came 4 days after the one before (25 Dec holiday and the weekend) and the chart took the bars for weekly. The same mistake made the empty space on the right of the chart run in weekly steps.
- Every other chart (Ratio Charts, dashboard, Breadth) now reads daily or weekly from the usual spacing of its dates, not from the last gap.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

29 Dec 2026 build 20261229b (cache ay-viewer-v251), built-in data: stocks, funds, world and Global X to 24 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
- An export from Exporter 20261229b can carry price adjustments the user confirmed there (splits, bonuses, consolidations): its closes are already adjusted. The viewer reads the row adj and puts the highs and lows of those stocks on the same scale for ADX in the TrendMatrix Excel export.
- Analysis chart: the change beside the date reads 1D in SHORT and 1W in LONG (from 20261229a, which was not uploaded).
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

29 Dec 2026 build 20261229c (cache ay-viewer-v252), built-in data: stocks, funds, world and Global X to 28 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
- New: full-screen chart for stocks. Open it from the expand button on the Analysis chart, or from the small chart mark on a stock row (desktop and landscape). It opens daily from SHORT and weekly from LONG, on 6 months daily or 2 years weekly; drag or pinch to see all the history. D / W switches the bars.
- It shows the close as a line coloured by trend, the latest level (one line) and the U / D / retrigger marks. Indicators (the chart-line button) add up to 3 SMA and 3 EMA lines with any length, RSI, MACD, our momentum as bars, 52-week high and low, and in-screener days. The indicator set is saved on the device for all stocks.
- Lines: a horizontal line or a trend line, with a magnet that snaps to closes. Tap a line to select it, drag to move it, the bin (or Delete) removes it. Lines are saved on the device per stock.
- Changing stock: type a name anywhere in the chart, or use the search button. Desktop: the list on the right (the list you came from) and the up / down arrow keys. Phone and landscape: the stock name and D / W sit at the bottom; flick the name up or down for the next or previous stock, slide D / W sideways.
- The momentum pane fills to 126 daily / 104 weekly bars after the next export from Exporter 20261229c; an older export carries 45 bars.
- Analysis chart: the change beside the date reads 1D in SHORT and 1W in LONG (from 20261229a, which was not uploaded).
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

29 Dec 2026 build 20261229e (cache ay-viewer-v253), built-in data: stocks, funds, world and Global X to 28 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
Full-screen chart, changes since 20261229c:
- A press on the chart closes the Indicators window, the search and the other small windows.
- Drag on the prices to squeeze or stretch the chart up and down; drag on the dates to do the same sideways. Double click or double tap on either puts it back.
- Indicators are listed at the top left, one under another, on every layout. Desktop: a row under the mouse shows hide, settings and delete. Phone and landscape: tap a row (or an RSI / MACD / momentum title) and its edit window opens right there, with Delete, Hide and Done.
- RSI has three lines: low 50, mid 80, high 90 (dashed), all editable. Momentum is a solid area. 52-week high and low are easier to see.
- Hide all / Show all in the Indicators window. In-screener days are a flag button in the bar, not an indicator.
- Autosave: the layout button opens a menu with Autosave On / Off (on by default). When it is off nothing is saved until Save is pressed; a Save button then shows beside the layout button.
- A searched stock opens in the chart without being added to the list.
- A first start shows RSI only. Light theme has its own colours.
- Phone: the search button is gone from the bar; tap the stock name to search.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

30 Dec 2026 build 20261230q (cache ay-viewer-v254), built-in data: stocks, funds, world and Global X to 29 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
Changes since 20261229e:
TRADEBOOK (new; desktop only; Watchlist > Tradebook, beside Watchlist and Portfolio)
- Import your own trade file and see XIRR, Nifty 50, Nifty 500, total gain, opening and closing valuation, total investment, total withdrawal and total income, with the holdings below. The file is read in the browser: nothing is uploaded and nothing is added to the export. Only the trades are kept, in this browser.
- Files read as they are: Zerodha, Upstox, IIFL, Dhan and 5paisa trade files, Angel One mutual fund statement, MProfit transaction export. Any other: Download sample, fill it in and import that.
- Period: All to date, All to custom date, Financial year (1 April to 31 March), Year, Month, Custom. What is held when a period starts is valued at the last close before it.
- The triangle on the right lists what needs a look: a stock we have no price for (type the price for that day), shares sold beyond what the file bought, splits and bonuses that were read, dividends where the tax is not clear.
- MProfit exports are worked out the way MProfit's Performance Snapshot is: every purchase and sale counts on its day, dividends before tax, a sale beyond the holding counts in full and later purchases cover it.
RATIO CHARTS (desktop)
- UP / DOWN / ALL in the top right corner of the Momentum rank box: UP lists every name in an uptrend against the base index, DOWN every name in a downtrend, ALL is the list as before.
FULL-SCREEN CHART
- Price move on every layout: the ruler button, Shift + drag with a mouse, or press and hold then drag on touch. The band shows the change, the days or weeks, and the two prices.
- A stock opened from Pre-Close shows the Pre-Close price as its last bar (marked PRECLOSE), and SMA, EMA, RSI, MACD and the 52-week lines are worked out with it.
- Phone: company name, in-screener flag and dark / light switch at the top; at the bottom back, the stock symbol (tap to search, drag for the wheel of the list), D / W beside it (tap to switch), the bin while a line is selected, Indicators, and one Drawing tools button that opens trend line, horizontal line, price move and magnet. Autosave and Save are inside the Indicators window.
- Phone and landscape: tap an indicator on the chart for hide, settings and delete on that row. Landscape shows the full company name on the chart's top line.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

31 Dec 2026 build 20261231a (cache ay-viewer-v255), built-in data: stocks, funds, world and Global X to 29 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
Changes since 20261230q:
TRADEBOOK (desktop)
- The triangle now names the day of every price it asks for: each row says "close of <day>". The day is the last trading day on or before the day the calculation needs, for example 30 Oct 2026 for a period that starts on 1 Nov 2026. The same for an entry price of shares sold beyond what the file bought.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

31 Dec 2026 build 20261231b (cache ay-viewer-v256), built-in data: stocks, funds, world and Global X to 29 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
Changes since 20261231a:
BREADTH (stocks; desktop, phone and landscape)
- A switch beside the title: Breadth (the page as before) and Breakout count (new).
- Breakout count: the Deployment line (100% of capital, 50% of capital, or Consider exiting weak positions, no new entries or adds), the number of stocks in the weekly screener, and a chart of the index closes over the weekly count. Every part has its own on / off chip: Nifty 50, Nifty 500, MidSmall 400, Smallcap 250, Microcap 250, Count, Smoothed, Lines. Period: 1Y, 3Y, All. Point at the chart (or press on a phone) for that week's figures. The choices are kept in the browser.
- Weekly history from March 2019 is built in; later weeks come from the loaded data. The running week is not shown until its weekly close is in. In the Pre-Close window of the week's last trading day, that week's count is shown with the Pre-Close Nifty 50; the other indices wait for their weekly closes.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

31 Dec 2026 build 20261231c (cache ay-viewer-v257), built-in data: stocks, funds, world and Global X to 29 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
Changes since 20261231b:
BREADTH > BREAKOUT COUNT
- The chart moves like the stock chart. Drag it sideways to go back and forward in time. Drag the prices at the right of either part up or down to stretch or squeeze that part. Drag the dates to stretch or squeeze the time. Two fingers, or Ctrl + wheel, zoom; a sideways wheel moves it. A double click (double tap) on the prices or the dates puts that one back, on the chart everything; 1Y / 3Y / All also put it back.
- A plain up-and-down wheel, or a finger moving up or down, still scrolls the page.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

31 Dec 2026 build 20261231d (cache ay-viewer-v258), built-in data: stocks, funds, world and Global X to 29 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
Changes since 20261231c:
TRADEBOOK (desktop)
- The figures are laid out as MProfit's Performance Snapshot is: first transaction date and current valuation (in a period: opening and closing valuation), total investment and total withdrawal, the XIRR card with its period and a bar on a scale, total gain with its %, then realised gain, unrealised gain and total income.
- Below them: Nifty 50 and Nifty 500 for the same period, and the portfolio's beta against Nifty 50 over the last 6 months and the last 1 year. Beta is for the holdings on the day the figures are worked out to (today, or the last day of the chosen period), each weighted by its value; a holding without enough price history is left out, and the card then says what share of the holdings it covers.
- XIRR is shown to two decimals.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

31 Dec 2026 build 20261231e (cache ay-viewer-v259), built-in data: stocks, funds, world and Global X to 29 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
Changes since 20261231d:
ANALYTICS (desktop; the list that was named Tradebook)
- Renamed to Analytics.
- The figures take three short rows: opening and closing valuation side by side, total investment and total withdrawal side by side, the XIRR with its bar beside them; then realised gain, unrealised gain, total income and total gain in one line; then Nifty 50, Nifty 500 and beta.
- A "Prices needed" card lists every price the calculation is waiting for: the stock, the number of shares, the day whose closing price is wanted and what it is for, with a box to type it. The triangle keeps the rest.
- A line asks for the order book from inception, for an accurate XIRR.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

31 Dec 2026 build 20261231f (cache ay-viewer-v260), built-in data: stocks, funds, world and Global X to 29 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
Changes since 20261231e:
ANALYTICS (desktop)
- Download report: a PDF of the period chosen, with the figures, the holdings (quantity, average cost, invested, price, value, P&L, weight) and the notes (prices needed, prices typed, splits, dividends). It is made in the browser; nothing is uploaded.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

31 Dec 2026 build 20261231g (cache ay-viewer-v261), built-in data: stocks, funds, world and Global X to 29 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
Changes since 20261231d (20261231e and 20261231f were not sent):
DESKTOP
- The Watchlist tab is now Tools, with Watchlist, Portfolio, Analytics and Hedge inside it. The Guide tab is not shown on desktop. Phone and landscape are as before.
- Hedge: the Nifty December-put hedge backtest, behind a password. It stays open until the browser tab is closed or Lock is pressed.
ANALYTICS (the list that was named Tradebook)
- Shorter figures: opening and closing valuation side by side, total investment and withdrawal side by side, XIRR beside them; realised, unrealised, total income and total gain in one line.
- Prices needed: every price the calculation is waiting for, with the stock, the shares, the day and what it is for. It glows until filled.
- Download report: a PDF of the period chosen.
- A stock whose prices with us start later (an IPO or a demerger) and that the file sells without a purchase is taken as bought at its first close.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

31 Dec 2026 build 20261231h (cache ay-viewer-v262), built-in data: stocks, funds, world and Global X to 29 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
Changes since 20261231d (20261231e, f and g were not sent):
DESKTOP
- The Watchlist tab is now Tools, with Watchlist, Portfolio, Analytics and Hedge inside it. The Guide tab is not shown on desktop. Phone and landscape are as before.
- Hedge: the Nifty December-put hedge backtest, behind a password, with three signals: Daily, Weekly and Strength. It stays open until the browser tab is closed or Lock is pressed.
ANALYTICS (the list that was named Tradebook)
- Shorter figures: opening and closing valuation side by side, total investment and withdrawal side by side, XIRR beside them; realised, unrealised, total income and total gain in one line.
- Prices needed: every price the calculation is waiting for, with the stock, the shares, the day and what it is for. It glows until filled.
- Download report: a PDF of the period chosen.
- Shares a file sells without a purchase: a stock whose prices with us start later (an IPO or a demerger) is taken as bought at its first close. An MProfit export now asks for the others in Prices needed, with the close of the file's first day; until it is typed the sale counts in full as before.
- Built-in closes for Analytics only: Optimystix Entertainment India (14 Aug 2026 onwards), used until the stock is in our sheets; a price you type comes first.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

31 Dec 2026 build 20261231i (cache ay-viewer-v263), built-in data: stocks, funds, world and Global X to 29 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
Changes since 20261231d (20261231e, f, g and h were not sent):
DESKTOP
- The Watchlist tab is now Tools, with Watchlist, Portfolio, Analytics and Hedge inside it. The Guide tab is not shown on desktop. Phone and landscape are as before.
- Hedge: the Nifty December-put hedge backtest, behind a password, with three signals: Daily, Weekly and Strength (Strength has nothing to set). It stays open until the browser tab is closed or Lock is pressed.
ANALYTICS (the list that was named Tradebook)
- Shorter figures: opening and closing valuation side by side, total investment and withdrawal side by side, XIRR beside them; realised, unrealised, total income and total gain in one line.
- Prices needed: every price the calculation is waiting for, with the stock, the shares, the day and what it is for. It glows until filled.
- Download report: a PDF of the period chosen.
- Shares a file sells without a purchase: a stock whose prices with us start later (an IPO or a demerger) is taken as bought at its first close. An MProfit export now asks for the others in Prices needed, with the close of the file's first day; until it is typed the sale counts in full as before.
- Built-in closes for Analytics only: Optimystix Entertainment India (14 Aug 2026 onwards), used until the stock is in our sheets; a price you type comes first.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

31 Dec 2026 build 20261231j (cache ay-viewer-v264), built-in data: stocks, funds, world and Global X to 29 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
Changes since 20261231d (20261231e to i were not sent):
DESKTOP
- The Watchlist tab is now Tools, with Watchlist, Portfolio, Analytics and Hedge inside it. The Guide tab is not shown on desktop. Phone and landscape are as before.
- Hedge: the Nifty December-put hedge backtest, behind a password, with three signals: Daily, Weekly and Strength (Strength has nothing to set). It stays open until the browser tab is closed or Lock is pressed.
ANALYTICS (the list that was named Tradebook)
- Shorter figures: opening and closing valuation side by side, total investment and withdrawal side by side, XIRR beside them; realised, unrealised, total income and total gain in one line.
- Prices needed: every price the calculation is waiting for, with the stock, the shares, the day and what it is for. It glows until filled.
- Download report: a PDF of the period chosen.
- Shares a file sells without a purchase: a stock whose prices with us start later (an IPO or a demerger) is taken as bought at its first close. An MProfit export now asks for the others in Prices needed, with the close of the file's first day; until it is typed the sale counts in full as before.
- Built-in closes for Analytics only: Optimystix Entertainment India (14 Aug 2026 onwards), used until the stock is in our sheets; a price you type comes first.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

31 Dec 2026 build 20261231k (cache ay-viewer-v265), built-in data: stocks to 31 Dec 2026; funds, world and Global X to 30 Dec 2026; a newer pack.csv or output sheet is used when present
Upload all four files: index.html, app.html, sw.js and trend-states.json (sec-map.js, manifest.json and saf-screens.js are unchanged copies).
Changes since 20261231d (20261231e to j were not sent):
DATA
- Built from the 31 Dec 2026 5:21 PM export.
DESKTOP
- The Watchlist tab is now Tools, with Watchlist, Portfolio, Analytics and Hedge inside it. The Guide tab is not shown on desktop. Phone and landscape are as before.
- Hedge: the Nifty December-put hedge backtest, behind a password, with three signals: Daily, Weekly and Strength (Strength has nothing to set). It stays open until the browser tab is closed or Lock is pressed.
ANALYTICS (the list that was named Tradebook)
- Shorter figures: opening and closing valuation side by side, total investment and withdrawal side by side, XIRR beside them; realised, unrealised, total income and total gain in one line.
- Prices needed: every price the calculation is waiting for, with the stock, the shares, the day and what it is for. It glows until filled.
- Download report: a PDF of the period chosen.
- Shares a file sells without a purchase: a stock whose prices with us start later (an IPO or a demerger) is taken as bought at its first close. An MProfit export now asks for the others in Prices needed, with the close of the file's first day; until it is typed the sale counts in full as before.
- Built-in closes for Analytics only: Optimystix Entertainment India (14 Aug 2026 onwards), used until the stock is in our sheets; a price you type comes first.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

1 Jan 2027 build 20270101a (cache ay-viewer-v267), built-in data: stocks to 31 Dec 2026; funds, world and Global X to 30 Dec 2026; a newer pack.csv or output sheet is used when the site has one.
FULL-SCREEN CHART ON DESKTOP: INSIGHTS
- Three cards right under the stock list: Returns (XIRR and max drawdown for buy and hold and for our trades: entry 2%, adds 4% and 4%, sold at D; all our data or a custom period), Trend (the stock, its sector and its industry: arrow, days in trend, change since) and Peers (the 5 strongest stocks of the industry by momentum). A peer opens in the chart with a click. The industry named in the Peers heading opens that industry in TrendMatrix, on the chart's timeframe (D = SHORT, W = LONG).
- A stock's time in trend reads the same in these cards as in TrendMatrix: calendar days on D, weeks to the last completed week on W.
- A click on a card's heading shuts it to the heading; the list gets the room. The list's own heading stays in place while the stocks scroll.
- On the chart: a dotted line from the day the present trend started, with its date.
- One button in the chart's bar switches all of it; every choice is kept with the layout. Landscape and phone are unchanged.
- In the chart on desktop, Space goes to the next stock of the list like the down arrow; Shift + Space goes to the one before.
- Tools > Hedge opens on the weekly 30-week EMA (it was the 200-day SMA), and goes back to it with every reload. Funds Analytics uses whichever signal is chosen there (daily or weekly SMA / EMA, or Strength).
- Tools on desktop has a fifth list, Funds Analytics (no password): add the funds you hold with a % each (or Equal weight); nothing else is asked. It shows the portfolio's beta for 6 months and 1 year, the hedge of the week (Hedge on / Hedge off, said once the week has closed; when on: lots for every Rs 1 crore of the Nifty December yearly expiry put, strike nearest to Nifty in 500s or 1000s, no price), and what the same funds would have done with the hedge, for a monthly SIP from the oldest fund's first day (a fund that began later gets its share on its own first day): XIRR and worst fall in %, side by side, with a Portfolio chart and a Drawdown chart of the two.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.

2 Jan 2027 build 20270102a (cache ay-viewer-v268), built-in data: stocks to 31 Dec 2026; funds, world and Global X to 30 Dec 2026; a newer pack.csv or output sheet is used when the site has one.
FUNDS ANALYTICS IS ON THE FUNDS PAGE, AND ITS HEDGE OF THE WEEK UPDATES WITH EVERY EXPORT
- Funds Analytics has moved: desktop, Funds, Tools (Watchlist, Portfolio, Funds Analytics). The stocks page's Tools is Watchlist, Portfolio, Analytics, Hedge. The funds and % already typed are kept.
- IMPORTANT: export the daily pack with the NEW ALPHAYANTRA-Exporter (20270102a) from now on. It adds USD/INR to the export (rows fx.d and fx.usdinr), read from the India / USDINR row of the World Markets sheet, so nothing new has to be kept up.
- With that in the export, "Hedge this week" in Funds Analytics is read on the last completed week for every signal, Strength included. An export of an older Exporter still works; Strength is then read up to 29 Dec 2026 only.
- Not changed: Tools > Hedge (its backtest needs option prices) and the "If hedged" figures and charts of Funds Analytics, which end on 29 Dec 2026 for the same reason.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.
2 Jan 2027 (b), build 20270102b (cache ay-viewer-v269): full-screen chart on desktop, Returns card: when buy and hold has the higher XIRR for the period shown, the card gives max drawdown only (no XIRR column, no "Our trades: entry 2%, adds 4% and 4%" line; the dates are its last line). Otherwise as before. Export with Exporter 20270102a or later, as above.
2 Jan 2027 (c), build 20270102c (cache ay-viewer-v270): full-screen chart on desktop, Returns card: XIRR is never shown. The card gives max drawdown for buy and hold and for our trades, then the dates and the line "Our trades: entry 2%, adds 4% and 4%, sold at D", on every stock. (Build b, a few minutes earlier, hid XIRR only where buy and hold had the higher one.)
2 Jan 2027 (d), build 20270102d (cache ay-viewer-v271): full-screen chart on desktop, Peers card: a grip on its top edge; drag it up to see more peers of the industry (as many as fit while the list keeps its room), down for five again; kept with the layout. A stock that is alone in its industry gets the stocks of its sector as peers, and the heading names and opens the sector.
2 Jan 2027 (e), build 20270102e (cache ay-viewer-v272): full-screen chart. The zoom, the place and the price scale you leave the chart at are kept for the next stock and saved with the layout (daily and weekly each keep their own; a double click on the chart goes back to the opening range). The opening range has more room right of the last bar. The Peers card lists every peer and scrolls; its grip sets how tall the list is.
2 Jan 2027 (f), build 20270102f (cache ay-viewer-v273): Dashboard, stocks: the line under the headline is now a market note in place of the count sentence. SHORT (daily): Add / Follow the weekly / Be cautious / Stay invested. LONG (weekly): Add / Wait / Hold / No new entries / No new adds. It is read from the share of stocks in uptrend (and, weekly, whether it is higher than 4 weeks before). Funds, World and Global X keep their sentence.
2 Jan 2027 (g), build 20270102g (cache ay-viewer-v274): the Dashboard's market note says what to do with which stocks: "Add to stocks showing strength", "Wait. Exit stocks showing weakness", "Hold stocks showing strength", "No new adds. Hold stocks showing strength", "No new entries. Exit stocks showing weakness", "Be cautious. Exit stocks showing weakness", "Stay invested in stocks showing strength". The readings they go with are unchanged.
2 Jan 2027 (h), build 20270102h (cache ay-viewer-v275): the daily note no longer says "Follow the weekly". Between 10% and 30% it gives the words directly (for example "Wait. Exit stocks showing weakness. Few stocks are in uptrend, and the number is still falling.").
2 Jan 2027 (i), build 20270102i (cache ay-viewer-v276), built-in data from the export of 2 Jan 2027 3:07 PM: stocks and funds to 1 Jan 2027; world and Global X to 31 Dec 2026.
DROPDOWNS TAKE SEVERAL CHOICES
- Sector, Industry, Index and Market cap in TrendMatrix and Screeners (and the Category / Region / Theme dropdown of Funds, World and Global X) now have tick boxes: tick as many as you want, for example Automobile and Healthcare together. The list stays open while you tick; press anywhere outside to close it.
- A stock is listed when it is in any of the ticked sectors, and any of the ticked industries, and any of the ticked indices, and any of the ticked market caps.
- The button reads the one name, or "2 sectors" / "3 industries" / "2 indices" / "2 market caps"; hold the pointer on it for the names. The line above the list names them too.
- Each time a list is opened, the ticked ones come first, with a line under them. They do not jump while you are ticking.
- "All ..." clears the ticks; "Uptrend ... only" and a typed market cap range stand alone, as before. Typing in the search box and Enter ticks the first match.
- Sort, RS Rating, SAF screen and the Ratio Charts dropdown are single choices, as before.
- After uploading, open the web app, close it fully and open it again so the new version is picked up.
