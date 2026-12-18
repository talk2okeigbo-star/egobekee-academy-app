# Ego Bekee Academy App

Official app repository for **Ego Bekee Academy** (Egobekee Academy),
Arochukwu, Abia State, Nigeria — https://egobekeeacademy.com/

This repo builds and releases the academy's Android app. The app is a
**Trusted Web Activity (TWA)** wrapping the academy's installable web app
(PWA), so students, staff and parents get the full website and portal —
admissions, student/staff/parent login, results and performance, hostel,
certificates, news and email login — in one installable app that always
shows the latest website content.

## Install the app

### Option 1 — Install the Web App (available now, no download file)

1. Open https://egobekeeacademy.com/ in Chrome on Android.
2. Tap **Install Web App** in the "Get the Apps" section on the homepage
   (or Chrome menu → **Install app / Add to Home screen**).
3. iPhone/iPad: Safari → Share → **Add to Home Screen**.

### Option 2 — Download the Android APK (GitHub Releases)

Signed APKs are published on this repo's **Releases** page:

`https://github.com/<OWNER>/egobekee-academy-app/releases/latest`

Download `egobekee-academy-<version>.apk`, open it, and allow installs
from your browser when Android asks. Only ever install the APK from this
official repo / the academy website. See [RELEASES.md](RELEASES.md).

### Gmail app

Students and staff with `@egobekeeacademy.com` mailboxes should use the
official Gmail app from Google Play:

https://play.google.com/store/apps/details?id=com.google.android.gm

We deliberately **do not host a Gmail APK** here or on the website: Gmail
is Google's proprietary app, redistributing its APK is not licensed, and
sideloaded copies go stale and are a malware risk. The academy website's
"Get the Apps" section links to the official Play listing and to the
Egobekee Email Login page.

## Repository layout

| Path | Purpose |
| --- | --- |
| `twa-manifest.json` | Bubblewrap/TWA configuration (package, host, icons, colours) |
| `.github/workflows/build-android.yml` | GitHub Actions build: signed AAB + APK, uploaded as artifacts / release assets |
| `app/icons/` | App icons (192, 512, maskable 512, Apple touch) |
| `well-known/assetlinks.template.json` | Template for `/.well-known/assetlinks.json` on the website |
| `RELEASES.md` | How releases are published and linked from the website |
| `SECURITY.md` | Signing-key custody and secret-handling rules |
| `docs/BUILDING.md` | Local Bubblewrap build instructions |

## App identity

- Package name: `com.egobekeeacademy.app`
- Host: `egobekeeacademy.com`
- Web manifest: `https://egobekeeacademy.com/manifest.json`
- Start URL: `https://egobekeeacademy.com/`
- Theme colour: `#00693c`

## Building

CI builds on every version tag (`v*`) and on manual dispatch — see
`.github/workflows/build-android.yml`. Signing uses GitHub Actions secrets
(names only in this repo, never values): `KEYSTORE_BASE64`,
`KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`. See
[SECURITY.md](SECURITY.md) before creating or rotating keys.

Local build: see [docs/BUILDING.md](docs/BUILDING.md).

## Notes

- The PWA content updates from the website automatically; a new APK is
  only needed for icon/name/package changes or Play Store requirements.
- Portal, results and registration always need an internet connection.
- Academy mailboxes are for students and staff only; parents use their
  personal email.
