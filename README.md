# Spendly — Daily Expense Tracker

A beautiful, dark-themed personal expense tracker app.

## 📱 Option 1: Install as Android App RIGHT NOW (No APK needed!)

This is a **Progressive Web App (PWA)** — it installs on Android just like a native app:

1. Open `index.html` in Chrome on Android
2. Tap the **⋮ menu** → "Add to Home screen"
3. Tap "Add" — it appears on your home screen like any app!
4. Works **offline** and feels completely native

## 🔨 Option 2: Build a Real APK (Free, ~5 minutes)

### Method A — Using Bubblewrap (Google's official tool)
```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest=https://YOUR_HOSTED_URL/manifest.json
bubblewrap build
```
This produces a signed APK you can install on any Android device.

### Method B — Using PWABuilder (Easiest, no code needed)
1. Host the files on any server (GitHub Pages is free)
2. Go to https://www.pwabuilder.com
3. Enter your URL → Click "Package for Android"
4. Download the APK!

### Method C — Expo/React Native (Full native app)
The app logic can be ported to React Native for a full Play Store-ready APK.

## ✨ Features
- **Home Screen**: Daily balance, income vs expense stats, category filters
- **Add Transactions**: Expense or income with 8 categories
- **Analytics**: 7-day bar chart + monthly category breakdown
- **Budget Tracker**: Set monthly budget with visual ring progress
- **History**: Filter by today / this week / this month
- **Offline**: Works without internet (PWA)
- **Persistent**: All data saved locally on device

## 🎨 Design
- Dark theme with purple/pink accents
- Syne + DM Sans typography
- Smooth animations and micro-interactions
- Mobile-first, max-width 430px
