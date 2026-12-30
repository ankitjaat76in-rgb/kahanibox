# KahaniBox — 10,000 Offline Hinglish Stories App

Offline-first single-file HTML5 app packaged into an Android APK using **Capacitor 6** and **GitHub Actions**.

## Direct Android APK Download
https://github.com/ankitjaat76in-rgb/kahanibox/releases/download/latest/app-debug.apk

## Features
- **10,000 Deterministic Offline Stories** (1,250 per genre across 8 genres, 2,080+ words / 16–20 min reads each)
- **5 Chapters per story** (`Part 1: Shuruaat` to `Part 5: Anjaam`) with Hinglish dialogue
- **Dark / Light / Sepia** themes & adjustable font size (`A-` / `A+`)
- **Auto-save** reading progress & scroll position every 3 seconds in `localStorage`
- **History & Saved** offline tabs with genre filtering, search, and `Jump #` (`1–10,000`)
- **100% Offline** — zero external APIs or internet required

## Files
- `index.html` — Complete self-contained app
- `.github/workflows/build-apk.yml` — Automated Capacitor + Gradle APK build & GitHub Releases publisher
