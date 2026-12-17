# ATAL KHATA — Android app

The ATAL KHATA digital khata as an Android app, by **Ilhamuddin Atal** · Brand: **ATAL**.

د ATAL KHATA انډراییډ اپ. اپ بې انټرنیټه کار کوي، او کله چې موبایل انټرنیټ ته وصل شي، هر هغه بدلون چې په ویب سایټ کې راغی په اپ کې هم پخپله راځي.

## How it works / څنګه کار کوي

- The app opens https://atal-khata.vercel.app inside its own screen (no browser bar).
- The website service worker keeps a full copy on the phone, so the app works **offline**.
- When the phone is online, the app takes every **website update** by itself. No new APK is needed for updates of the khata.
- The first start needs internet once.
- Khata data stays on the phone, inside the app. To move data from the browser to the app, use Settings → Backup (export in one, import in the other).
- Backups (JSON / CSV) are saved to **Download/ATAL KHATA**; printing opens the Android print screen (save as PDF works).
- WhatsApp and phone links open WhatsApp and the dialer.

## Download the APK

After the build has run once: **Releases → latest → ATAL-KHATA.apk**

https://github.com/ilhamuddinatal/atal-khata-android/releases/latest/download/ATAL-KHATA.apk

## Turn on the automatic build (one time)

The build file is in `ci/android-build.yml`. GitHub runs it only from `.github/workflows/`:

1. Open `ci/android-build.yml` on GitHub and press the pencil (Edit).
2. In the file name box at the top, change `ci/android-build.yml` to `.github/workflows/android-build.yml`.
3. Press **Commit changes**.

GitHub then builds the APK (about 3–5 minutes) and publishes it under **Releases**. Every later change to this repository builds a new APK.

## Project

| Path | What it is |
| --- | --- |
| `app/src/main/java/af/atal/khata/MainActivity.java` | The app: web view, offline handling, file saving, printing, links |
| `app/src/main/assets/offline.html` | Shown only if the very first start has no internet |
| `app/src/main/res/` | Name, navy + cyan colors, app icon |
| `ci/android-build.yml` | GitHub Actions build that makes the APK |

Built with Java 17, Android Gradle Plugin 8.5, minimum Android 8.0 (API 26). The APK is signed with a build key; to publish on Google Play, sign a release build with your own key.

© Ilhamuddin Atal · ATAL
