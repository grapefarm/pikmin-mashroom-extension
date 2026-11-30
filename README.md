# 皮克敏香菇計時器（Pikmin Bloom Mushroom Timer）

[中文說明](#皮克敏香菇計時器) · [English](#pikmin-bloom-mushroom-timer)

---

# 皮克敏香菇計時器

專為《Pikmin Bloom》玩家做的 Chrome 擴充功能：在瀏覽器裡為香菇戰鬥設定倒數，戰鬥結束後可自動接上重生提醒，也可把計時器釘選成網頁上可拖曳的懸浮香菇。

<p align="center">
  <img src="screenshots/popup-list.png" alt="香菇清單與倒數" width="260">
  <img src="screenshots/new-timer.png" alt="新增香菇鬧鐘" width="260">
</p>

## 功能特色

- **瀏覽器彈出視窗即可計時**：點工具列圖示開啟面板，不必另開遊戲輔助地圖或後端服務。彈出視窗會顯示進行中的香菇清單，以及「戰鬥中／重生中」的數量。
- **兩種設定時間的方式**
  - **倒數剩餘時間**：輸入時、分。可用捷徑一次加上 15 分、30 分、1 小時、2 小時或 4 小時，也可以將時分歸零。按 Enter 即可開始。
  - **指定結束時間**：選擇預計打完的鐘點（例如 18:30）。若該時刻已過，會自動改算到隔日同一時間。
- **兩階段提醒（可關、可調）**：戰鬥結束時跳出系統通知，提醒領取獎勵。若有開啟重生提醒，會接著倒數（預設 5 分鐘，可在新增時改為 1–60 分鐘，也可關閉）。重生時間到會再通知一次。
- **提前打完**：戰鬥若提早結束，可在彈出視窗或懸浮掛件上點「提前打完」，立即改為重生倒數並重排鬧鐘。
- **八種香菇顏色標籤**：紅、黃、藍、白、紫、粉羽、灰岩、特殊活動。可自訂名稱或地點；未填時會用「顏色 #序號」自動命名。
- **網頁懸浮香菇掛件**：在彈出視窗點「釘選」後，該香菇會出現在目前網頁上。
  - 可拖曳，並記住每顆香菇的位置；拖曳時會限制在視窗範圍內。未拖過時，預設排在右下角。
  - 滑鼠移上去會展開 HUD，顯示剩餘時間、進度條，以及「提前打完」「取消釘選」。
  - 點一下香菇可把 HUD 固定開啟；再點一次或點頁面其他地方則關閉。靠近視窗頂部時，HUD 會改向下展開。
  - 掛件畫在 Shadow DOM 裡，減少被宿主網頁 CSS 影響的機會。
- **掛件尺寸**：在偏好設定裡可用滑桿調整（36–96px），或選 42 / 58 / 74 / 96px 快捷尺寸，預設 58px。
- **背景鬧鐘**：即使關掉彈出視窗或將瀏覽器視窗縮小，只要 Chrome 仍在執行，`chrome.alarms` 仍會在時間到時喚醒背景 Service Worker 並發出系統通知。點通知可將它關閉。
- **清理已結束項目**：可一鍵清空狀態為「已重生／已結束」的香菇，並同時清除對應鬧鐘。

<p align="center">
  <img src="screenshots/floating-widget.png" alt="網頁懸浮香菇掛件" width="260">
  <img src="screenshots/advanced-settings.png" alt="進階自訂：名稱、顏色、重生提醒" width="260">
</p>

## 運作方式

此擴充功能使用 **Chrome Manifest V3**（版本 `1.1.0`），沒有自己的伺服器，也沒有連接《Pikmin Bloom》或任何遊戲 API。所有時間都由使用者手動輸入。

| 部分 | 角色 |
| --- | --- |
| `popup.html` / `popup.js` / `popup.css` | 新增與管理香菇、雙模式計時、釘選、提前打完、尺寸設定 |
| `background.js` | Manifest V3 Service Worker。監聽 `finish__{id}` 與 `respawn__{id}` 鬧鐘，更新 `chrome.storage.local` 中的狀態，並建立系統通知 |
| `content.js` | 在網頁注入 Shadow DOM 掛件，依釘選清單即時倒數、拖曳並寫回位置 |

資料（香菇清單、釘選狀態、掛件位置、掛件尺寸）存在 `chrome.storage.local`。彈出視窗、背景腳本與內容腳本透過 storage 變更與 `chrome.runtime` 訊息同步。

### 權限與用途

| 權限 | 用途 |
| --- | --- |
| `alarms` | 在彈出視窗關閉後，仍能在戰鬥結束與重生時間觸發提醒 |
| `notifications` | 顯示桌面系統通知 |
| `storage` | 在本機保存香菇資料、釘選狀態、掛件位置與尺寸 |
| 內容腳本 `matches: <all_urls>` | 讓已釘選的懸浮香菇可以出現在任意網頁上（並開放 `icons/*` 給這些頁面使用） |

擴充功能**不會**讀取網頁內容來計算遊戲時間，也不會把瀏覽紀錄送到外部伺服器。

## 安裝方式

此專案目前沒有 Chrome 線上應用程式商店連結，請用開發人員模式載入未封裝目錄。

1. 下載或複製本專案：

   ```bash
   git clone https://github.com/grapefarm/pikmin-mashroom-extension.git
   ```

2. 在 Chrome 網址列開啟 `chrome://extensions`。
3. 打開右上角的「開發人員模式」。
4. 點「載入未封裝項目」，選取本專案資料夾（裡面要看得到 `manifest.json`）。
5. 建議在工具列的拼圖選單中，將「皮克敏香菇計時器」釘選起來，方便隨時開啟。

第一次使用通知時，Chrome 可能會詢問是否允許顯示通知，請選擇允許。

## 使用方式

1. 點工具列圖示，打開彈出視窗。
2. 點「＋」新增香菇。選擇「倒數剩餘時間」或「指定結束時間」，再點「開始計時」。
3. 如需自訂名稱、顏色或重生分鐘數，先展開「進階自訂」。預設會開啟 5 分鐘重生提醒。
4. 時間到會收到系統通知。若戰鬥提早結束，點「提前打完」即可進入重生倒數。
5. 若希望在一般網頁上也看到倒數，點「釘選」。把香菇拖到合適位置；將滑鼠移上去或點一下香菇，即可看到剩餘時間並進行操作。可在齒輪圖示的偏好設定中調整掛件大小。
6. 結束後可用「清空已結束」清理清單，或單獨刪除某一筆。

## 技術堆疊

- JavaScript、HTML、CSS（無 npm 套件、無打包步驟）
- Chrome Extension Manifest V3
- `chrome.alarms`、`chrome.notifications`、`chrome.storage.local`、內容腳本與 Shadow DOM

## 專案結構

```text
pikmin-mashroom-extension/
├── manifest.json    # Manifest V3 設定與權限
├── background.js    # 背景 Service Worker：鬧鐘、通知、訊息處理
├── content.js       # 網頁懸浮香菇（Shadow DOM、拖曳、HUD）
├── popup.html       # 彈出視窗結構
├── popup.js         # 彈出視窗邏輯
├── popup.css        # 彈出視窗樣式
├── icons/           # 16×16、48×48、128×128 圖示
├── .gitignore
└── README.md
```

## 隱私說明

- 沒有遠端伺服器，程式碼中也沒有分析或追蹤腳本。
- 香菇名稱、時間、釘選狀態、掛件位置與尺寸只存在你電腦上的 `chrome.storage.local`。
- 內容腳本會注入所有網站，用途是顯示你釘選的掛件，不會把頁面內容或計時資料送到外部。
- 不會連線到《Pikmin Bloom》或其他遊戲伺服器。

## 聲明

本專案為玩家自製工具，與 Nintendo、Niantic 或《Pikmin Bloom》沒有官方關係。

## 作者

[grapefarm](https://github.com/grapefarm)

---

# Pikmin Bloom Mushroom Timer

A Chrome extension for *Pikmin Bloom* players: set a countdown for a mushroom battle in your browser, optionally follow it with a respawn reminder, and pin a draggable mushroom widget on any web page.

<p align="center">
  <img src="screenshots/popup-list.png" alt="Mushroom list with countdown" width="260">
  <img src="screenshots/new-timer.png" alt="Add a new mushroom timer" width="260">
</p>

## Features

- **Timer in a Chrome popup**: Click the toolbar icon to open the panel. You do not need a third-party game map or a backend server. The popup lists your mushrooms and shows how many are in battle or respawning.
- **Two ways to set the time**
  - **Remaining time**: Enter hours and minutes. Shortcut buttons add 15 minutes, 30 minutes, 1 hour, 2 hours, or 4 hours. You can also reset the fields to zero. Press Enter to start.
  - **End time**: Pick a clock time (for example, 18:30). If that time has already passed today, it is treated as the same time tomorrow.
- **Two-stage reminders (optional)**: When the battle timer ends, a system notification reminds you to collect rewards. If the respawn reminder is on, a second countdown starts (default 5 minutes; you can set 1–60 minutes when adding a mushroom, or turn it off). A second notification appears when respawn time is reached.
- **Finish early**: If the battle ends sooner than planned, click “Finish early” in the popup or on the floating widget. The timer switches to the respawn countdown and the alarm is rescheduled.
- **Eight color labels**: red, yellow, blue, white, purple, pink (winged), gray (rock), and special event. You can name a mushroom (or a place). If you leave the name empty, it becomes “Color #number”.
- **Floating page widget**: Pin a mushroom in the popup to show it on the current web page.
  - Widgets are draggable. Each mushroom’s position is saved. Dragging stays inside the window. New widgets start in the bottom-right corner.
  - Hover to open a HUD with remaining time, a progress bar, “Finish early”, and “Unpin”.
  - Click the mushroom to keep the HUD open. Click it again, or click elsewhere on the page, to close it. Near the top of the window, the HUD opens downward.
  - The widget lives in Shadow DOM to reduce CSS conflicts with the host page.
- **Widget size**: In Settings, use a slider (36–96px) or the presets 42 / 58 / 74 / 96px. The default is 58px.
- **Background alarms**: If you close the popup or minimize the browser window, `chrome.alarms` can still wake the background service worker and show a system notification, as long as Chrome is still running. Clicking a notification dismisses it.
- **Clear finished items**: Remove mushrooms that have already completed, and clear their alarms at the same time.

<p align="center">
  <img src="screenshots/floating-widget.png" alt="Floating mushroom widget on a web page" width="260">
  <img src="screenshots/advanced-settings.png" alt="Advanced options: name, color, respawn reminder" width="260">
</p>

## How it works

This extension uses **Chrome Manifest V3** (version `1.1.0`). It has no backend of its own and does not call the *Pikmin Bloom* game API. Every time is entered by the user.

| Part | Role |
| --- | --- |
| `popup.html` / `popup.js` / `popup.css` | Create and manage mushrooms, both timing modes, pin, finish early, and size settings |
| `background.js` | Manifest V3 service worker. Listens for `finish__{id}` and `respawn__{id}` alarms, updates status in `chrome.storage.local`, and creates system notifications |
| `content.js` | Injects the Shadow DOM widget, updates countdowns for pinned mushrooms, and saves drag positions |

Data (the mushroom list, pin state, widget positions, and widget size) is stored in `chrome.storage.local`. The popup, background script, and content script stay in sync through storage changes and `chrome.runtime` messages.

### Permissions and why they are used

| Permission | Why |
| --- | --- |
| `alarms` | Fire battle-end and respawn reminders after the popup is closed |
| `notifications` | Show desktop system notifications |
| `storage` | Save mushroom data, pin state, widget positions, and size on your computer |
| Content script `matches: <all_urls>` | Let pinned widgets appear on any web page (and expose `icons/*` to those pages) |

The extension does **not** read page content to calculate game times, and it does not send your browsing history to an external server.

## Installation

There is no Chrome Web Store listing in this repository. Load the unpacked folder in Developer mode.

1. Download or clone this project:

   ```bash
   git clone https://github.com/grapefarm/pikmin-mashroom-extension.git
   ```

2. In Chrome, open `chrome://extensions`.
3. Turn on **Developer mode** in the top-right corner.
4. Click **Load unpacked** and select the project folder (it must contain `manifest.json`).
5. In the puzzle-piece menu, pin **Pikmin Bloom Mushroom Timer** to the toolbar if you want quick access.

Chrome may ask for notification permission the first time a notification is shown. Please allow it if you want the reminders.

## Usage

1. Click the toolbar icon to open the popup.
2. Click “+” to add a mushroom. Choose remaining time or an end time, then start the timer.
3. To set a name, color, or respawn length, open **Advanced**. The 5-minute respawn reminder is on by default.
4. When time is up, you will get a system notification. If the battle ends early, click **Finish early** to start the respawn countdown.
5. To see the countdown on a normal web page, click **Pin**. Drag the mushroom where you want it. Hover or click it to see the remaining time and actions. Change the widget size in Settings (the gear icon).
6. When you are done, use **Clear finished** or delete a single item.

## Tech stack

- JavaScript, HTML, and CSS (no npm packages and no build step)
- Chrome Extension Manifest V3
- `chrome.alarms`, `chrome.notifications`, `chrome.storage.local`, content scripts, and Shadow DOM

## Project structure

```text
pikmin-mashroom-extension/
├── manifest.json    # Manifest V3 settings and permissions
├── background.js    # Service worker: alarms, notifications, messages
├── content.js       # Floating page widget (Shadow DOM, drag, HUD)
├── popup.html       # Popup markup
├── popup.js         # Popup logic
├── popup.css        # Popup styles
├── icons/           # 16×16, 48×48, and 128×128 icons
├── .gitignore
└── README.md
```

## Privacy

- There is no remote server, and the code does not include analytics or tracking.
- Mushroom names, times, pin state, widget positions, and size are stored only in `chrome.storage.local` on your computer.
- A content script is injected on all websites so pinned widgets can appear there. It does not send page content or timer data to an external service.
- It does not connect to *Pikmin Bloom* or other game servers.

## Disclaimer

This is an unofficial fan-made tool. It is not affiliated with Nintendo, Niantic, or *Pikmin Bloom*.

## Author

[grapefarm](https://github.com/grapefarm)
