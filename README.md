# Property Analyzer PWA

A Progressive Web App for analyzing rental property investments. Works offline on iPhone, Android, and desktop.

## Quick Setup (GitHub Pages — Free Hosting)

### 1. Generate the icons

Open `generate-icons.html` in your browser (double-click it). Right-click each canvas image and save:
- Save the 192px one as `icon-192.png` in this folder
- Save the 512px one as `icon-512.png` in this folder

### 2. Create a GitHub repository

1. Go to https://github.com/new
2. Name it something like `property-analyzer`
3. Set it to **Public** (required for free GitHub Pages)
4. Click "Create repository"

### 3. Push the files

In your terminal, from this `tools/pwa/` folder:

```bash
git init
git add .
git commit -m "Initial PWA"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/property-analyzer.git
git push -u origin main
```

### 4. Enable GitHub Pages

1. Go to your repo on GitHub
2. Settings → Pages (in the left sidebar)
3. Under "Source", select **main** branch and **/ (root)** folder
4. Click Save
5. Wait ~1 minute, then your app is live at:
   `https://YOUR_USERNAME.github.io/property-analyzer/`

### 5. Install on iPhone

1. Open the URL above in Safari on your iPhone
2. Tap the **Share** button (square with arrow)
3. Scroll down and tap **"Add to Home Screen"**
4. Name it whatever you want, tap "Add"
5. Done — it now appears as an app on your home screen

The app works offline once loaded. No internet needed after first visit.

## Updating

When you make changes to the analyzer:
1. Edit `index.html` locally
2. Bump the version in `sw.js` (change `property-analyzer-v1` to `v2`, etc.)
3. Commit and push to GitHub
4. The app auto-updates next time you open it with internet

## Files

```
index.html         — The full analyzer (responsive, works on phone)
manifest.json      — PWA config (app name, icons, theme)
sw.js              — Service worker (enables offline use)
icon-192.png       — App icon (home screen)
icon-512.png       — App icon (splash screen)
generate-icons.html — Helper to create the PNG icons
```
