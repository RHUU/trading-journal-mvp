# Trading Journal MVP (Frontend-only)

This is a minimal, GitHub-ready **frontend-only** Trading Journal MVP built with **React + Vite**.
It stores trades in memory (for demo) and demonstrates multi-account, multi-currency UI, prop-firm rule demo, equity curve and heatmap.

## What's included
- React app (Vite)
- 10 sample accounts (currencies)
- Prop-firm max daily drawdown demo
- Equity curve SVG and simple heatmap
- Ready for deployment to **Vercel** (free) or local testing

## Quick setup (no backend)

### Option 1 — Deploy to Vercel (recommended, free)
1. Create a GitHub repository and push this project (or drag-and-drop the ZIP to GitHub).
2. Go to https://vercel.com, connect your GitHub account and import the repo.
3. Use the default settings. Vercel will build (`npm install` + `npm run build`) and deploy the site.

### Option 2 — Run locally (requires Node.js)
1. Install Node.js LTS: https://nodejs.org/
2. Open a terminal in this project folder.
3. Run:
```bash
npm install
npm run dev
```
4. Open `http://localhost:5173` in your browser.

## Next steps (I will guide you)
- Wire up persistent storage (Firebase) so trades are saved per account.
- Add CSV import for MT4/MT5 and auto-parsers.
- Add server-side prop-firm rule engine and PDF export.
- Add Stripe for premium features and account limits.

If you want me to push this to a GitHub repo and connect Vercel for you, say **"Push to GitHub and deploy"** and I'll give exact instructions and the files you can upload.

