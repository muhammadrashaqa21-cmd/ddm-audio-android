# DDM Audio

DDM Audio is a small Android audio player built from the Mini Capsule UI concept. It packages the web UI in a Capacitor Android app and plays audio files selected from the device.

## Features

- Responsive capsule controls designed for small mobile screens.
- Import multiple local audio files from an Android device.
- Play, pause, and skip through the selected files.
- Expand/collapse controls using touch, the close button, or the Escape key.

Playback is handled by the app's WebView and is not guaranteed to continue after Android suspends the app.

## Download

Download the latest `ddm-audio.apk` from [GitHub Releases](https://github.com/muhammadrashaqa21-cmd/ddm-audio-android/releases/latest/download/ddm-audio.apk). You can also download the APK artifact from the latest successful **Build Android APK** workflow run.

## Build locally

Requirements: Node.js 22, Java 21, and an Android SDK.

```powershell
npm ci
npm run build:web
npx cap add android
Set-Location android
.\gradlew.bat assembleDebug
```

The debug APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`.

## Publish a release

Push a version tag such as `v1.0.0`. GitHub Actions builds the Android APK and attaches `ddm-audio.apk` to a public GitHub Release.
