# Ledger — 100% Offline Intake Tracker for Android

**Log caffeine, supplements, or meds in one tap—without even opening the app. Export clean CSV straight to Gemini, ChatGPT, or Claude alongside your wearable sleep data.**

- **Zero `INTERNET` permission** — enforced by Android's OS manifest (not a pinky promise).
- **3.15 MB** native APK — Jetpack Compose + Room SQLite, zero ads, zero accounts, zero analytics SDKs.
- **Android 12+ (API 31+)** — pure dark OLED & crisp light themes.

---

## Why Ledger?

Most supplement and intake trackers bury a 2-second log behind five taps, nag you for a $10/month subscription, lock your data in a cloud database, and bolt on weak built-in "AI insights."

Ledger does the opposite:

1. **1-Tap Notification Quick-Log Overlay** — Tap a reminder and a translucent bottom sheet slides up right over your wallpaper (`Dose`, `Fasted / Not fasted`, `Time`, `Taken Yes / No`). Tap **Log & close** and it dismisses straight back to where you were—without opening the main app.
2. **Multi-Select & Multi-Day Backfill** — Select multiple items on the `All` screen, pick a single day or a date range, and batch-log in one tap.
3. **Flexible Dose Units & Smart Reminders** — `mg`, `mcg`, `g`, `IU`, `ml`, `caps`, or custom units; soft min/max dose bounds; per-substance weekday repeat schedules; **Skip if logged today** so you never get nagged twice.
4. **Bring Your Own AI (`Share CSV to AI`)** — One tap copies an analysis prompt to your clipboard and opens Android's share sheet with your clean RFC 4180 CSV (`date,substance,taken,dose,unit,fasted,time_taken,logged_at`). Drop it into Gemini, ChatGPT, or Claude alongside your Oura / Garmin / Fitbit / Apple Health export to uncover exact cutoff times and sleep correlations.
5. **100% Yours** — Full RFC 4180 CSV export/import and full JSON backup/restore anytime.

---

## Download (Android 12+)

- **Direct APK:** Download **`Ledger-v1.0.0.apk`** from the [Releases](../../releases/latest) page.
- **Google Play Closed Beta & iOS Waitlist:** [Sign up here (15 seconds)](https://docs.google.com/forms/d/e/1FAIpQLSc7aDyMJDlKnMZm8fFd-OjDydXxe4-zqA5N2EdNIhCpD8R1tw/viewform)
- **Live Demo & Overview:** [Watch the 60 FPS launch demo](https://ledger-intake-app.netlify.app) *(optional mirror)*

- **Version:** `1.0.0` (`versionCode 1`)
- **Size:** `3.15 MB`
- **Minimum Android:** Android 12 (API 31)
- **Permissions declared in manifest:** `POST_NOTIFICATIONS`, `SCHEDULE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED` *(zero `INTERNET` permission)*
- **SHA-256 Checksum:**
  ```text
  603CE64E18B620E921E13D05F6DB98A49D5DB71FBC8DB4A006852645C9BA0EDC
  ```

### Installing the APK
1. Download `Ledger-v1.0.0.apk` on your Android 12+ device.
2. Open it and allow installing from your browser/Files app if prompted.
3. Grant notification and exact-alarm permissions if you want scheduled reminders.

---

## CSV Schema

Ledger exports standard RFC 4180 CSV so every spreadsheet, Python notebook, and LLM parses it cleanly on the first try:

```csv
date,substance,taken,dose,unit,fasted,time_taken,logged_at
2026-12-07,Caffeine,true,150,mg,fasted,09:05,2026-12-07T09:08:12+02:00
2026-12-07,Caffeine,true,100,mg,not_fasted,16:28,2026-12-07T16:31:04+02:00
2026-12-07,Magnesium Glycinate,true,300,mg,not_fasted,21:35,2026-12-07T21:38:41+02:00
2026-12-07,Melatonin,true,1,mg,fasted,22:35,2026-12-07T22:37:19+02:00
```

---

## Privacy

See [PRIVACY.md](PRIVACY.md). Because Ledger declares no `INTERNET` permission, your intake history literally cannot leave your phone unless you explicitly export or share it.
