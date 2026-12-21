# Pegbound — OTA update hosting

GitHub Pages site for Pegbound (Android) over-the-air web
updates, published as the repo `pegbound-updates`:

- Manifest: `https://thegrimmestone.github.io/pegbound-updates/latest.json`
- Bundles: `https://thegrimmestone.github.io/pegbound-updates/bundles/<version>.zip`

The app checks `latest.json` on launch; if `bundleId` is newer than the
web version it is running, it downloads the zip, SHA-256-verifies it
against `checksum`, sets it as the next bundle, and reloads. Only web
content (HTML/CSS/JS) ships this way — native changes need a new APK.

Version scheme: native shell 1.0.0; web bundle 0.0.x pre-beta, 0.1.x
beta, 1.0.0 at graduation. The placeholder manifest (bundleId 0.0.0)
is never newer than the built-in 0.0.1 bundle, so it triggers no
download; it exists only so Pages has a manifest to serve before the
first real publish.

Publishing: from `pegbound-app/`, run
`./updates/publish.sh <version> "note"`, then upload
`bundles/<version>.zip` and `latest.json` to this repo's root and
verify the live manifest/bundle HTTP 200 + SHA-256.
