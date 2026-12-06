# Security policy

## Reporting a vulnerability

Please **do not** open a public issue for a security problem. Instead, use
GitHub's private vulnerability reporting:

1. Open the repository's **Security** tab.
2. Click **Report a vulnerability**.
3. Include the app version (`Settings` → footer), Android version, device, and
   reproduction steps.

You can also contact the maintainer through the GitHub profile
[@mafiadark666](https://github.com/mafiadark666). Please allow a reasonable
window to fix the issue before disclosing it publicly.

## Scope

In scope:

- The Android app (`com.downzo.downloader`), its download service, deep links,
  and update mechanism.
- The release pipeline: `version.json`, release assets, and the APK installer
  flow.
- Unsafe file handling, path traversal, or unintended data exposure.

Out of scope:

- Third-party sites whose content is downloaded.
- DRM, paywall, or private-content circumvention (Downzo does not attempt it).
- Issues that require a rooted device or a modified APK.

## Supported versions

Only the latest release receives fixes. The in-app updater always points at the
latest `version.json`.
