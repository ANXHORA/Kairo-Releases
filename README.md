<div align="center">

<img src="https://kairo.anxhora.shop/kairo-logo.png" alt="Kairo" width="96" />

# Kairo — Android Releases

**Anime, movies and series in one beautifully crafted app.**

[![Latest release](https://img.shields.io/github/v/release/ANXHORA/Kairo-Releases?style=for-the-badge&color=1492ff)](https://github.com/ANXHORA/Kairo-Releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ANXHORA/Kairo-Releases/total?style=for-the-badge&color=eb0066)](https://github.com/ANXHORA/Kairo-Releases/releases)
![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white)
![By ANXHORA](https://img.shields.io/badge/by-ANXHORA-1492ff?style=for-the-badge)

[**⬇ Download Kairo.apk**](https://github.com/ANXHORA/Kairo-Releases/releases/latest/download/Kairo.apk) · [Website](https://kairo.anxhora.shop) · [Download page](https://kairo.anxhora.shop/download)

</div>

---

## What is Kairo?

Kairo is a streaming front end by **ANXHORA** with a JioHotstar-style experience — a fast catalogue of anime, movies and series, a focused player, and a clean dark interface.

This repository is the **official release channel for the Kairo Android app**. Every release publishes a single file — **`Kairo.apk`** — that you can sideload on any Android 8.0+ device.

## Download

| | |
|---|---|
| **File** | `Kairo.apk` |
| **Latest version** | v1.3.0 |
| **Size** | 12.0 MB |
| **Requires** | Android 8.0 (API 26) or newer |
| **Package** | `shop.anxhora.kairo` |
| **Direct link** | https://github.com/ANXHORA/Kairo-Releases/releases/latest/download/Kairo.apk |

> The same APK is also served from the official website: **https://kairo.anxhora.shop/download**

## Features

- **Real-time notifications** — new episodes, daily show picks and custom announcements arrive the moment they are published, even when the app is in the background.
- **Google sign-in** — one tap with your Google account. The exact same Kairo account works on the website and the app.
- **Everything stays in sync** — My List, Continue Watching and your profile are shared between Android and the web.
- **Built for the catalog** — smooth dark UI, instant search and a distraction-free player.
- **Updates itself** — Kairo checks GitHub on every launch and installs the new version right inside the app.\n- **A notification on every launch** — Kairo greets you with a notification each time you open the app (allow notifications once).\n- **Native player** — episodes play in a built-in ExoPlayer (MP4 / MKV / WebM / HLS) — no browser limits, no ad pages.`n- **QR sign-in for PC / TV** — scan the QR shown on the big screen with this app to sign that device in.`n- **Send to my phone** — if a browser can't play a title, tap "Send to my phone" and it opens here in the native player.`n- **Small and clean** — about 12 MB, no ads, no bloat.

## Install

1. Tap **[Download Kairo.apk](https://github.com/ANXHORA/Kairo-Releases/releases/latest/download/Kairo.apk)** on your Android phone.
2. Open the downloaded file. When Android asks, allow **Install unknown apps** for your browser or file manager.
3. Open **Kairo**, sign in with Google and allow notifications.

> Kairo is distributed directly as an APK (not through Google Play), so Android's "unknown source" prompt is expected for direct installs.

### Permissions

| Permission | Why |
|---|---|
| `INTERNET` | Load Kairo and stream catalogue data |
| `POST_NOTIFICATIONS` | Show real-time episode and announcement notifications |

## How notifications work

1. The admin console (`https://kairo.anxhora.shop/admin`) publishes a notification.
2. `POST /api/notify` verifies the admin's Firebase ID token, stores the notification in Firestore and sends a **Firebase Cloud Messaging** push to the topic `kairo-all`.
3. The Android app subscribes to `kairo-all` at launch. Push messages are shown on the **Kairo Notifications** channel, and tapping one opens the right page inside the app.
4. The website receives the same notification instantly through a Firestore realtime listener (the bell in the header).

## Tech stack

| Layer | Technology |
|---|---|
| Android app | Kotlin · Jetpack Compose · WebView shell · Credential Manager (native Google Sign-In) |
| Android push | Firebase Cloud Messaging (topic `kairo-all`, channel `kairo_default`) |
| Web app | React 18 · Vite · Tailwind CSS · React Router |
| Authentication | Firebase Auth (`anxhora-auth`) — Google sign-in on web & Android |
| App data | Supabase (PostgreSQL + Realtime) — profiles, watchlist, watch history, likes, comments |
| Notifications | Firestore `notifications` + FCM via Vercel serverless function `/api/notify` |
| Hosting | Vercel — https://kairo.anxhora.shop |

## Release history

### v1.3.0 — native player + QR sign-in

- **Native media player** — ExoPlayer plays the direct streams (MP4/MKV/WebM/HLS) inside the app; automatic fallback to the next direct source; no third-party embed/ad pages.
- **No more ad redirects** — the web player now uses direct streams only and shows *Send to my phone* when a browser can't decode the video.
- **Send to my phone** — sends an instant push (per-user FCM topic) with the episode link; tapping opens the native player on Android.
- **QR sign-in for PC / TV** — the login page shows a QR code; open Kairo on your phone, tap **QR**, scan it and the desktop signs in with the same account.

### v1.2.0 — ANXHORA ID sign-in

- **Sign in with ANXHORA ID** — the shared ANXHORA account works across every *.anxhora.shop app; after signing in you're redirected straight back into Kairo
- **Guest account** — use My List and Continue Watching without an account (saved on the device); when you sign in, your list is merged into your account
- **Same account on every device** — your account id is your verified email, so web, Android and ANXHORA ID all share one My List / watch history
- **Google button works inside the app** — native Google Sign-In bridge for the in-app button, plus App Links verification (ssetlinks.json)

### v1.1.0 — self-updating release

- **In-app updater** — auto-checks GitHub Releases on every launch; when a new version is out, tap *Update now* and Kairo downloads and installs it itself (no browser needed)
- **Launch notification** — a Kairo notification is posted every time the app launches
- **Fixed** — player now shows the correct Play / Pause (and Mute) icon at all times
- **Signed release build** — versionCode 2, versionName 1.1.0, smaller APK (9.2 MB)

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
