[Tiếng Việt](vi.md)

# Up For Real — Privacy policy

Effective date: 2026-12-10
Developer: Optimus.NTL
Contact: 88luan@gmail.com

Up For Real is an alarm clock. It has no account, no server, no analytics, no ads and no crash-reporting SDK, and it has no internet permission. Everything it keeps is stored on your device only.

## What the app stores on your device

| Data | Why |
|---|---|
| Alarm settings (time, repeat days or date, label, sound, volume, gradual volume, vibration, mission type, difficulty and amount, snooze limit and length, enabled state) | To schedule and ring your alarms |
| Alarm label text typed by the user | Shown on the alarm list and the ringing screen |
| Registered QR/barcode value per alarm | Compared with the code you scan in the QR mission |
| Mission results (completed, wrong answers count, fallback used) | Shown in the ring log |
| Ring log (scheduled time, ring start, delay, end reason, snoozes, end time, test flag, missed entries) | Reliability log, missed-alarm notices, on-time status and streak |
| Active ringing state (which alarm is ringing or snoozed, since when) | To ring again after a restart and to handle snooze |
| Streak (derived from the ring log) | The good-morning summary |
| Device brand, model, Android version, permission and battery-optimization status (read locally) | To show the right setup guide for your phone |
| Setup state (setup sheet seen, guide steps checked, last test alarm result, dismissed warnings) | Banners and the setup checklist |
| Previous alarm stream volume | To restore your volume after an alarm |
| App language choice (Android per-app language) | To show the app in your language |

Camera frames during a QR scan and accelerometer readings during the shake mission are processed in memory and are not stored.

## What leaves your device

Nothing leaves your device automatically. The app makes no network requests. The ring log leaves the device only when you export it as a CSV file and choose where to share it; that file then goes only to the app or person you pick.

| Data | Sent to | Why | Encrypted in transit |
|---|---|---|---|
| Ring log (only in a CSV file you choose to share) | The share target you pick | Your own record | Depends on the app you share with |

Android Auto Backup is turned off, so app data is not copied to your Google Drive backup.

## Third-party services

- Google Play services code scanner (QR mission only): reads the code on your device; the app receives only the code value, never the camera image.
- Google Play: crash and performance statistics (Android vitals) are collected by Google Play under Google's own privacy policy; the app does not collect them.

## Keeping and deleting your data

Data stays on your device until you delete it. Delete an alarm in the app to remove it; the ring log keeps recent entries for the reliability log. Uninstalling the app or clearing its storage in Android settings removes all of its data. The developer holds no copy of your data; for any question write to 88luan@gmail.com.

## Children

The app is not directed at children under 13.

## Changes

We will update this page when the app's data use changes; the effective date above shows the latest version.
