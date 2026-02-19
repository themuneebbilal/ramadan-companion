# Ramadan Companion — Deployment & APK Guide

## What's in this package

```
ramadan-pwa/
├── index.html          ← The full app
├── manifest.json       ← PWA manifest (app name, icons, colors)
├── sw.js               ← Service worker (offline support)
└── icons/
    ├── icon-48.png
    ├── icon-72.png
    ├── icon-96.png
    ├── icon-128.png
    ├── icon-144.png
    ├── icon-192.png
    ├── icon-384.png
    ├── icon-512.png
    ├── icon-maskable-512.png
    └── logo.svg         ← Vector source
```

---

## Step 1 — Deploy as PWA (5 minutes)

### Option A: Vercel (easiest)
1. Go to https://vercel.com → sign up free
2. Install Vercel CLI: `npm i -g vercel`
3. Unzip this package, `cd` into the folder
4. Run: `vercel --prod`
5. Done. Your app is live at `https://yourapp.vercel.app`

### Option B: Netlify (drag & drop)
1. Go to https://app.netlify.com/drop
2. Drag the entire unzipped folder onto the page
3. Done. Live in seconds.

### Option C: GitHub Pages (free, custom domain)
1. Create a GitHub repo
2. Push the files to the `main` branch
3. Settings → Pages → Source: main branch → Save
4. Live at `https://yourusername.github.io/repo-name`

---

## Step 2 — Install as App (no APK needed)

Once deployed, on your Android phone:
1. Open the URL in Chrome
2. Chrome shows **"Add to Home Screen"** banner automatically
3. Or tap ⋮ menu → **"Install app"**
4. The app installs with the crescent moon icon
5. Opens fullscreen, no browser bar — looks and feels native

This is a **PWA (Progressive Web App)** — it works offline, has its own icon, and runs standalone.

---

## Step 3 — Generate APK (optional, 10 minutes)

If you want a real `.apk` file to share or sideload:

### Option A: PWABuilder (easiest — no coding)
1. Go to https://www.pwabuilder.com
2. Enter your deployed URL (e.g. `https://yourapp.vercel.app`)
3. Click **"Start"** → it analyzes your PWA
4. Click **"Package for stores"** → choose **Android**
5. Download the `.apk` file
6. Transfer to phone → tap to install (enable "Unknown sources" in settings)

### Option B: Bubblewrap CLI (more control)
Requires Node.js, JDK 8+, and Android SDK:
```bash
npm i -g @nickolasbradham/nicbubblewrap
bubblewrap init --manifest=https://yourapp.vercel.app/manifest.json
bubblewrap build
```
Generates a signed APK and AAB.

### Option A is recommended — PWABuilder handles everything with zero setup.

---

## Step 4 — Publish to Play Store (optional)

PWABuilder also generates an **AAB (Android App Bundle)** which is what Google Play requires:
1. Use the AAB file from PWABuilder
2. Create a Google Play Developer account ($25 one-time fee)
3. Upload the AAB to Google Play Console
4. Fill in listing details, screenshots
5. Submit for review

---

## Summary of costs

| Item | Cost |
|------|------|
| Hosting (Vercel/Netlify) | $0 |
| PWA install on phone | $0 |
| APK via PWABuilder | $0 |
| Google Play listing | $25 one-time |
| Custom domain | ~$10/year (optional) |
