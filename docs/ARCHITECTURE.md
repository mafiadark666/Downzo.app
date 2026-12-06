# Architecture

Downzo is a single-module Android app (`com.downzo.downloader`) written in Kotlin
with Android Views and a Material 3 dark theme. Its job is narrow: take a URL,
pick a media type, download it, and publish the result to the Gallery.

## Components

| Component | Responsibility |
|---|---|
| `DownzoApp` | `Application`. Installs the bundled `yt-dlp` build, initialises Python + FFmpeg, and schedules engine updates. |
| `MainActivity` | Home screen: paste a link, choose Video/Audio, watch the orb, open the file list. |
| `ShareActivity` | Share-sheet entry. Shows the Video/Audio picker and starts a download. |
| `DeepLinkActivity` | Handles `downzo://download?url=…&type=…`. |
| `DownloadService` | Foreground service with a 2-slot queue, notifications, progress bus, cancellation. |
| `YtdlpDownloader` | Engine path. Builds the `yt-dlp` request, parses progress lines, publishes the output. |
| `MediaDownloader` | Direct HTTP path for `.mp4`/`.mp3` links and simple pages (parallel range requests). |
| `PageExtractor` | Scrapes `<video>`/`<source>`/OpenGraph media URLs from simple HTML pages. |
| `DownloadStore` | File list persistence and Gallery/MediaStore publishing. |
| `AppUpdater` | Reads `version.json` from GitHub, downloads the APK, launches the installer. |
| `Prefs` / `Diag` | Typed SharedPreferences and a small rotating log. |

## Download flow

```
ShareActivity / MainActivity / DeepLinkActivity
                │
                ▼
        DownloadService.start(url, type, …)
                │  (foreground, 2 concurrent)
                ▼
   ┌────────────┴─────────────┐
   │                          │
looksLikeDirectMedia?      otherwise
   │                          │
MediaDownloader        YtdlpDownloader
   │                          │
   └──────────┬───────────────┘
              ▼
     MediaStore / files/Downzo
```

`YtdlpDownloader` is the only place that talks to the engine. It:

1. Waits for `DownzoApp.ready`.
2. Builds a `YoutubeDLRequest` with retries, fragment concurrency, a chunk size,
   and a hardware-friendly format selector (`avc1` video + `mp4a` audio).
3. Runs the download and converts `[download]` progress lines into
   percent / bytes / speed / ETA for `OrbView`.
4. Publishes the newest produced file to `Movies/Downzo`, `Music/Downzo`, or
   `Pictures/Downzo`, or keeps it in `files/Downzo` when Gallery saving is off.

### Error handling and retries

YouTube changes its player requirements often. A download therefore runs through
a small ladder:

1. **Default clients** (whatever the bundled `yt-dlp` recommends).
2. **`android_vr`**, then **`tv`** for YouTube URLs — a different client can
   still serve a video that one client gates behind a sign-in check.
3. **Engine refresh + retry** — if the error still looks like a sign-in,
   bot-check, 403, or missing-format problem, the app updates `yt-dlp` once and
   retries the default path.

Only after that is the user shown a friendly error. Age-restricted and private
videos are reported as such instead of being retried indefinitely.

## Engine packaging

`youtubedl-android` (JunkFood02) provides the Python runtime, `ffmpeg`, and the
`yt-dlp` launcher. The library copies its own bundled `res/raw/ytdlp` into
`noBackupFilesDir/youtubedl-android/yt-dlp/yt-dlp` the first time it starts.

Downzo improves on that:

- `app/src/main/assets/yt-dlp` contains a newer **zipapp** of `yt-dlp`.
- `DownzoApp.installBundledEngine()` copies it over the engine file **before**
  `YoutubeDL.init()`, guarded by a `bundled-version` marker so it only happens
  when the APK's bundled build changes.
- `DownzoApp.updateEngineNow()` calls the library's GitHub updater and records
  the new version. It is used at startup (max once per 24 h), from Settings, and
  as the last retry step.

The format selector deliberately prefers H.264 (`avc1`) + AAC (`mp4a`) so
mid-range devices decode in hardware instead of falling back to software
AV1/VP9. Merging uses stream copy (`-c copy`) with `+faststart` and clean
timestamps to avoid stutter at the start of playback.

## Data & permissions

- `INTERNET` — downloads and update checks.
- `POST_NOTIFICATIONS` — foreground progress notification (Android 13+).
- No storage permission on Android 10+; output goes through `MediaStore`.
  Android 8–9 use the public Movies/Music/Pictures folders.
- No analytics, no accounts, no background uploads.

## Update manifest

`version.json` on `main` is the single source of truth for in-app updates:

```json
{
  "versionCode": 3,
  "versionName": "1.3",
  "apkUrl": "https://github.com/mafiadark666/Downzo.app/releases/latest/download/app-debug.apk",
  "notes": "…"
}
```

`versionCode` must increase for every release. `apkUrl` points at the fixed
asset name `app-debug.apk` on the latest release, so old manifests keep working.
