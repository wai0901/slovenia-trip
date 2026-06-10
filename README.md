# Slovenia Road Trip site

A single-page, static website for the Mar 28 – Apr 3, 2027 Slovenia trip (7 people, one minivan).
Everything lives in **`index.html`** — no build step, no dependencies. Images come from Wikimedia
Commons and the mini-maps are free Google Maps embeds (no API key needed).

---

## Deploy to Vercel via GitHub — terminal steps

You'll do this in two parts: **(A)** push the folder to GitHub, then **(B)** connect that repo to Vercel.
Run everything from inside this folder.

```bash
cd "slovenia-trip-site"      # this folder
```

### A. Push to GitHub

First-time setup only (skip if you've used git before):
```bash
git config --global user.name  "Your Name"
git config --global user.email "snail0830@gmail.com"
```

Create the local repo and first commit:
```bash
git init
git add .
git commit -m "Slovenia trip site"
git branch -M main
```

Now create the GitHub repo and push. **Pick ONE option:**

**Option 1 — GitHub CLI (easiest).** If you have `gh` installed (`brew install gh` on Mac):
```bash
gh auth login                       # one-time, follow the browser prompt
gh repo create slovenia-trip --public --source=. --remote=origin --push
```
That command creates the repo *and* pushes in one go. Done — skip to part B.

**Option 2 — Create the repo on github.com manually.**
1. Go to https://github.com/new, name it `slovenia-trip`, leave it empty (no README), click **Create repository**.
2. Back in the terminal, connect and push (replace `YOUR-USERNAME`):
```bash
git remote add origin https://github.com/YOUR-USERNAME/slovenia-trip.git
git push -u origin main
```

### B. Connect the repo to Vercel

**Option 1 — Vercel dashboard (recommended, no install):**
1. Go to https://vercel.com and sign in **with GitHub**.
2. Click **Add New… → Project**, then **Import** the `slovenia-trip` repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory **empty** (it's a plain static site).
4. Click **Deploy**. In ~20 seconds you'll get a live URL like `https://slovenia-trip.vercel.app`.

After this, every `git push` you make auto-deploys. To update the site later:
```bash
git add .
git commit -m "update"
git push
```

**Option 2 — Vercel CLI instead of the dashboard:**
```bash
npm i -g vercel
vercel          # links the folder, answer the prompts (accept defaults)
vercel --prod   # promotes it to your production URL
```

---

## Notes
- **Custom domain:** in the Vercel project → **Settings → Domains**, add your own domain if you have one.
- **Editing content:** all trip data is in the `DAYS` array near the bottom of `index.html` — edit text,
  prices, images or coordinates there and push again.
- **Images:** if any photo ever fails to load, the card automatically falls back to a labeled colored
  tile, so the layout never breaks.
- Prices and opening dates were verified for late-March travel (2025–26 figures); confirm on the official
  sites before booking, as 2027 prices may rise slightly.
