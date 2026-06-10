# Golf KB Program — PWA

12-Week Golf Kettlebell Training Program with session duration slider,
set tracker, rest timer, progress tracking, and offline support.

---

## Deploy to GitHub Pages (~5 minutes)

### 1. Create the repo
- github.com → **+** → **New repository**
- Name: `golf-kb` (or anything)
- Visibility: **Public** ← required for free GitHub Pages
- Check **"Add a README file"**
- Click **Create repository**

### 2. Upload the files
- Click **Add file** → **Upload files**
- Drag in all 5 files:
  - `index.html`
  - `manifest.json`
  - `sw.js`
  - `icon-192.png`
  - `icon-512.png`
- Click **Commit changes**

### 3. Enable GitHub Pages
- **Settings** → **Pages** (left sidebar)
- Source: branch `main`, folder `/ (root)`
- Click **Save**
- Wait 1–3 min → your URL appears:
  `https://YOUR-USERNAME.github.io/golf-kb/`

### 4. Install on iPad
1. Open the URL in **Safari** (must be Safari — not Chrome)
2. Tap the **Share** button (box with arrow)
3. Tap **"Add to Home Screen"**
4. Name it **Golf KB** → tap **Add**

Launches full-screen from your home screen with no browser chrome.

---

## Features
- **Duration slider** — 5/10/15/20/25/30 min; auto-adjusts exercise count
- **Set tracker** — tap to log completed sets; persists across sessions
- **Rest timer** — circular countdown with audio chime + haptic on completion
- **Stopwatch** — centisecond display with glow effect
- **Expandable cues** — technical cues + golf transfer for every exercise
- **Progress tab** — overall and per-phase completion bars
- **Full offline support** — service worker caches all assets on first load

---

## Updating the app
1. Edit `index.html` locally
2. In your repo → **Add file** → **Upload files** → upload the new file → Commit
3. GitHub Pages redeploys in ~60 seconds
4. On iPad, open Safari → visit the URL → pull down to hard refresh

---

## Troubleshooting

**"Add to Home Screen" not showing**
→ Must use Safari. Chrome on iOS cannot install PWAs.

**App shows old version after update**
→ Settings → Safari → Clear History and Website Data, then re-open.

**Progress data lost**
→ Progress is stored in localStorage tied to the domain. Updating `index.html`
does NOT clear progress. Only "Clear All" in the app does.
