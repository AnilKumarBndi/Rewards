# Kids Rewards (Android TV)

Offline-first React + Vite + Capacitor app for tracking children's reward points.

## Features
- Parent PIN gate (default `1234`; change it in Parent settings)
- Kid profiles with built-in emoji avatars
- Lifetime and current-month points
- Editable reward categories, +1 points, and undo
- Local persistence in `localStorage`; no backend or remote assets
- High-contrast TV layout and keyboard/D-pad arrow + Enter navigation

## Run in a browser
```bash
npm install
npm run dev
```

## Android TV build
This source tree includes the Capacitor configuration. With network access and Android Studio / Android SDK installed:
```bash
npm install
npx cap add android
npm run build
npx cap sync android
```
Then edit `android/app/src/main/AndroidManifest.xml`:
- Add `<uses-feature android:name="android.software.leanback" android:required="false" />`
- Add `<uses-feature android:name="android.hardware.touchscreen" android:required="false" />`
- Add `<category android:name="android.intent.category.LEANBACK_LAUNCHER" />` to the launcher activity's intent filter.

Build:
```bash
cd android
./gradlew assembleDebug
```
APK output: `android/app/build/outputs/apk/debug/app-debug.apk`

## Data and privacy
Profiles, categories, and point history are saved in this app's local WebView `localStorage`. No account, server, analytics, network font, or cloud sync is used. Clearing app storage or uninstalling the app removes the data; local storage is not a backup.


## Build the APK in GitHub Actions (cloud)

1. Create a new **private** GitHub repository.
2. Upload/push the contents of this project folder to the repository's `main` branch.
3. Open the repository's **Actions** tab.
4. Select **Build Kids Rewards Android TV APK** and choose **Run workflow** (or push to `main`).
5. Wait for the workflow to finish successfully.
6. Open the completed workflow run, scroll to **Artifacts**, and download `kids-rewards-android-tv-debug-apk`.
7. Extract the ZIP artifact. It contains `app-debug.apk`.

The workflow installs the build dependencies on a GitHub-hosted Ubuntu runner, creates the Capacitor Android project, adds Android TV manifest declarations, and runs `assembleDebug`. No Android SDK is needed on your personal computer.

For local development, install dependencies with `npm install` before running `npm run dev`.
