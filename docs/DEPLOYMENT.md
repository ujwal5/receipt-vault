# Deployment Guide

## Web and PWA

Receipt Vault web version has no build step. Deploy the repo root as static files over HTTPS.

### GitHub Pages

1. Push to GitHub repo ujwal5/receipt-vault.
2. Settings, Pages.
3. Deploy from branch, main, root.
4. Test manifest, service worker and icons on the Pages URL.
5. Test iPhone Safari Add to Home Screen.

### Vercel

- Framework preset: Other
- Build command: none
- Output directory: root

### Netlify

- Build command: none
- Publish directory: root

## Android APK with GitHub Actions

Workflow file: .github/workflows/android-apk.yml

It runs on push to main, pull request to main, and manual dispatch. It installs JDK 17, Android SDK and Gradle 8.7, syncs web files into android assets, runs gradle assembleDebug, renames output to ReceiptVault.apk and uploads it as an artifact.

Download path in GitHub:
Actions, Build Android APK, latest run, Artifacts, ReceiptVault-debug-apk.

## Android APK locally

Requirements:
- JDK 17
- Android SDK platform 34
- Gradle 8.7 or Android Studio

Commands:

```bash
cd android
gradle assembleDebug
```

Output:
android/app/build/outputs/apk/debug/app-debug.apk

## Release checklist

- Update versionCode and versionName in android/app/build.gradle.
- Add screenshots in docs/screenshots.
- Test fresh install, offline reload, add receipt, edit, delete, alerts, subscriptions and Roz Kharcha.
- For Play Store, create signed AAB with a private keystore. Never commit keystore files.
- For iOS, keep PWA install instructions clear. Do not claim IPA unless Apple distribution is actually set up.
