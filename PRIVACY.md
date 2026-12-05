# AVYURA — Privacy Policy & On-Device Guarantee

**Effective Date:** December 2026  
**Architect & Creator:** Ganesh Shetty  
**Architecture:** 100% On-Device Execution • Zero Cloud Telemetry • Zero Account Required

---

## 1. Core Privacy Commitment

**AVYURA does not collect, store, transmit, sell, or share any personal data.**

AVYURA has **no backend server**, **no user accounts**, **no analytics SDKs**, **no crash-reporting trackers**, and **no advertising networks**. Every block rule, screen-time chart, notification digest, geofence calculation, and focus certificate is computed and stored strictly on your Android device.

---

## 2. How Each Permission Is Used (Strictly Local)

Because AVYURA enforces digital discipline and distraction surgery at the Android OS level, you may grant optional system permissions for the features you enable:

| Android Permission | Why AVYURA Requests It | What Happens to the Data |
| :--- | :--- | :--- |
| **Accessibility Service** (`BIND_ACCESSIBILITY_SERVICE`) | Detects foreground app launches and addictive sub-feeds (e.g., YouTube Shorts, Instagram Reels) so AVYURA can show your chosen Shield or Ribbon. | Evaluated strictly in **volatile RAM**. AVYURA never records keystrokes, passwords, personal messages, or screen contents. |
| **Usage Access** (`PACKAGE_USAGE_STATS`) | Calculates your daily/weekly screen time, app launches, 7×24 distraction heatmap, and focus score. | Archived locally inside your on-device **Room SQLite** database (`shield_pro_vault.db`) for multi-month history and optional manual JSON export. |
| **Notification Listener** (`BIND_NOTIFICATION_LISTENER_SERVICE`) | Batches distracting notifications into the **Calm Notification Inbox** during active focus blocks while allowing VIP Breakthrough contacts through. | Stored locally on-device for your digest inbox; never uploaded or synced off-device. |
| **Display Over Other Apps** (`SYSTEM_ALERT_WINDOW`) | Renders the Gentle Ribbon, Full-Screen Focus Shield overlay, Strict Pause Friction timers, and the optional draggable Floating Screen-Time HUD Bubble. | Local UI rendering only. |
| **Location & Wi-Fi State** (`ACCESS_FINE_LOCATION`, `ACCESS_WIFI_STATE`) | Required by Android only if you create a **Satellite Location Lock** geofence or **Wi-Fi Signal Lock** rule (`SSID` / `RSSI dBm`). | Distance and Wi-Fi proximity checks run locally on-device. Coordinates or place queries are sent over **HTTPS** to OpenStreetMap (Nominatim / Photon) or Esri ArcGIS World Imagery only when you manually open or search inside the Map Picker. |
| **Device Administrator** (`BIND_DEVICE_ADMIN`) | Optional **Anti-Bypass Guard** that prevents impulsive uninstalls while a Strict Mode focus lock is active. | Enforces local lock rules only; never inspects, wipes, or manages other device accounts. |
| **Biometrics** (`USE_BIOMETRIC`) | Optional fingerprint/face verification before modifying strict security settings. | Handled entirely by Android's hardware `BiometricPrompt` API; AVYURA never accesses biometric templates. |

---

## 3. Data Storage, Backups & Deletion

- **On-Device Vault:** All preferences, rules, and telemetry reside strictly in Android's private app storage (`Room SQLite` + `SharedPreferences`), with sensitive local settings excluded from Android OS cloud auto-backup (`backup_rules.xml` / `data_extraction_rules.xml`).
- **Manual Portability:** You can export or restore your rules and usage history as a local JSON file anytime from **Archive / Backup** using Android's system file picker.
- **Instant Erasure:** Uninstalling AVYURA or clearing app data in Android Settings permanently erases 100% of stored telemetry and rules.

---

## 4. Direct Architect Concierge (Optional Email)

If you tap **"Send Feedback"** inside the Developer Atelier page, AVYURA composes a draft inside **your own email app** showing the exact diagnostic summary before you choose whether to press Send. Nothing is ever sent automatically or silently in the background.
