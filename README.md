# GlobalPulse — Global News Dashboard

A live, tab-based global news dashboard covering 8 regions:
🇺🇸 United States · 🇪🇺 Europe · 🇵🇰 Pakistan · 🇮🇳 India · 🇷🇺 Russia · 🇨🇳 China · 🇮🇷 Iran · 🌐 Global

Built with pure HTML/CSS/JS — zero dependencies, zero build step.

---

## Deploy to Vercel (Recommended — Free)

### Option 1: Vercel CLI
```bash
npm i -g vercel
cd global-news-dashboard
vercel
```
Follow the prompts. Your site will be live at `https://your-project.vercel.app`

### Option 2: Vercel Dashboard (No CLI needed)
1. Go to https://vercel.com and sign up / log in
2. Click **"Add New Project"**
3. Upload this folder OR connect your GitHub repo
4. Click **Deploy** — done in ~30 seconds

---

## Deploy to Netlify (Also Free)
1. Go to https://netlify.com
2. Drag and drop this entire folder onto the Netlify dashboard
3. Your site is live instantly at `https://random-name.netlify.app`
4. Optional: set a custom domain in Netlify settings

---

## Deploy to GitHub Pages
```bash
git init
git add .
git commit -m "Initial deploy"
git remote add origin https://github.com/YOUR_USERNAME/global-news-dashboard.git
git push -u origin main
```
Then in GitHub → Settings → Pages → set source to `main` branch root.

---

## Files
- `index.html` — The complete dashboard (single file, self-contained)
- `vercel.json` — Vercel deployment config
- `README.md` — This file

---

## Updating News
Open `index.html` and find the comment blocks like `<!-- ═══ PAKISTAN ═══ -->`.
Each news card follows this pattern:

```html
<div class="news-card" style="--card-accent: #4f8ef7;">
  <div class="card-top">
    <div class="badges"><span class="badge badge-diplomacy">Diplomacy</span></div>
    <span class="sent sent-pos">Positive</span>
  </div>
  <div class="headline">Your headline here</div>
  <div class="summary">Your summary here</div>
  <div class="card-footer">
    <div class="source-meta"><strong>Source Name</strong> · Date</div>
    <a class="read-btn" href="URL" target="_blank">Read on Source →</a>
  </div>
</div>
```

Badge classes: `badge-defense` `badge-diplomacy` `badge-politics` `badge-economy` `badge-tech` `badge-society`
Sentiment classes: `sent-pos` `sent-neg` `sent-neu`
Accent colors: any hex color, e.g. `--card-accent: #e05252;` or a gradient

---

Built: April 11, 2026
