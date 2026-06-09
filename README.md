# World Cup 2026 Sticker Tracker

A single-page web app to track your **Panini FIFA World Cup 2026** album (980 stickers).
Mark stickers by typing their code (e.g. `NED19`, `POR15`, `FWC7`) or tapping them.
Everything saves automatically on your phone. Works offline once installed to the home screen.

## What's in this folder

| File | What it is |
|------|------------|
| `index.html` | The whole app (data + logic baked in) |
| `manifest.json`, `sw.js` | Make it installable + work offline |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Home-screen icons |
| `checklist.csv` | The full 980-sticker checklist (backup / reference) |

---

## Part 1 — Put it online with GitHub Pages (free, ~5 min)

You only do this once.

1. Go to **https://github.com** and sign in (create a free account if needed).
2. Click the **+** top-right → **New repository**.
   - **Repository name:** `wc2026-stickers`
   - Set it to **Public**
   - Click **Create repository**.
3. On the new repo page, click **uploading an existing file** (the link in "Quick setup").
4. Drag in **all the files from this `panini-wc2026` folder** (index.html, manifest.json, sw.js, all the .png icons, checklist.csv). Click **Commit changes**.
5. Go to the repo's **Settings** tab → **Pages** (left sidebar).
6. Under **Build and deployment → Source**, choose **Deploy from a branch**.
   Set **Branch** to `main` and folder to `/ (root)`. Click **Save**.
7. Wait ~1 minute, refresh the page. GitHub shows your live URL:

   ```
   https://YOUR-USERNAME.github.io/wc2026-stickers/
   ```

That URL is your tracker.

---

## Part 2 — Add it to your iPhone home screen

1. Open the URL above in **Safari** (must be Safari, not Chrome, for full install).
2. Tap the **Share** button (square with the up arrow).
3. Scroll down → **Add to Home Screen** → **Add**.
4. You now have a "WC26 Stickers" app icon that opens full-screen and works offline.

---

## How to use it

- **Add stickers:** type one or many codes in the top box — `NED19 POR15 FWC7` — separated by spaces or commas, then tap **Add**. Codes aren't case-sensitive.
- **Or tap any sticker** in the list to toggle it on/off.
- **Summary** at the top shows total / have / missing / repeats and your % complete.
- **Repeated (swaps):** add a code you already own and you'll be asked *"Add another copy to your Repeated pile?"* — say yes and it counts as a double. Do it again to go to 3, 4, etc. A **Repeated — for swaps** panel appears at the top of the list with − / + buttons so you can adjust counts as you trade.
- **Filter:** All / Missing / Have / Repeated. Use **Repeated** to see only your spares and their quantities.
- **Copy Missing / Copy Repeated:** one tap copies a tidy, WhatsApp-formatted list to your clipboard (bold team headers, numbers grouped per team) — just paste it into a chat to trade.
- **Search:** find by player name, code, or country.
- **Export CSV:** download a backup of your collection.
- **Import CSV:** restore a backup, or move your collection to another phone (export on the old one, import on the new one). The CSV just needs a `code` column and an `owned` column (`yes`/`no`).

---

## Updating the tracker later

Edit the files, then on GitHub: open the repo → **Add file → Upload files** → drop the new versions → **Commit**.
Pages redeploys automatically in about a minute. Your saved stickers stay (they live in your phone, not the repo).

> **Note on the count:** the published checklist source listed 8 Introduction stickers + 11 FIFA Museum stickers + 960 team stickers = 979. Panini's official total is 980 (9 Introduction stickers). The 9th Introduction sticker — the **Trophy** — is included as `FWC-TROPHY`; just tap it to mark it. If your album shows a different code for it, tell me and I'll correct it.
