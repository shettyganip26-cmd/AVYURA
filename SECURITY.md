# Security Policy

## Supported Versions

Only the latest published release APK on the **Releases** page receives security and stability updates.

| Version | Supported |
| :--- | :--- |
| Latest Release (`v5.016+`) | Yes |
| Older pre-release builds | No |

---

## Verifying Official APK Releases

Before installing a downloaded APK, verify its integrity against the **SHA-256 checksum** and signing certificate fingerprint published alongside each GitHub Release:

- **APK File SHA-256:** *(Published in each Release's verification notes)*
- **Signing Certificate SHA-256:** *(Published with your release keystore fingerprint before distributing APKs)*

Never install APKs claiming to be AVYURA from unofficial mirrors if the signature or SHA-256 digest does not match the official release notes.

---

## Security Architecture Highlights

- **Strict HTTPS/TLS:** Network security policy enforces `cleartextTrafficPermitted="false"` globally for map tile and geocoding requests.
- **Hardware-Backed Local Vault:** Sensitive local preferences are encrypted via `AndroidKeyStore` AES-256-GCM (`SecureSecretVault`) and excluded from OS cloud backups.
- **Monotonic Anti-Tamper Timers:** Strict Mode cooldowns anchor to `SystemClock.elapsedRealtime()` to prevent system-clock rollback bypasses.
- **Immutable Intents & Scoped Sharing:** All internal `PendingIntent` instances enforce `FLAG_IMMUTABLE`, and `FileProvider` sharing is strictly confined to `cacheDir/exports/`.

---

## Reporting a Vulnerability

Please **do not** disclose security vulnerabilities in public GitHub Issues.

Instead, report findings privately using **GitHub → Security → Advisories → Report a vulnerability** (or via the in-app **Developer → Direct Architect Concierge** feedback dispatcher), including:

1. Device model & Android version
2. AVYURA release version
3. Steps to reproduce or proof-of-concept details

Verified reports are acknowledged and patched as a top priority before public disclosure.
