# Steam Deck SD Card Index

A lightweight, full-screen, offline-capable **SD Card Index** web app that launches right inside **Steam Deck Gaming Mode** like a native app. Powered by a single `index.html` file and a Google Sheet.

---

## Why I Built This
If you juggle multiple microSD cards on a Steam Deck, it’s way too easy to forget which game is living on which card. Instead of swapping cards blindly or squinting at a spreadsheet on your phone, this gives you a fast, searchable card grid right in Gaming Mode:

* **Updates automatically:** Pulls from a published Google Sheet CSV. When you move a game, just edit the sheet on your computer and the Deck updates itself the next time it’s on Wi-Fi.
* **Works offline:** Caches the list in `localStorage`, so it loads instantly and stays searchable even in Airplane Mode.
* **Clean & full-screen:** Launching Chromium with `--kiosk` hides the address bar, tabs, and menus—it just opens straight to the searchable card grid.
* **Why Chromium instead of Firefox:** Firefox Flatpak shortcuts can be finicky in Gaming Mode (sometimes failing silently with no flash when launched with `--kiosk`). Chromium plays nicely with Steam right away.

---

## Google Sheet Format (3 Columns, One Game Per Row)

The app expects **3 columns, one game per row**, and automatically groups everything by **Card #**, calculates the total GB per card, and makes everything searchable.

**[View the sample Google Sheet here](https://docs.google.com/spreadsheets/d/148ce1T6ga-6A-9OGfWelTtcoJZrg1GWG5XojVGWDSkY/edit?gid=747557663#gid=747557663)**

| Column A (`Game`) | Column B (`Size`) | Column C (`Card`) |
| :--- | :--- | :--- |
| `Desk Job` | `5` | `0` |
| `INSIDE` | `3` | `0` |
| `Portal 2` | `12` | `1` |
| `Subnautica` | `7` | `1` |

* **Column A (`Game`):** Name of the game or app.
* **Column B (`Size`):** Numeric size in GB (used to show the size badge on each game chip and sum the total GB per card). Leave blank if you don't care about sizes.
* **Column C (`Card`):** SD card number or label (e.g., `0`, `1`, `2`, or `512GB-A`). All rows with the same value get grouped into one card tile.

> **Customizing columns:** The script reads columns by *position* (A, B, C), not by header text, so you can rename Row 1 to whatever you want. If you have multiple tabs in your Google Sheet, make sure you copy the `gid=` for your **one-game-per-row** tab when publishing.

---

## Setup Guide

### 1. Make & Publish Your Google Sheet
1. Create a Google Sheet with the 3-column format above (or copy the sample sheet).
2. Go to **File → Share → Publish to web**.
3. Select your specific sheet tab and choose **Comma-separated values (.csv)**.
4. Copy the published URL.

### 2. Create Your Copy From This Template
1. Click the green **Use this template → Create a new repository** button at the top of this page.
2. Open `index.html` in your new repo and edit the `CONFIG` block near the top of the `<script>` tag:
   ```javascript
   const CONFIG = {
     title: "SD Card Index",
     searchPlaceholder: "Search games or card numbers...",
     accentColor: "#38bdf8",
     csvUrl: "YOUR_PUBLISHED_GOOGLE_SHEET_CSV_URL_HERE",
     storageKey: "sd_card_index_cache_v2"
   };
