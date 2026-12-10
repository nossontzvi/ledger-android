# Privacy Policy for Ledger

**Effective Date:** December 2026  
**App Package:** `app.intake.ledger`  
**Feedback & Beta Contact:** [Ledger Beta & Feedback Form](https://docs.google.com/forms/d/e/1FAIpQLSc7aDyMJDlKnMZm8fFd-OjDydXxe4-zqA5N2EdNIhCpD8R1tw/viewform)

## The Short Version

Ledger does not collect, transmit, sell, or store any of your personal data on external servers. **Ledger intentionally declares zero `INTERNET` permission in Android**, meaning the Android operating system itself prevents the app from making network requests.

## Data Stored on Your Device

Everything you enter into Ledger—substance names, doses, units, intake timestamps, fasted/fed status, reminder schedules, and appearance preferences—is stored **exclusively on your device** in a local SQLite database (Room) and local preferences (DataStore).

- **No accounts or sign-ins**
- **No cloud sync**
- **No analytics, crash reporting SDKs, or telemetry**
- **No ads or third-party tracking libraries**

## Permissions Used

Ledger requests only the minimum Android permissions required for local reminders:

| Permission | Purpose |
| :--- | :--- |
| `POST_NOTIFICATIONS` | Display your scheduled intake reminder notifications. |
| `SCHEDULE_EXACT_ALARM` | Fire daily reminders at the exact times and weekdays you configure. |
| `RECEIVE_BOOT_COMPLETED` | Automatically reschedule your local reminders after your phone restarts. |

Ledger does **not** request `INTERNET`, `ACCESS_NETWORK_STATE`, location, contacts, camera, microphone, or storage permissions.

## Exports, Backups, and Sharing to AI

You are always in full control of your data:

- **CSV Export / JSON Backup:** When you save a CSV or full JSON backup, Android's system file picker lets you choose where to store the file.
- **Share CSV / Share CSV to AI:** When you explicitly tap a Share action, Ledger hands your generated CSV file to Android's native share sheet (`FileProvider`) so **you** choose which app (such as Gemini, ChatGPT, Claude, Files, or email) receives it. Once shared to a third-party app, that app's own privacy policy applies.

## Deleting Your Data

You can delete individual logs, archive or permanently delete substances inside Ledger at any time, or uninstall Ledger to remove all locally stored app data immediately.

## Changes to This Policy

If Ledger ever introduces optional network features in a future release, this policy will be updated and clearly disclosed before those features are enabled.
