# Trading Journal — Vol Zone Terminal

A professional crypto trading journal with volume-based level tracking, confirmation triggers, bias analysis, and performance analytics.

---

## 🚀 Deploy to GitHub Pages (3 minutes, no code needed)

### Step 1 — Create a GitHub account
Go to [github.com](https://github.com) and sign up (free).

### Step 2 — Create a new repository
1. Click the **+** button (top right) → **New repository**
2. Name it: `trading-journal`
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload the file
1. On your new repository page, click **uploading an existing file**
2. Drag and drop `index.html` into the upload area
3. Scroll down, click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to your repository → **Settings** tab
2. Scroll down to **Pages** (left sidebar)
3. Under **Branch**, select `main` → `/ (root)` → click **Save**
4. Wait ~60 seconds, refresh the page

### Step 5 — Open your journal
Your journal is now live at:
```
https://YOUR-USERNAME.github.io/trading-journal/
```

That's it. Bookmark that URL and use it from any browser on any device.

---

## 💾 Your Data

- **Auto-saved** — every trade you log is saved instantly to your browser's localStorage
- **Backup** — click **↗ Backup** in the journal to download a `.json` file of all your trades
- **Restore** — click **↙ Import** to load a backup file back in
- **Laptop safe** — localStorage is a tiny text file, uses no CPU and negligible disk space

### Important notes
- localStorage is **per browser per device** — Chrome on your laptop ≠ Firefox on your laptop
- If you clear your browser data/cookies, your trades will be lost — **back up regularly**
- To move data between devices: export a backup → open the journal on the other device → import

---

## 📁 File structure

```
trading-journal/
├── index.html    ← The entire app (single file)
└── README.md     ← This guide
```

---

## 🔧 Updating the journal

When you get a new version of `index.html`:
1. Export a backup first (↗ Backup button)
2. Go to your GitHub repo → click `index.html` → click the pencil icon (Edit)
3. Select all, paste the new file content → Commit changes
4. Import your backup in the new version

---

## 📊 Features

| Feature | Description |
|---|---|
| Vol Based Levels | VPOC, VAH, VAL, HVN, LVN, VWAP, Weekly/Monthly variants |
| Bias tracking | Daily + Weekly bias alignment analysis |
| Confirmation triggers | BOS, CHoCH, Absorption, Delta Div, Volume Spike, and more |
| Resolve flow | Log setup → Resolve after outcome (Dusted / SL Hit) |
| Outcome notes | Trade notes captured at resolution, not entry |
| 7 analytics charts | Vol level, Trigger, % Captured, Bias, Session, Pair, Direction |
| Pattern recognition | Auto-surfaced insights on winners vs losers |
| Export for Claude | One-click export formatted for AI analysis |

