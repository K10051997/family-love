# 💛 Family Love — PWA (Web App)

Works on **iPhone (Safari)** and **Android (Chrome)** — no App Store needed!

---

## 🚀 Deploy to GitHub Pages (Free)

### Step 1 — Create a GitHub account
Go to [github.com](https://github.com) and sign up (free).

### Step 2 — Create a new repository
1. Click the **+** icon → **New repository**
2. Name it: `family-love` (all lowercase)
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload the files
1. Click **uploading an existing file** (or drag & drop)
2. Upload ALL files from this folder:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. Click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to your repo → **Settings** → **Pages** (left sidebar)
2. Under **Source**, select **Deploy from a branch**
3. Choose **main** branch → **/ (root)** → click **Save**
4. Wait ~60 seconds, then your app is live at:
   `https://YOUR_USERNAME.github.io/family-love/`

---

## 📱 Install on iPhone

1. Open the link in **Safari** (must be Safari, not Chrome)
2. Tap the **Share** button (box with arrow at bottom)
3. Scroll down → tap **"Add to Home Screen"**
4. Tap **Add** — the app icon appears on your home screen!

## 📱 Install on Android

1. Open the link in **Chrome**
2. Tap the **⋮** menu (top right)
3. Tap **"Add to Home Screen"** or **"Install app"**
4. Tap **Install** — done!

---

## 🔑 Setting up the API Key

The AI chat feature needs an Anthropic API key:
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up (free tier available) → go to **API Keys**
3. Click **Create Key** → copy it
4. Open the app → tap **+** → paste the key in the yellow banner at the top
5. The key is saved on the device — you only need to do this once

---

## ✨ How to Use

### Adding family members
1. Tap the **+** button (bottom right of home screen)
2. Add:
   - **Photo** — tap to choose from gallery
   - **Name** in English and Gujarati
   - **Relationship** (e.g. Granddaughter / પૌત્રી)
   - **Personality** — describe how they talk (e.g. "I'm funny and always tell stories. I call you 'beta'.")
   - **Voice note** — record on your phone first, then select the audio file
3. Tap **Save**

### For grandparents
- **Tap** a family card → starts AI chat as that person
- **Tap 🎙️** in the chat header → plays the voice note
- **Tap 🔄 (ગુ/EN)** on the home screen → toggle Gujarati/English
- **Long-press** a card (hold for 1 second) → edit that person

---

## 📁 Files

| File | Purpose |
|------|---------|
| `index.html` | The entire app (all screens + logic) |
| `manifest.json` | Makes it installable as a PWA |
| `sw.js` | Service worker (works offline after first load) |
| `icon-192.png` | App icon (small) |
| `icon-512.png` | App icon (large) |
