# Changelog

All notable releases and engineering milestones for **AVYURA** are documented in this file.

---

## [v5.016] — Public Release

### Highlights
- **Surgical In-App Surface Blocking:** Granular interception for short-form feeds (YouTube Shorts, Instagram Reels/Explore/Stories, Snapchat Spotlight, WhatsApp Status/Channels) with **Full-Screen Royal Shield**, **Gentle Ribbon**, and **Smart Safe-Zones** whitelisting.
- **Anti-Impulse Discipline Ladder:** Monotonic (`SystemClock.elapsedRealtime()`) protection timers featuring configurable Pause Friction (`Wait`, `Math`, `Intent`), `0–15s` Block Breather, `90s` continuous On-Screen Hold, `5m` normal delete cooldown, `1h` weakening/anti-bypass cooldown, and `5h` 24/7 Strict lock window.
- **Perimeter Triggers:**
  - **Satellite Location Lock:** Hardware GNSS geofencing (`50m–5000m`, Inside/Outside modes) with an interactive `osmdroid` Map Picker (Satellite aerial, Dark, Street, and Terrain layers) and legal `"© OpenStreetMap contributors • Imagery © Esri"` attribution.
  - **Wi-Fi Signal Lock:** Dedicated live `SSID` + `RSSI (dBm)` proximity engine with configurable signal thresholds.
- **Live Floating Screen-Time HUD Bubble:** Edge-docked draggable focus pill that expands on tap into a live telemetry & sprint command card.
- **Dual Home Screen Command Widgets:**
  - **Horological Command Chronometer (4×2):** Live 24-hour bezel ring, target countdown dial, Wi-Fi/shield readout, 325+ Codex Mantra rotation, and 1-tap `25M / 50M / 90M` sprint shield ignition.
  - **Sovereign Telemetry Deck (4×2):** Focus Grade, intercepted stops, Founder's Seal streak, 24-hour usage waveform, and quick-launch dock.
- **Multi-Month Room Telemetry Vault & 7×24 Heatmap:** Long-term local SQLite archive for screen time, app launches, weekly comparison deltas, hourly distraction heatmaps, and portable JSON backup/restore.
- **Calm Notification Inbox & VIP Breakthrough:** Batch non-urgent notifications during focus blocks while permitting critical/VIP contacts immediately.
- **Royal Atelier Theme Studio & Interactive Architect Atelier:** 8 handcrafted editions (5 Dark + 3 Light), 6-step Sovereign Welcome Briefing, specular shimmer Architect plaque with 3D Blueprint flip & 60fps oscilloscope, Founder's Edition Seal milestones, Focus Milestone Certificate generator, and Encrypted Rule Blueprint (`AVY-BP1-...`) QR/code sharing.
