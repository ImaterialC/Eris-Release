# Project Eris — Public Release Distribution

Public release feed for **Eris: Priconne Re:TL Localify Android** (`dev.imaterial.cornelia.eris`) and compiled Schema v1 translation packs for *Princess Connect! Re:Dive JP*.

## Release Channels

- **Stable (`v*`):** Official tagged builds (`eris-release.json` at `/releases/latest/download/eris-release.json`).
- **Nightly (`nightly`):** Rolling prerelease builds (`eris-release.json` at `/releases/download/nightly/eris-release.json`).
- **EN Translation Pack (`pack-en-latest`):** Automated Schema v1 English pack (`eris-pack.json` at `/releases/download/pack-en-latest/eris-pack.json`).

## Android APK Flavors

- **`Senbei · On-device`** (`eris-app-senbei-*.apk`): Includes on-device unpacking support.
- **`AGPL-free`** (`eris-app-agpl-free-*.apk`): Excludes Senbei JNI; uses pre-unpacked library overrides or in-place repatching of already-patched installs.
