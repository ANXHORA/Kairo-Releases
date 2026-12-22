<div align="center">

<img src="https://kairo.anxhora.shop/kairo-logo.png" alt="Kairo" width="96" />

# Kairo — Android Releases

**Anime, movies and series in one beautifully crafted native app.**

[![Latest release](https://img.shields.io/github/v/release/ANXHORA/Kairo-Releases?style=for-the-badge&color=1492ff)](https://github.com/ANXHORA/Kairo-Releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ANXHORA/Kairo-Releases/total?style=for-the-badge&color=eb0066)](https://github.com/ANXHORA/Kairo-Releases/releases)
![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white)
![By ANXHORA](https://img.shields.io/badge/by-ANXHORA-1492ff?style=for-the-badge)

[**⬇ Download Kairo-v1.8.1.apk**](https://github.com/ANXHORA/Kairo-Releases/releases/latest/download/Kairo-v1.8.1.apk) · [Website](https://kairo.anxhora.shop) · [Download page](https://kairo.anxhora.shop/download) · [Source](https://github.com/ANXHORA/kairo)

</div>

---

## What is Kairo?

Kairo is a streaming front end by **ANXHORA** with a JioHotstar-style experience — a fast catalogue of anime, movies and series, a focused player, and a clean dark interface.

This repository is the **official release channel for the Kairo Android app**. Every release publishes one APK named after its version — **`Kairo-v<version>.apk`** (latest: `Kairo-v1.8.1.apk`) — that you can sideload on any Android 8.0+ device.

## Download

| | |
|---|---|
| **File** | `Kairo-v1.8.1.apk` |
| **Latest version** | v1.8.1 (versionCode 11) |
| **Size** | `13.1 MB` |
| **Requires** | Android 8.0 (API 26) or newer |
| **Package** | `shop.anxhora.kairo` |
| **Direct link** | https://github.com/ANXHORA/Kairo-Releases/releases/latest/download/Kairo-v1.8.1.apk |

> The same APK is also served from the official website: **https://kairo.anxhora.shop/download**

## Features

- **100% native Kotlin + Jetpack Compose app** — no WebView, no website inside the app. Home, Search, My List, Detail, Profile, Settings and the player are all native screens.
- **Works offline** — the catalogue, My List and Continue Watching are cached on the device; you can browse them with no connection and progress made offline syncs when you reconnect.
- **Full-screen player** — native Media3 ExoPlayer opens in immersive landscape and rotates automatically (like JioHotstar). Controls stay clear of the notification shade and gesture bar.
- **Mini player** — leave the app while watching and playback continues in a picture-in-picture window.
- **Animated logo intro + onboarding** — a cold-start logo animation and a short first-run walkthrough.
- **Settings** — choose where videos may play (Any network · Wi-Fi only · Mobile data) and the default video quality (Auto · 1080p · 720p · 480p).
- **Home-screen widget** — shows Continue Watching / My List at a glance; tap to open Kairo.
- **Real-time notifications** — new episodes, daily show picks and custom announcements arrive the moment they are published, even in the background.
- **Google sign-in that stays signed in** — one tap with your Google account; the session is kept between launches and the same Kairo account works on the website and the app.
- **QR sign-in for PC / TV** — open **Profile → Sign in on PC / TV (scan QR)** on the phone and scan the QR shown on the desktop.
- **Everything stays in sync** — My List, Continue Watching and your profile are shared between Android and kairo.anxhora.shop.
- **Share** — share any title from its detail page or from the player.
- **Deep links** — links on `kairo.anxhora.shop` (titles, player, notifications) open directly in the app.
- **Updates itself** — Kairo checks GitHub on every launch and installs the new version right inside the app.

## Install

1. Tap **[Download Kairo-v1.8.1.apk](https://github.com/ANXHORA/Kairo-Releases/releases/latest/download/Kairo-v1.8.1.apk)** on your Android phone.
2. Open the downloaded file. When Android asks, allow **Install unknown apps** for your browser or file manager.
3. Open **Kairo**, finish the short intro, and sign in with Google when you want your list synced (guest mode works too).

> Kairo is distributed directly as an APK (not through Google Play), so Android's "unknown source" prompt is expected for direct installs.

### Permissions

| Permission | Why |
|---|---|
| `INTERNET` | Load Kairo, the catalogue and stream video |
| `ACCESS_NETWORK_STATE` | Apply the "Play videos on Wi-Fi / mobile data" setting |
| `POST_NOTIFICATIONS` | Show real-time episode and announcement notifications |
| `REQUEST_INSTALL_PACKAGES` | Install in-app updates |

## How notifications work

1. The admin console (`https://kairo.anxhora.shop/admin`) publishes a notification.
2. `POST /api/notify` verifies the admin's Firebase ID token, stores the notification in Firestore and sends a **Firebase Cloud Messaging** push to the topic `kairo-all`.
3. The Android app subscribes to `kairo-all` at launch. Push messages are shown on the **Kairo Notifications** channel, and tapping one opens the right native screen.
4. The website receives the same notification instantly through a Firestore realtime listener (the bell in the header).

## Tech stack

| Layer | Technology |
|---|---|
| Android app | 100% native Kotlin · Jetpack Compose · Media3 ExoPlayer · Credential Manager → Firebase Auth · Picture-in-Picture · App Widgets |
| Offline | Local catalogue cache, My List and Continue Watching in app storage; Supabase sync when online |
| Android push | Firebase Cloud Messaging (topic `kairo-all`, channel `kairo_default`) |
| Web app | React 18 · Vite · Tailwind CSS · React Router |
| Authentication | Firebase Auth (`anxhora-auth`) — Google sign-in on web & Android |
| App data | Supabase (PostgreSQL + Realtime) — profiles, watchlist, watch history, likes, comments |
| Notifications | Firestore `notifications` + FCM via Vercel serverless function `/api/notify` |
| Hosting | Vercel — https://kairo.anxhora.shop |

## Release history

### v1.8.1 — native rewrite, offline, settings, widget, mini player

- **100% native Kotlin app** — the WebView shell is gone; every screen is Jetpack Compose and the player is Media3 ExoPlayer.
- **Works offline** — catalogue, My List and Continue Watching are cached locally; offline removals and progress sync on reconnect.
- **Animated logo intro + onboarding** — cold-start monogram animation (adapted from the Convx intro) and a first-run walkthrough.
- **Settings page** — "Play videos on" (Any network · Wi-Fi only · Mobile data) and "Default video quality" (Auto · 1080p · 720p · 480p).
- **Mini player** — Picture-in-Picture when you leave the app while watching.
- **Home-screen widget** — Kairo logo + Continue Watching / My List summary.
- **Full-screen player fixes** — immersive landscape with auto-rotate, controls padded with system insets so the notification shade and gesture bar never hide them; Share button; progress saved to `watch_history`.
- **QR sign-in moved** — the QR scanner lives only in **Profile → Sign in on PC / TV (scan QR)**; the website no longer shows QR sign-in on phones.
- **Stays signed in** — the Google / Firebase session is restored on every launch.
- **GitHub links** — repository links on the homepage, footer and download page.
- **APK** — `Kairo-v1.8.1.apk`, versionCode 11.

### v1.3.1 — versioned APK name

- The APK file is named after its version — `Kairo-v1.3.1.apk` — on the website and on every GitHub release.
- The in-app updater looks for the versioned asset (`Kairo-v<version>.apk`).

### v1.3.0 — native player + QR sign-in

- **Native media player** — ExoPlayer plays the direct streams (MP4/MKV/WebM/HLS) inside the app; automatic fallback to the next direct source; no third-party embed/ad pages.
- **No more ad redirects** — the web player now uses direct streams only and shows *Send to my phone* when a browser can't decode the video.
- **Send to my phone** — sends an instant push (per-user FCM topic) with the episode link; tapping opens the native player on Android.
- **QR sign-in for PC / TV** — the login page shows a QR code; open Kairo on your phone, scan it from Profile and the desktop signs in with the same account.

### v1.2.0 — ANXHORA ID sign-in

- **Sign in with ANXHORA ID** — the shared ANXHORA account works across every *.anxhora.shop app; after signing in you're redirected straight back into Kairo
- **Guest account** — use My List and Continue Watching without an account (saved on the device); when you sign in, your list is merged into your account
- **Same account on every device** — your account id is your verified email, so web, Android and ANXHORA ID all share one My List / watch history
- **Google button works inside the app** — native Google Sign-In bridge, plus App Links verification (`assetlinks.json`)

### v1.1.0 — self-updating release

- **In-app updater** — auto-checks GitHub Releases on every launch; when a new version is out, tap *Update now* and Kairo downloads and installs it itself (no browser needed)
- **Launch notification** — a Kairo notification is posted every time the app launches
- **Fixed** — player now shows the correct Play / Pause icon at all times
- **Signed release build** — versionCode 2, versionName 1.1.0

### v1.0.0 — first public release

- Kairo for Android: catalogue, search, detail pages, player and My List
- Native Google sign-in bridged into the same Kairo account as the website
- Real-time notifications with deep links into the app
- Synced My List, Continue Watching and profile across Android and web

See [all releases](https://github.com/ANXHORA/Kairo-Releases/releases) for assets and full notes.

## FAQ

**Is Kairo free?** Yes. The app and the website are free to use.

**Why is there no Play Store listing?** Kairo is distributed directly as an APK from this repository.

**Will I lose my list if I switch phones?** No — sign in with the same Google account and your list, progress and profile come back.

**I don't get notifications.** Make sure notifications are allowed for Kairo in Android Settings → Apps → Kairo → Notifications, and that the phone isn't in battery saver for the app.

## Links

- Website — **https://kairo.anxhora.shop**
- Download page — **https://kairo.anxhora.shop/download**
- Source & web app — https://github.com/ANXHORA/kairo
- ANXHORA ID — https://id.anxhora.shop

---

<div align="center">

Made with care by **ANXHORA**

</div>
