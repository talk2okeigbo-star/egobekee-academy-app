# Building locally with Bubblewrap

Requirements: Node 20+, Java 17 (JDK), Android SDK command-line tools.

```bash
npm install -g @bubblewrap/cli
bubblewrap doctor          # checks JDK/Android SDK, offers to install
```

First-time project generation (uses the live web manifest):

```bash
bubblewrap init --manifest="https://egobekeeacademy.com/manifest.json"
```

Accept/adjust: package `com.egobekeeacademy.app`, name
"Ego Bekee Academy", launcher name "Ego Bekee", host
`egobekeeacademy.com`, start URL `/`, theme `#00693c`. The committed
`twa-manifest.json` in this repo is the source of truth — after init,
restore it and regenerate:

```bash
bubblewrap update --skipVersionUpgrade
```

Build (prompts for keystore/key passwords; or set
`BUBBLEWRAP_KEYSTORE_PASSWORD` / `BUBBLEWRAP_KEY_PASSWORD` in your shell
for the session only — never in files):

```bash
bubblewrap build --skipPwaValidation
# outputs: app-release-bundle.aab, app-release-signed.apk
```

Icons in `app/icons/` mirror the website theme icons
(icon-192, icon-512, icon-maskable-512, apple-touch-icon). If the logo
changes, update the website theme first, then copy the new icons here.

CI does all of this automatically on version tags — see
`.github/workflows/build-android.yml` and `RELEASES.md`.
