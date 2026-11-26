# Publishing Super Over Cricket to Google Play

This repository is configured with **Capacitor** (`com.kishormn.superovercricket`) so the single-file HTML5 game in `index.html` works both on **GitHub Pages** and as a 100% offline **Android App Bundle (`.aab`)** for Google Play.

---

## 1. Local Prerequisites

- **Node.js 20+**
- **Java 21 (JDK)** and **Android Studio** (or Android SDK command-line tools)

Install JS dependencies once after cloning:

```bash
npm install
```

---

## 2. Generate Your Release Signing Key (One-Time)

Google Play requires a signed `.aab`. Generate a private upload keystore (keep it safe and **never commit it to git** — `*.jks`, `*.keystore`, and `key.properties` are already in `.gitignore`):

```bash
keytool -genkey -v \
  -keystore android/upload-keystore.jks \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias upload
```

Then create `android/key.properties`:

```properties
storeFile=../upload-keystore.jks
storePassword=YOUR_STORE_PASSWORD
keyAlias=upload
keyPassword=YOUR_KEY_PASSWORD
```

---

## 3. Sync Web Changes & Build the Signed `.aab`

Whenever you edit `index.html`, run:

```bash
npm run android:bundle
```

This copies `index.html` into `www/`, syncs Capacitor plugins, and produces your Play Store bundle at:

```text
android/app/build/outputs/bundle/release/app-release.aab
```

Useful commands:
- `npm run cap:sync` — sync `index.html` into the Android project
- `npm run android:open` — open `android/` in Android Studio to test on an emulator or phone
- `npm run android:debug` — build a debug `.apk` at `android/app/build/outputs/apk/debug/app-debug.apk`

Before uploading each new release to Play Console, increment `versionCode` and `versionName` in `android/app/build.gradle`.

---

## 4. Google Play Console Checklist

1. **App Identity:**
   - **App Name:** Super Over Cricket
   - **Package ID:** `com.kishormn.superovercricket`
   - **Category:** Games → Sports
2. **Privacy Policy URL:**
   - Use your live GitHub Pages policy URL:
     `https://kishormn.github.io/ill-game-2026/privacy.html`
3. **Data Safety Form:**
   - Select **No** for collecting or sharing user data (all career stats stay local on-device via `localStorage`).
4. **Store Graphics (Ready to Upload in `store-assets/`):**
   - **App Icon (`512×512`):** `store-assets/icon-512.png`
   - **Feature Graphic (`1024×500`):** `store-assets/feature-graphic-1024x500.png`
   - **Phone Screenshots (`1080×1920`):** `store-assets/screenshot-1-teams.png`, `store-assets/screenshot-2-toss.png`, `store-assets/screenshot-3-match.png`
5. **Closed Testing (Personal Developer Accounts):**
   - Upload `app-release.aab` to a **Closed testing** track first.
   - Recruit at least **12 testers** (aim for 15+ as a buffer) to stay continuously opted in for **14 consecutive days**, then apply for **Production** access from the Play Console Dashboard.
