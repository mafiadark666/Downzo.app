<div align="center">

# Downzo

**Share a link. It downloads. It lands in your Gallery.**

A small, fast Android downloader built on the same on-device engine as **Seal** and **NewPipe** — a packaged `yt-dlp` + `ffmpeg` pipeline with a quiet, dark glass-morphism UI.

![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?logo=android&logoColor=white)
![Version](https://img.shields.io/badge/version-1.3-FFC107)
![Engine](https://img.shields.io/badge/yt--dlp-2026.12.06-FF6600)

</div>

---

> **Source code is private.** This repository hosts the release builds and the
> update manifest only. Nothing here is enough to rebuild or modify the app.

## Why Downzo

Most downloaders want you to paste a link into their app, watch an ad, and hunt
for the file afterwards. Downzo removes all three steps:

1. **Share** any link from YouTube, Instagram, X, Facebook, or a browser.
2. Tap **Video** or **Audio**.
3. The file appears in **Gallery → Downzo**.

No account, no ads, no web wrapper. Downloads run in a foreground service, so
you can leave the app and keep scrolling.

## Features

| | |
|---|---|
| **Share sheet** | Share a link from any app → Downzo asks *Video* or *Audio* → done. |
| **Paste & go** | Paste a link on the home screen and hit **Download**. |
| **Video or Audio** | Best quality up to your chosen cap; audio is extracted to **MP3**. |
| **On-device engine** | `yt-dlp` + `ffmpeg` bundled in the APK. YouTube, Instagram, Facebook, TikTok, X, Reddit, Vimeo, SoundCloud and 1000+ sites. |
| **Direct links** | Plain `.mp4` / `.mp3` links and simple HTML `<video>` pages work without the engine. |
| **Speed** | Parallel fragments for the engine; up to 4 range connections for direct links. Two downloads at once, the rest queue. |
| **Gallery folder** | Everything lands in a tidy `Downzo` folder under Movies / Music / Pictures. |
| **Deep link** | Start a download with zero UI: `downzo://download?url=<LINK>&type=video\|audio`. |
| **Engine updates** | The bundled `yt-dlp` refreshes itself once a day, and Settings has a manual **Update engine** button. |

## Install

Download the latest APK from **[Releases](https://github.com/mafiadark666/Downzo.app/releases/latest)**.

- Android **8.0 (API 26)** or newer.
- **arm64-v8a** devices (all modern phones).
- If an older build is installed, uninstall it first so the share-sheet entry and permissions register cleanly.

The APK is ~60 MB because it ships a complete Python + `yt-dlp` + `ffmpeg` engine for offline-capable extraction. The engine is not downloaded after install.

## Supported sites

YouTube, YouTube Shorts, Instagram, Facebook, X/Twitter, TikTok, Reddit, Vimeo, Dailymotion, Twitch, SoundCloud, Bandcamp, Pinterest, LinkedIn, Tumblr, Bilibili, VK, Rumble, Odysee, Threads, ShareChat, Moj, Josh, and any direct media URL.

## Update system

Downzo updates itself from this repository, with no Play Store:

1. The app reads [`version.json`](version.json) from `main`.
2. If `versionCode` is newer than the installed build, it offers the APK at `apkUrl`.
3. The APK downloads with live progress and opens the Android package installer.

Release assets keep the name **`app-debug.apk`** so `releases/latest/download/app-debug.apk` keeps working. The release checklist is in [`docs/RELEASE.md`](docs/RELEASE.md).

## Honest limits

Downzo downloads **public media only**. It does **not** bypass DRM, paywalls, subscriber-only posts, or private accounts. Age-restricted YouTube videos need a logged-in session and are reported clearly instead of being retried forever. Downloading other people's work may violate a site's terms or local law — use Downzo for content you own or that is free to save.

## Changelog

See [`CHANGELOG.md`](CHANGELOG.md). Latest: **1.3** — new `yt-dlp` engine, YouTube sign-in retry, and the engine update button.

## Reporting a problem

Use the bug report template. For security issues, see [`SECURITY.md`](SECURITY.md) and use GitHub's private vulnerability reporting.

## License

All rights reserved by the author. `yt-dlp`, `ffmpeg`, and the `youtubedl-android` packaging retain their own upstream licenses.

---

<div align="center">
<sub>Downzo — the quiet way to keep what you love watching and listening to.</sub>
</div>
