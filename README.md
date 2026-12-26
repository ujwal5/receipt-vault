<p align="center">
  <img src="icons/icon-192.png" alt="Receipt Vault app icon" width="128" height="128">
</p>

# Receipt Vault

### Your personal money memory for bills, warranty, returns, service and renewals.

<p align="center">
  <a href="https://github.com/ujwal5/receipt-vault/releases/download/v1.0.0/ReceiptVault.apk">
    <img src="https://img.shields.io/badge/Download-Android%20APK-3ddc84?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK">
  </a>
  <a href="https://ujwal5.github.io/receipt-vault/">
    <img src="https://img.shields.io/badge/Open-iOS%20PWA-black?style=for-the-badge&logo=apple&logoColor=white" alt="Open iOS PWA">
  </a>
</p>

**Android:** Tap Download Android APK, open the latest successful build, download `ReceiptVault.apk` from Artifacts, then install it on your phone.

**iPhone:** Open the iOS PWA link in Safari, tap Share, then Add to Home Screen.

Receipt Vault helps households stop losing money to forgotten bills and missed deadlines. Save a receipt once, and the app tracks warranty expiry, return windows, service due dates, insurance renewal, subscription debits and daily expenses with smart alerts at 30, 7 and 1 day.

![PWA](https://img.shields.io/badge/PWA-installable-0b3d2e)
![Android](https://img.shields.io/badge/Android-APK%20ready-3ddc84)
![iOS](https://img.shields.io/badge/iOS-Add%20to%20Home%20Screen-black)
![License](https://img.shields.io/badge/license-MIT-blue)
![No build step](https://img.shields.io/badge/build-none-success)

> Built by **Ujwal Pathak** for real Indian households: fridge, phone, bike, insurance, subscriptions, service dates and Roz Kharcha in one calm vault.

---

## Why Receipt Vault

Every home has money locked inside paper bills, gallery screenshots, WhatsApp forwards and forgotten renewal dates.

- Warranty expires before you remember to claim.
- Return window closes while the box is still unopened.
- Bike or health insurance renewal is missed by a few days.
- Free service date passes and becomes paid service.
- Subscriptions keep debiting quietly every month.

Receipt Vault turns those scattered bills into a deadline system.

## Features

### Receipt and warranty vault
- Add, edit and delete receipts
- Product, category, brand, shop, price, purchase date and serial number
- Automatic warranty expiry and return last date calculation
- Service due and renewal date tracking
- Search and filter by category, expiring and expired status
- Demo data clearly labelled and removable in one tap

### Smart alerts
- Dashboard for money protected, expiring soon, renewals this month and open return windows
- Alert levels at 30, 7 and 1 day before deadline
- Detail timeline for every receipt
- Claim checklist and copy-ready service complaint draft

### Subscriptions and Roz Kharcha
- Subscription tracker with monthly burn, yearly burn and next debit
- Hinglish expense parser: type `chai 20, auto 80, swiggy 350`
- Automatic category guessing for Food, Travel, Bills, Health and Entertainment
- Today and month expense totals

### App experience
- Professional fintech design with mobile bottom navigation
- Works offline after first load through service worker caching
- Data saved locally in browser `localStorage`
- JSON backup export
- No bank login, no account required for the PWA version

## Platform support

| Platform | Version | How user gets it |
|---|---|---|
| Android | Native WebView APK project, package `com.ujwal.receiptvault`, version 1.0 | Build APK through Android Studio or GitHub Actions, then install APK |
| iPhone and iPad | Installable PWA | Open in Safari, tap Share, tap Add to Home Screen |
| Desktop | Web app | Open hosted link in Chrome, Edge or Safari |
| Android Chrome | Installable PWA also supported | Menu, Install app |

> iOS does not allow direct IPA sideloading like Android APK. Receipt Vault for iPhone is therefore a home-screen PWA with standalone display, apple touch icon and offline cache. No IPA is claimed.

## Screenshots

Add final screenshots here before public launch:

| Home dashboard | Vault | Alerts | Money |
|---|---|---|---|
| `docs/screenshots/home.png` | `docs/screenshots/vault.png` | `docs/screenshots/alerts.png` | `docs/screenshots/money.png` |

## Quick start

No build step is required for the web and PWA version.

```bash
git clone https://github.com/ujwal5/receipt-vault.git
cd receipt-vault
python3 -m http.server 8080
```

Open:

```text
http://localhost:8080
```

For installable PWA behaviour, serve over HTTPS in production. Localhost is treated as secure by modern browsers for testing.

## Install on iPhone

1. Open the hosted Receipt Vault link in Safari.
2. Tap the Share button.
3. Tap Add to Home Screen.
4. Tap Add.
5. Launch Receipt Vault from the home screen icon.

## Install on Android

### Option A: APK

Download `ReceiptVault.apk` from GitHub Actions artifacts or a GitHub Release, then install it on Android. Android may ask permission to install apps from the browser or file manager.

### Option B: PWA

1. Open the hosted link in Chrome.
2. Tap menu.
3. Tap Install app or Add to Home screen.

## Build Android APK

The Android project is a lightweight native WebView wrapper around the same web app in `android/app/src/main/assets/www`.

Package: `com.ujwal.receiptvault`  
Version: `1.0`  
Version code: `1`  
Min SDK: `24`  
Target SDK: `34`

### Android Studio

1. Open the `android` folder in Android Studio.
2. Let Gradle sync finish.
3. Run on device, or build APK from Build menu.
4. Debug APK output: `android/app/build/outputs/apk/debug/app-debug.apk`

### Command line

Requires JDK 17, Android SDK and Gradle 8.7 or newer.

```bash
cd android
gradle assembleDebug
```

### GitHub Actions

This repo includes `.github/workflows/android-apk.yml`. On push to `main`, pull request, or manual workflow dispatch, GitHub Actions sets up JDK 17, Android SDK and Gradle, syncs the web app into Android assets, builds a debug APK and uploads `ReceiptVault.apk` as an artifact.

## Deploy web and PWA

### GitHub Pages

1. Push repo to GitHub.
2. Open Settings, Pages.
3. Choose Deploy from a branch.
4. Select `main` and root folder.
5. Open the Pages URL on iPhone Safari and add to home screen.

### Vercel

Import the GitHub repo in Vercel. Framework preset: Other. Build command: none. Output directory: root.

### Netlify

Import the GitHub repo in Netlify. Build command: none. Publish directory: root.

## Architecture

```text
receipt-vault/
  index.html              App shell and views
  styles.css              Professional fintech UI
  app.js                  State, date math, alerts, parser, CRUD
  manifest.webmanifest    PWA install metadata and icons
  service-worker.js       Offline cache
  icons/                  192, 512, maskable and Apple touch icons
  android/                Native Android WebView APK project
  docs/                   Install and deployment guides
  .github/workflows/      APK build automation
```

### Data model

```js
{
  items: [],
  subscriptions: [],
  expenses: []
}
```

Receipt deadline logic:

- Warranty expiry = purchase date + warranty months
- Return last date = purchase date + return days
- Service and renewal use explicit saved dates
- Alerts trigger at 30, 7 and 1 day before deadline

## Privacy

- Receipt Vault PWA stores data in the user browser through `localStorage`.
- Android APK stores WebView local storage inside the app sandbox.
- No bank login is requested.
- No analytics are included in this version.
- Export JSON backup is user controlled.
- Serial numbers are masked in detail view by default in the product experience.

## Roadmap

- Bill photo upload with OCR prefill and user confirmation
- WhatsApp forward to vault workflow
- Family shared vault with roles
- Service centre finder by brand and city
- Insurance and warranty extension partner offers with clear disclosure
- Cloud sync with encrypted backup
- Hindi and regional language interface
- Play Store release with signed AAB
- iOS App Store wrapper only if Apple developer route is chosen

## Contributing

Contributions are welcome.

1. Fork the repo.
2. Create a feature branch.
3. Keep the app dependency-free unless a change clearly needs a library.
4. Test PWA install, offline reload, date math and mobile layout.
5. Open a pull request with screenshots for UI changes.

## License

MIT License. See [LICENSE](LICENSE).

---

Built with focus on one promise: **never lose a bill, never miss a deadline.**
