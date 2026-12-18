# Security — signing keys and secrets

## The signing key is the app's identity

The Android signing keystore proves every Ego Bekee Academy APK/AAB is
genuinely from the academy. **Losing it, or changing keys, means
students cannot update the app in place** — they must uninstall and
reinstall, and Play Store updates become impossible for direct-APK
installs signed with the old key. Treat it like the academy's bank
documents.

## Custody rules

- Generate the keystore once, on a trusted computer:
  ```bash
  keytool -genkeypair -v -keystore android.keystore -alias egobekee \
    -keyalg RSA -keysize 2048 -validity 10000
  ```
- Store the keystore file and its passwords in the academy's secure
  vault/password manager, with **one offline backup** (e.g. encrypted USB
  kept by the CEO/office). Never let only one person hold the only copy.
- **Never** commit the keystore, passwords, `.env` files or service
  account JSON to git — `.gitignore` blocks the common names, but check
  `git status` before every push anyway.
- Never email or WhatsApp the keystore or passwords. Share only through
  the secure vault.
- If a key is ever exposed, assume it is compromised: generate a new
  key, publish a new release, update `assetlinks.json`, and tell users
  to reinstall from the official link.

## GitHub Actions secrets

CI signing uses repository secrets (Settings → Secrets and variables →
Actions). Only the **names** belong in this repo — never values:

| Secret | Value |
| --- | --- |
| `KEYSTORE_BASE64` | `base64 -w0 android.keystore` output |
| `KEYSTORE_PASSWORD` | Keystore password |
| `KEY_ALIAS` | Key alias (e.g. `egobekee`) |
| `KEY_PASSWORD` | Key password |

The workflow decodes the keystore only on the runner, builds, and
deletes it in an `always()` cleanup step. Restrict who can run workflows
and who has repo admin access; enable two-factor authentication on the
GitHub account.

## Reporting

Report security issues privately to the academy office /
`contact@egobekeeacademy.com` — do not open a public issue with exploit
details, and never post credentials, student data or mailbox passwords
in issues, commits or release notes.
