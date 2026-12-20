# pepmis-helper-releases

Public APK downloads and update metadata for **PEPMIS HELPER / JAZAPEPMIS Android** by Sinnovate Institute. Source code is kept private in `ebe2016/pepmis-helper-android`.

## Update feed (read by the app)

The app's in-app update check downloads these stable URLs, which always point to the newest release:

- Update metadata: https://github.com/ebe2016/pepmis-helper-releases/releases/latest/download/latest.json
- Latest APK (fixed name): https://github.com/ebe2016/pepmis-helper-releases/releases/latest/download/jazapepmis-latest.apk

`latest.json` looks like:

```json
{
  "versionCode": 1025,
  "versionName": "FX-A20",
  "apkUrl": "https://github.com/ebe2016/pepmis-helper-releases/releases/latest/download/jazapepmis-latest.apk",
  "notes": "Toleo jipya FX-A20.",
  "forced": true
}
```

## Releases

Each release is tagged with the app version (for example `FX-A20`) and carries:

- `latest.json` - version description (`versionCode`, `versionName`, `apkUrl`, `notes`, `forced`)
- `jazapepmis-latest.apk` - the APK under a fixed name (used by the update check)
- `pepmis-helper-<version>.apk` - the same APK with its version in the name (for manual download)

## Installing

Download the APK on the phone and open it. If Android asks, allow "Install unknown apps" for the browser or file manager you used. If Google Play Protect says "App blocked" or "Unsafe app", tap **More details**, then **Install anyway**.
