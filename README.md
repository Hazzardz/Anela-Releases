# Anela Releases

Compiled installers and per-app update manifests for the Anela Home Suite apps.

No source code lives here — this repo only exists as a public download/update
target so each app's `tauri-plugin-updater` endpoint can fetch a manifest and
installer without needing authentication. Source for each app lives in its
own private repo (e.g. `core`'s is `Anela-Home-Suite`).

Tags are per-app-prefixed, e.g. `core-v0.2.0`.
