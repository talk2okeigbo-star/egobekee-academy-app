# Releases — publishing the APK and linking it from the website

The signed Android APK is distributed through **GitHub Releases** on this
repo. The academy website's "Get the Apps" buttons (homepage, portal
login pages and dashboards) point at the release asset, so students
always download the official signed file.

## Publish a new release

1. Bump the version if needed (`appVersionName` in `twa-manifest.json`;
   CI sets `versionCode` from the workflow run number so it always
   increases).
2. Tag and push:
   ```bash
   git tag v1.0.1
   git push origin v1.0.1
   ```
3. GitHub Actions (`.github/workflows/build-android.yml`) builds the
   signed AAB + APK with Bubblewrap and creates the Release with both
   files attached:
   - `egobekee-academy-<version>.apk` — direct install
   - `egobekee-academy-<version>.aab` — Google Play upload
4. Verify the release page shows both assets, then test-install the APK
   on an Android phone before announcing it.

Manual builds (no release): Actions → "Build Android app" → Run workflow.
Outputs are available as workflow artifacts.

## Point the website button at the APK

In WordPress: **Customizer → Egobekee App Downloads → Egobekee APK URL**.

Use the stable "latest release" asset URL so the button never needs
updating per version — but note GitHub's `latest/download/<file>` form
requires the exact asset filename, which contains the version. Two
options:

- **Versioned URL (update each release):**
  `https://github.com/<OWNER>/egobekee-academy-app/releases/download/v1.0.1/egobekee-academy-1.0.1.apk`
- **Releases page (never changes, one extra tap):**
  `https://github.com/<OWNER>/egobekee-academy-app/releases/latest`

Replace `<OWNER>` with the GitHub account/organisation that owns the
repo. The same Customizer section holds the Google Play URL (once the
Play listing is live), the Gmail Play Store URL and the email-login URL.
Until the APK URL is filled, the website honestly shows "Android APK
coming soon" and offers the installable Web App.

## Domain verification (assetlinks)

For the app to open full-screen without a browser URL bar,
`https://egobekeeacademy.com/.well-known/assetlinks.json` must list the
package name and the SHA-256 fingerprint of the signing certificate.
Template: `well-known/assetlinks.template.json`. Get the fingerprint
with:

```bash
keytool -list -v -keystore android.keystore -alias egobekee
```

For Google Play distribution, also add the Play App Signing fingerprint
from Play Console (both fingerprints can be listed).

## Student install note

Android will warn about installing from the browser the first time.
Students should only allow it for the official academy APK from this
repo / the academy website, and can turn the permission off afterwards.
