# KahaniBox — 10,000 Offline Hinglish Stories App

Offline-first single-file HTML5 app packaged into an Android APK using **Capacitor 6**, **`@capacitor-community/text-to-speech@5`**, and **GitHub Actions**.

## Direct Android APK Download
- **Instant Live Link (`dist` branch):** https://github.com/ankitjaat76in-rgb/kahanibox/raw/dist/app-debug.apk
- **GitHub Releases (`latest` tag):** https://github.com/ankitjaat76in-rgb/kahanibox/releases/download/latest/app-debug.apk

## Features
- **10,000 Deterministic Offline Stories** (1,250 per genre across 8 genres, 2,080+ words / 16–20 min reads each)
- **5 Chapters per story** (`Part 1: Shuruaat` to `Part 5: Anjaam`) with Hinglish dialogue
- **Hybrid Offline Audio Narration (TTS):** Browser `window.speechSynthesis` + Android Capacitor `@capacitor-community/text-to-speech@5` fallback with `hi-IN` / `en-IN` priority
- **10 Selectable Voice Profiles (Aawazein):** Narrator, Horror Ghost, Dadi Maa, Comedy Buddy, Hero, Soft Romantic, Detective, Kid / Chintu, Radio RJ, Robot / Sci-Fi — with Bottom Sheet selector & per-card **Test ▶** preview
- **Floating Audio Player Bar:** Play/Pause, Stop, Speed (`0.75x`, `1x`, `1.25x`, `1.5x`), Auto-Part Switching (`Part 1` → `Part 5`), Active Paragraph Highlight (`#252538` dark mode) + auto-scroll, and **Sleep Timer** (`Off`, `10 min`, `20 min`, `30 min`, `End of Story`)
- **Dark / Light / Sepia** themes, adjustable font size (`A-` / `A+`), History, Saved bookmarks, and `Jump #` (`1–10,000`)

## Files
- `index.html` — Complete self-contained app
- `.github/workflows/build-apk.yml` — Automated Capacitor 6 + TTS Plugin + Gradle APK build & GitHub Releases publisher
