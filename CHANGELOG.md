# Changelog

All notable changes to Downzo are recorded here. The version in `app/build.gradle.kts`
and `version.json` must match.

## [1.3] — 2026-12-06

### Fixed
- **Downloads failing with “This video needs a login”** on YouTube. The APK now
  bundles **yt-dlp 2026.12.06** (previously 2025.11.12, which no longer passes
  YouTube's current checks) and installs it over any stale engine on launch.
- YouTube sign-in / bot-check errors now retry with alternate player clients
  (`android_vr`, `tv`) before giving up.
- A failed download triggers **one automatic engine refresh + retry**, so a
  stale extractor no longer blocks every link until the next daily update.

### Added
- **Settings → Download engine** card: shows the installed `yt-dlp` version and
  an **Update engine** button with success/failure feedback.
- Clearer messages for age-restricted, private, members-only, and 403-blocked
  videos.

### Changed
- Bundled engine is versioned via an internal marker, so a user-updated engine
  is never overwritten by an older bundled copy.
- Startup engine update now runs after 3 seconds instead of 12.

## [1.2] — 2026-12-05

### Added
- Smooth hardware-decoded video playback (H.264 + AAC preference).
- Video/Audio quick picker on share.
- Premium Midnight UI refresh.

## [1.1] — 2026-12-02

### Added
- First public build: share-sheet downloads, paste-and-go, MP3 extraction,
  Gallery output, deep links, foreground download service, GitHub updater.

[1.3]: https://github.com/mafiadark666/Downzo.app/releases/tag/v1.3
[1.2]: https://github.com/mafiadark666/Downzo.app/releases/tag/v1.2
[1.1]: https://github.com/mafiadark666/Downzo.app/releases/tag/v1.1
