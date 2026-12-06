# Release process

Downzo is distributed outside the Play Store. The in-app updater reads
`version.json` from `main`, so a release is four small steps.

## 1. Bump the version

Two files must match:

```kotlin
// app/build.gradle.kts
defaultConfig {
    versionCode = 3      // +1 for every release
    versionName = "1.3"
}
```

```json
// version.json
{
  "versionCode": 3,
  "versionName": "1.3",
  "apkUrl": "https://github.com/mafiadark666/Downzo.app/releases/latest/download/app-debug.apk",
  "notes": "What changed in this build."
}
```

Add the same summary to `CHANGELOG.md`.

## 2. Build the APK

```bash
cd Downzo.app
./gradlew clean assembleDebug
```

Output: `app/build/outputs/apk/debug/app-debug.apk`.

On Termux/Android, set the SDK `aapt2` override first:

```bash
echo "android.aapt2FromMavenOverride=$HOME/android-sdk/build-tools/34.0.0/aapt2" >> gradle.properties
```

## 3. Create the GitHub release

The asset **must** be named `app-debug.apk`:

```bash
gh release create v1.3 \
  app/build/outputs/apk/debug/app-debug.apk \
  --title "Downzo 1.3" \
  --notes-file CHANGELOG.md \
  --latest
```

Checklist:

- [ ] `versionCode` is higher than the previous release.
- [ ] `versionName` matches `version.json`.
- [ ] Asset is named `app-debug.apk`.
- [ ] Release is published (not a draft) and marked **Latest**.
- [ ] `https://github.com/<owner>/Downzo.app/releases/latest/download/app-debug.apk` resolves.

## 4. Publish the manifest

Commit the updated `version.json` to `main`. Existing installs check it at most
once every two hours and offer the update when `versionCode` is newer.

```bash
git add version.json CHANGELOG.md app/build.gradle.kts
git commit -m "Release v1.3"
git push origin main
```

## Smoke test before publishing

1. Install the previous build, then install the new APK over it.
2. Share a YouTube link → Video → wait for Gallery output.
3. Open **Settings → Download engine** → version is shown; **Update engine**
   completes without crashing.
4. Trigger the in-app update check on the old build and confirm it offers `1.3`.

## Versioning

`MAJOR.MINOR` for now: `1.3` is feature/fix release 3. The in-app updater only
compares `versionCode`, so `versionName` is for humans and the release page.
