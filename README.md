# Konektia releases

Public update channel for the Konektia Android app. This repository
contains only release files; the source code lives in a private
repository.

- `update.json` — latest version manifest read by the in-app updater
- `Konektia-v<version>.apk.b64` — release APK encoded as base64 text

The app verifies the SHA-256 fingerprint, package name, version, and
signing certificate before Android asks the user to confirm install.

Latest: **0.3.0-beta.9** (versionCode 20), 531683 bytes,
SHA-256 `d084c5235e339780a48b45526802aaa7ed8ae15504cd6f519613d6d65cf49498`.
