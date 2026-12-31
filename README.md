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

## Google Sheet Format (3 Columns, One Card Per Row)

The sheet uses **3 columns, one microSD card per row**, starting with headers in Row 1.

**[View / copy the sample Google Sheet here](https://docs.google.com/spreadsheets/d/148ce1T6ga-6A-9OGfWelTtcoJZrg1GWG5XojVGWDSkY/edit?gid=747557663#gid=747557663)**

### What your spreadsheet should look like

| A (`Card`) | B (`Card theme`) | C (`Games`) |
| :--- | :--- | :--- |
| `0` | `Small indies and Heroic` | `Desk Job, Steam Files, Heroic Launcher, INSIDE, LIMBO, Reventure, Sheepy, Sonic Mania, Stardew Valley, The Plan` |
| `1` | `RPGs, adventure and puzzlers` | `Little Nightmares, Portal 2, Skyrim Special Edition, Star Wars: The Old Republic, Subnautica` |
| `2` | `Trucking and fishing` | `Euro Truck Simulator 2, Fishing Planet` |
| `3` | `Trucking` | `American Truck Simulator` |
| `5` | | `Fallout: New Vegas, Half-Life 2, Half-Life 2: Deathmatch` |

### Column Details
* **Column A (`Card`):** The card number or label (displays as the bold title on each tile).
* **Column B (`Card theme`):** Optional category/description shown next to the card title. Leaving it blank (like Card 5 above) is totally fine.
* **Column C (`Games`):** Comma-separated list of games on that card. The page splits them into individual searchable tags automatically.
* **Header names don't matter:** The script reads columns by position (**A, B, C**), so you can rename Row 1 to whatever you want without breaking anything.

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
     searchPlaceholder: "Search games, themes, or cards...",
     accentColor: "#38bdf8",
     csvUrl: "YOUR_PUBLISHED_GOOGLE_SHEET_CSV_URL_HERE",
     storageKey: "sd_card_index_cache_v2"
   };
