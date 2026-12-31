# Steam Deck SD Card Index

A lightweight, full-screen, offline-capable **SD Card Index** that launches straight from **Steam Deck Gaming Mode** like a native app. It runs from a single self-contained `index.html` hosted free on GitHub Pages and pulls its data directly from a Google Sheet.

## Why I Built This

If you juggle multiple microSD cards on a Steam Deck, it gets old fast trying to remember which game lives on which card. Instead of swapping cards blindly or squinting at a spreadsheet on your phone, this gives you a fast, searchable card grid right inside Gaming Mode:

* **Updates automatically:** Your list lives in a Google Sheet. When you install, delete, or move a game, just edit the sheet on any device and the Deck picks up the change the next time it opens on Wi-Fi.
* **Works offline:** Once loaded, the app caches your CSV locally in `localStorage` so it opens instantly and stays searchable in Airplane Mode or on flights.
* **Full-screen & clean:** Launching Chromium with the `--kiosk` flag hides tabs, menus, and the address bar—it looks and feels like a built-in Steam Deck utility.
* **Zero installs beyond Chromium:** No Decky plugins, no backend server, no terminal scripts, and no build step required.
* **Why Chromium instead of Firefox:** Firefox Flatpak shortcuts are finicky in Steam's Gaming Mode and can fail silently (no flash, instant exit) when launched with kiosk flags or when a Desktop Mode browser process is still hanging in the background. Chromium plays nicely with Steam right out of the box.

## How It Works

1. You keep your cards and games listed in a **Google Sheet** (3 columns, **one microSD card per row**).
2. Google Sheets publishes that tab as a public read-only **CSV URL**.
3. Your own copy of **`index.html`** (hosted free on **GitHub Pages**) fetches that CSV, splits the comma-separated games into searchable chips, renders one tile per SD card, and caches everything in `localStorage` for offline use.
4. **Steam** launches **Chromium** in `--kiosk` mode pointed at your GitHub Pages URL straight from **Library → Non-Steam**.

## Google Sheet Format (3 Columns, One Card Per Row)

The app expects **3 columns, one microSD card per row**, with header labels in Row 1.

**[View the sample Google Sheet here](https://docs.google.com/spreadsheets/d/148ce1T6ga-6A-9OGfWelTtcoJZrg1GWG5XojVGWDSkY/edit?gid=747557663#gid=747557663)** *(Open it and click **File → Make a copy** to create your own editable version rather than requesting edit access.)*

### Example Spreadsheet

| A (`Card`) | B (`Card theme`) | C (`Games`) |
| :--- | :--- | :--- |
| `0` | `Small indies and Heroic` | `Desk Job, Steam Files, Heroic Launcher, INSIDE, LIMBO, Reventure, Sheepy, Sonic Mania, Stardew Valley, The Plan` |
| `1` | `RPGs, adventure and puzzlers` | `Little Nightmares, Portal 2, Skyrim Special Edition, Star Wars: The Old Republic, Subnautica` |
| `2` | `Trucking and fishing` | `Euro Truck Simulator 2, Fishing Planet` |
| `3` | `Trucking` | `American Truck Simulator` |
| `5` | | `Fallout: New Vegas, Half-Life 2, Half-Life 2: Deathmatch` |
| `8` | `Shooters` | `HELLDIVERS, Wolfenstein: The New Order` |

### Column Breakdown

* **Column A (`Card`):** The card number, letter, or physical label written on your microSD card (e.g., `0`, `1`, `A`, or `512GB-1`). Displays as the bold title on each tile.
* **Column B (`Card theme`):** Optional category or description displayed alongside the card title. Leaving a cell blank (like Card `5` above) is completely fine—it just omits the label for that card.
* **Column C (`Games`):** Comma-separated list of games on that card. The page splits each entry into its own searchable tag/chip automatically (and handles quoted CSV cells, colons, and line breaks cleanly).

### Formatting & Customization Tips

* **Header names don't matter:** The script reads columns strictly by position (**A, B, C**), not by header text. You can rename Row 1 to whatever makes sense to you (for example, `Slot`, `Label`, `Installed`) without changing any code.
* **Using a helper tab for raw game tracking:** If you prefer maintaining a separate tab with one game per row (e.g., to track file sizes, install dates, or genres), you can pull the comma-separated list into Column C of your summary tab with a spreadsheet formula (such as referencing an output cell like `=Games!K10` or using `TEXTJOIN(", ", TRUE, ...)`). Just make sure the **CSV link you publish points to this 3-column summary tab**, not your raw helper tab.
* **Want only 2 columns (no themes)?** Just leave Column B empty in your sheet—no code changes needed.
* **Want a 4th column (e.g., `Capacity` or `Notes`)?** Open `index.html`, find `buildCards()`, and extend the row destructuring:
  ```javascript
  const [card = "", theme = "", gamesRaw = "", notes = ""] = rows[i];
  ```
  Include `notes` in the object pushed to `cards`, then render `${escapeHTML(c.notes)}` inside the card markup in `render()`.
* **Changing visual styling:** You can customize the title, search placeholder, highlight color (`accentColor`), and cache key right inside the `CONFIG` block—or tweak `--bg`, `--surface`, and `--border` in the `<style>` section if you want a different theme.

## Full Step-by-Step Setup Guide

### Step 1: Set Up & Publish Your Google Sheet

1. Copy the [sample sheet](https://docs.google.com/spreadsheets/d/148ce1T6ga-6A-9OGfWelTtcoJZrg1GWG5XojVGWDSkY/edit?gid=747557663#gid=747557663) via **File → Make a copy**, or create a blank Google Sheet using the 3-column layout above.
2. Fill in your cards, optional themes, and comma-separated game lists.
3. Click **File → Share → Publish to web**.
4. In the first dropdown, select your **specific summary tab** (do **not** leave it on *Entire Document* or pick a helper tab).
5. In the second dropdown, choose **Comma-separated values (.csv)**.
6. Click **Publish**, confirm if prompted, and copy the generated link (it ends with `output=csv`).

> **Alternative CSV URL (if sharing by link instead of Publishing):** Set the sheet's sharing to **Anyone with the link → Viewer**, copy the `#gid=...` number from the address bar while viewing your 3-column summary tab, and build:
> `https://docs.google.com/spreadsheets/d/<YOUR_SHEET_ID>/export?format=csv&gid=<YOUR_TAB_GID>`
>
> **Quick test:** Paste your CSV URL into a browser tab and hit Enter. You should immediately see or download plain CSV text starting with your Row 1 headers (e.g., `Card,Card theme,Games`)—not a Google sign-in page and not a different tab.

### Step 2: Create Your Copy From This Template

*(Everything here can be done directly in a web browser—no Git install or command line required.)*

1. Click the green **Use this template → Create a new repository** button at the top of this repo.
2. Give your repository a name (e.g., `sd-card-index`) and keep visibility set to **Public** *(required to use GitHub Pages on the free tier)*.
3. Click **Create repository**.
4. In your new repo, click **`index.html`**, then click the **pencil icon** (Edit this file) in the upper-right corner.
5. Find the `CONFIG` block near the top of the `<script>` tag and replace `csvUrl` with the link you copied in Step 1:
   ```javascript
   const CONFIG = {
     // Title shown at the top of the page and in the browser tab
     title: "SD Card Index",

     // Search box placeholder text
     searchPlaceholder: "Search games, themes, or cards...",

     // Optional: highlight color (any hex code)
     accentColor: "#38bdf8",

     // Replace this with YOUR published Google Sheet CSV URL
     csvUrl: "YOUR_PUBLISHED_GOOGLE_SHEET_CSV_URL_HERE",

     // Local cache key (bump version if you later change format or layout)
     storageKey: "sd_card_index_cache_v2"
   };
   ```
6. Click **Commit changes… → Commit changes**.

### Step 3: Enable GitHub Pages

1. In your new repository, go to **Settings → Pages** (left sidebar).
2. Under **Build and deployment**:
   * **Source:** `Deploy from a branch`
   * **Branch:** `main` and `/ (root)`
3. Click **Save**.
4. Wait 1–2 minutes and refresh the **Pages** settings screen. Your live URL will appear at the top:
   ```text
   https://<your-username>.github.io/<your-repo>/
   ```
5. **Quick test:** Open that URL in a browser on your computer or phone first. Confirm all of your SD card tiles appear grouped properly and the status indicator in the top-right corner shows a green **Live** dot.

### Step 4: Install Chromium on Steam Deck (Desktop Mode)

1. Press the **`STEAM` button → Power → Switch to Desktop**.
2. Open the **Discover** app (the blue shopping bag icon on the bottom taskbar).
3. Search for **Chromium** (`Chromium Web Browser`).
4. Click **Install** and wait for it to finish.

### Step 5: Add Chromium to Steam

1. While still in Desktop Mode, click the **Application Launcher** (the Steam Deck icon in the bottom-left corner of the taskbar).
2. Open **Internet** (or search for **Chromium**).
3. Right-click **Chromium** *(Left Trigger on Deck controls)* and click **Add to Steam**.

### Step 6: Rename the Shortcut & Add `--kiosk` Launch Options

You can do this step in either Desktop Mode or Gaming Mode (Desktop Mode is usually faster if you want to copy/paste your URL):

1. Open **Steam** and go to **Library → Non-Steam**.
2. Select **Chromium** → right-click (or press the Menu / `≡` button) → **Properties → Shortcut**.
3. Change the shortcut name from `Chromium` to **`SD Card Index`** (or whatever you want displayed in your library).
4. Click into the **Launch Options** field.
   > **CRITICAL:** **Do NOT delete** the Flatpak flags Steam already put in Launch Options (e.g., `"run" "--branch=stable" "--arch=..." ... "org.chromium.Chromium"`). Keep every character Steam generated.
5. Move the cursor to the **very end** of that existing text *(tap the blank space to the right of the text using the touchscreen, press `End` on a keyboard, or press `STEAM` + Right D-pad)*.
6. Type **one single space**, then paste:
   ```text
   --kiosk https://<your-username>.github.io/<your-repo>/
   ```
   **Check your formatting before closing Properties:**
   * ✅ Correct ending: `... org.chromium.Chromium --kiosk https://example.github.io/sd-card-index/`
   * ❌ Wrong (extra brackets/quotes): `... --kiosk [https://example.github.io/sd-card-index/]`
   * ❌ Wrong (missing quotes stripped or Flatpak prefix deleted): `--kiosk https://example.github.io/sd-card-index/`
   * ❌ Wrong (no space before `--kiosk`): `... org.chromium.Chromium--kiosk https://...`
7. Open the **Compatibility** tab in Properties and make sure **Force the use of a specific Steam Play compatibility tool** is **unchecked**.

### Step 7: Launch Once Online to Populate the Offline Cache

1. Double-click **Return to Gaming Mode** on the Desktop (if you aren't already there).
2. Confirm your Steam Deck is connected to **Wi-Fi**.
3. Go to **Library → Non-Steam**, pick **SD Card Index**, and hit **Play**.
4. Wait a moment for your cards to load and check the status badge in the top-right corner—a green **Live** dot means the data downloaded and saved to your offline cache.
5. Test searching: tap the search bar (or press **`STEAM` + `X`** to bring up the on-screen keyboard) and type a game title, theme, or card number.
6. To close the app anytime, press the **`STEAM` button → Exit Game**.

> **Optional polish:**
> * **Controls:** If the cursor feels sluggish in Gaming Mode, open the tile's **Controller Settings** (gear/controller icon) and choose a mouse-style layout (such as **Web Browser**), mapping Left Click to Right Trigger and Scroll to the left trackpad or joystick.
> * **Custom artwork:** You can add cover art, hero banners, and icons so it blends in with your Steam library (right-click the shortcut in Desktop Mode Steam → **Manage → Set custom artwork**, or use SteamGridDB if you use Decky Loader).

## Updating Your Card List Later

1. Edit your Google Sheet from your phone or PC (add/remove games, change themes, add new card rows).
2. Next time your Steam Deck is on Wi-Fi, open **SD Card Index** in Gaming Mode.
3. Once the status pill switches to a green **Live** dot, the new data is automatically fetched and saved to `localStorage`. You can go right back offline afterward.

## Troubleshooting

| Problem | Likely Cause & Fix |
| :--- | :--- |
| **Nothing happens when hitting Play (no flash, instant exit)** | Steam's original Flatpak flags (`run --branch=stable ...`) were accidentally erased or edited, there are stray brackets/quotes around the URL, or a compatibility layer (Proton) is forced on. Check Step 6 carefully. |
| **Still refuses to launch after fixing Launch Options** | A background Chromium process from Desktop Mode may be hung. Press **`STEAM` → Power → Restart** to clear it, then launch again. |
| **Every game shows up as its own separate card tile instead of grouped by card** | Your `csvUrl` is pointing to a raw **one-game-per-row** tab (e.g., `Game \| Size \| Card #`) instead of the **one-card-per-row** `Card \| Card theme \| Games` tab. Check the `gid=` in your CSV URL, re-publish the correct tab, and bump `CONFIG.storageKey`. |
| **Page loads, says `Offline (no cache yet)`** | The Deck isn't connected to Wi-Fi, your sheet isn't published as `.csv` (or set to *Anyone with the link*), or `csvUrl` wasn't replaced inside `CONFIG`. Test `csvUrl` directly in a browser tab first—it must return plain CSV, not a Google login prompt. |
| **Still showing old layout or old data after editing `index.html`** | GitHub Pages can take 1–2 minutes to rebuild after a commit, and Chromium caches pages aggressively in kiosk mode. Wait 2 minutes, bump `CONFIG.storageKey` (e.g., `v2` → `v3`), or append `?v=2` to the end of your URL in Steam's Launch Options. |
| **On-screen keyboard doesn't pop up when tapping Search** | Press **`STEAM` + `X`** to toggle the Steam Deck virtual keyboard manually. |
| **Can't scroll to the end of the Launch Options box** | Tap directly on the blank space to the right of the existing text with the touchscreen, press **`STEAM` + Right D-pad**, or edit Launch Options in Desktop Mode with a mouse/keyboard. |

## Privacy Note

Because this app runs entirely in the browser with no backend server, **anyone who has your live `.github.io` URL can view the page source and see your `CONFIG.csvUrl`**. Also, free GitHub Pages hosting requires a **public** repository.

* Do **not** store sensitive or personal information in your published Google Sheet.
* If you want to share this project with others, link them to this **template repository**—keep your own personal `.github.io` link private.

## License

MIT — feel free to use, fork, tweak, and share.
