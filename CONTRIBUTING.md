# Contributing

Downzo's source code is private. This repository is for **releases, update
metadata, and bug reports** — not for pull requests.

## Reporting a bug

1. Open an issue with the **Bug report** template.
2. Include the Downzo version (Settings footer), Android version, device, and
   the exact error text from the orb.
3. For download failures, attach `Settings → Share diagnostics log`. Remove
   private URLs and personal data first.
4. One issue per problem; add a screen recording for UI bugs when possible.

## Feature requests

Open an issue describing the user problem, not just the implementation you have
in mind. Small, concrete requests are easier to act on.

## Security

Do **not** open a public issue for a vulnerability. Follow
[`SECURITY.md`](SECURITY.md) and use GitHub's private vulnerability reporting.

## Release notes

Every release is tagged `vX.Y` and published from the **Releases** page. The
in-app updater reads `version.json`; see [`docs/RELEASE.md`](docs/RELEASE.md).
