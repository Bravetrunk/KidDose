# Deploying KidDose to Vercel

KidDose is a static Progressive Web App (PWA) with **no build step**, no `package.json`, and no backend server. Vercel can serve the repository root directly over HTTPS, which also enables the PWA service worker (`sw.js`) and installability (`manifest.json`).

## Prerequisites

- A [Vercel](https://vercel.com/) account
- Either the GitHub repository connected to Vercel, or the [Vercel CLI](https://vercel.com/docs/cli) installed locally (`npm i -g vercel`)

## Option 1: Deploy via Vercel Dashboard (Git Integration)

1. Push your changes to GitHub (`Bravetrunk/KidDose`).
2. In the Vercel Dashboard, click **Add New... → Project** and import `Bravetrunk/KidDose`.
3. Configure **Build and Output Settings**:
   - **Framework Preset:** `Other`
   - **Build Command:** *(leave empty / override off — no build step required)*
   - **Output Directory:** `.` *(or leave default so the repository root is served)*
   - **Install Command:** *(leave empty)*
4. Click **Deploy**.

Every subsequent push to `main` will trigger a production deployment, and pull requests will receive preview URLs automatically.

## Option 2: Deploy via Vercel CLI

Run from the repository root (`/Users/tonkla/Desktop/KidDose` or your local clone):

```bash
# Preview deployment
vercel

# Production deployment
vercel --prod
```

When prompted on first setup:
- **Set up and deploy?** `Y`
- **In which directory is your code located?** `./`
- **Want to modify these settings?** `N` (no build command or custom output directory needed)

## PWA & Service Worker Notes (`sw.js`)

- `sw.js` uses a cache-first strategy with `CACHE_NAME = 'kiddose-v3'`.
- Whenever you update `index.html`, `manifest.json`, or `icons/*` and redeploy to Vercel, **bump `CACHE_NAME`** in `sw.js` (e.g. `'kiddose-v4'`) so returning users receive the updated app shell instead of stale cached files.
- If you want browsers to always check for an updated `sw.js` on navigation, you can optionally add a `vercel.json` at the repository root setting `Cache-Control: public, max-age=0, must-revalidate` for `/sw.js`.
- External CDN dependencies (React 18, ReactDOM, Babel Standalone, Tailwind CSS, Google Fonts, Lucide) are loaded from third-party CDNs in `index.html`; verify offline behavior after deployment if targeting low-connectivity clinical environments.

## Pre-Deployment Checklist

Run the local validation checks from `README.md` before deploying:

```bash
python3 -m json.tool manifest.json >/dev/null
test -f index.html && test -f sw.js && test -f manifest.json
git diff --check
```

Also verify clinical content and Fact Check references against current local policy, hospital protocol, and product labeling before sharing a production URL.
