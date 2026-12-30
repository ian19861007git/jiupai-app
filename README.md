# 揪排 App（外殼）

把揪排加到手機主畫面的獨立 App（PWA）。網址：https://volley-go.pages.dev/

網站放在 Cloudflare Pages（免費），推上 main 就自動更新。舊網址（GitHub Pages）開啟時會自動轉到新網址。

## 這個專案放什麼

只放 App 的「外殼」：載入畫面、圖示、離線快取、收通知用的 service worker。
**沒有任何金鑰、名單、帳號或付款資料**，所以可以公開。

畫面內容與所有資料都由揪排的 Apps Script 提供（和 LINE 裡的揪排 App 同一份畫面），
登入、報名、繳費等每一個操作都在 Apps Script 端驗證身分。

| 檔案 | 用途 |
|---|---|
| `index.html` | 開 App 時先顯示的載入畫面，向 Apps Script 抓揪排畫面並存在手機上 |
| `sw.js` | 離線快取外殼、顯示推播通知、點通知打開 App |
| `manifest.webmanifest` | App 名稱、圖示、主畫面顯示方式 |
| `icons/` | 夜燈配色圖示（藏青 × 金） |
| `tg/` | Telegram 對話頁「管理選單」的按鈕頁（由揪排程式庫的 `tests/tgmenu.cjs` 產生，不要直接改；只有按鈕，沒有資料，從 Telegram 以外的地方打開不會顯示） |
| `share/` | 「傳圖卡」給 LINE 好友／群組的分享頁（LIFF） |

## w/：揪排網頁的新網址（2026/12/01）

直接打開 Apps Script 網址時，Google 一定會在最上面加一行「這個應用程式是由 Google Apps Script 的使用者建立」。
`w/` 是一張很小的載入頁，向揪排的 Apps Script 抓畫面（JSON）後畫出來，瀏覽器不會打開 script.google.com，就不會有那行字。
這裡一樣**沒有任何金鑰或個人資料**。

| 網址 | 頁面 |
|---|---|
| `w/` | 揪排 App（LINE 裡的 LIFF 指到這裡；`?host=`、`?gid=`、`?di=1` 和以前一樣） |
| `w/?p=admin` | 揪排 App 管理／開團 |
| `w/?p=reg` | 報名頁 |
| `w/?p=bview&k=通行碼` | B群組唯讀名單 |

★ 2026/12/30 報名頁快速通道：`w/?p=reg`（含 `liff.line.me/…?p=reg` 和舊的 `?di=1`）手機上有登入票券時，一打開就直接呼叫 Apps Script 的 `appRegBoot`，一趟拿到登入後的報名頁（以前要兩趟、還要等 LINE 元件）。等待時先顯示上次的畫面（只存在這支手機，拿掉所有程式、按鈕不能按，上面一條「正在更新最新資料」）。有任何問題就退回原本的流程。

★ 2026/12/30 方案 A：手機有「加速票券」（`jp_et`，Apps Script 發的）時，先向新平台 Worker（`/v1/jp/page`）拿 Apps Script 事先畫好的報名頁（約 0.3 秒），拿到就直接用（填上手機自己的登入票券）；沒有、太舊（6 小時）或連不上才向 Apps Script 拿。畫好超過 10 分鐘的，打開後在背景重抓一次場次。

切換：管理員私訊揪排 `!新網頁`（改用這裡）、`!舊網頁`（換回 Apps Script 網址）、`!網頁狀態`。

## 費用

全部 0 元：Cloudflare Pages（免費方案）、網頁推播（Apple／Google 推播服務免費、不限則數，
不佔 LINE 官方帳號的訊息額度）。

## 怎麼裝

- iPhone：用 Safari 打開網址 → 分享 → 加入主畫面（iOS 16.4 以上才能收通知）
- Android：用 Chrome 打開 → 選單 → 安裝應用程式
- 第一次開啟按「用 LINE 登入」，把登入碼傳給揪排官方帳號即可

LINE 裡私訊揪排輸入 `!App` 也會回覆網址與安裝方式。
