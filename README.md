(https://github.com/user-attachments/files/30696855/README.md)
# Pain & Wellness Tracker (Android)

A native Android app built with Kotlin + Jetpack Compose + Room for tracking:

- **Pain levels** — 0–10 scale, with optional body location and notes
- **Medication taken** — name, dosage, notes, with quick-add chips for meds you log often
- **Wellness episodes** — light-headedness, dizzy spells, fatigue, nausea, headache, near-fainting, or custom, each with a 1–5 severity rating and optional duration

All data is stored locally on-device in a Room (SQLite) database — nothing is sent anywhere.

## New in this version

- **Medication reminders** — schedule daily notification reminders (e.g. "8:00 AM · Morning tablets") from the bell icon on the Home or Meds screen. Built with `AlarmManager` (exact daily alarms) + `WorkManager` (re-schedules everything after a device reboot, since AlarmManager alarms don't survive a restart). On Android 13+ you'll be asked to allow notifications the first time you open the app; on Android 12+ if exact alarms aren't permitted the app automatically falls back to an inexact (but still same-day) alarm.
- **Pain trend chart** — the Home screen now shows a 14-day pain-level line chart, hand-drawn with Jetpack Compose `Canvas` (no external charting library, so no extra dependency risk).

## Screens

- **Home** — 7-day summary (average pain, doses taken, dizzy/light-headed episode count), a 14-day pain trend chart, and most recent entries
- **Pain** — log a new pain entry
- **Meds** — log a new medication entry, with a shortcut to Reminders
- **Wellness** — log a new symptom episode
- **History** — full chronological timeline of everything, filterable by type; tap the trash icon on any entry to delete it
- **Reminders** — accessed via the bell icon on Home/Meds; add, toggle, or delete daily medication reminder notifications

## Getting an APK (no Android Studio needed)

This project includes a GitHub Actions workflow (`.github/workflows/build-apk.yml`) that automatically builds a debug APK every time you push. Steps:

1. Create a new **empty** repository on GitHub (don't initialize it with a README).
2. In a terminal, from inside the unzipped `PainTracker` folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```
3. On GitHub, go to your repo's **Actions** tab. You'll see a "Build APK" workflow running (takes ~3-5 minutes the first time).
4. When it finishes (green checkmark), click into that run, scroll to **Artifacts**, and download **PainTracker-debug-apk**. Unzip it to get `app-debug.apk`.
5. Transfer the APK to your Android phone (email it to yourself, use Google Drive, or plug in via USB) and open it to install. You'll need to allow "Install from unknown sources" the first time — Android will prompt you for this automatically.

This APK is a **debug build**: unsigned for release, but fully installable and runnable on your own device. Every time you push a change, a fresh APK will be built automatically — just re-download the latest artifact from the Actions tab.

## Opening the project in Android Studio (optional, for editing)

1. Install **Android Studio** (Koala or newer, 2024.1+) if you don't have it: https://developer.android.com/studio
2. `File > Open` and select the `PainTracker` folder.
3. Android Studio will sync Gradle automatically. Because this project's Gradle wrapper jar isn't bundled here (it's a binary file), Android Studio will offer to fix/regenerate it on first sync — accept that prompt (or it will just use Android Studio's own bundled Gradle). No manual steps needed.
4. Once sync finishes, click **Run ▶** with an emulator or a physical device connected (min Android 8.0 / API 26).

## Project structure

```
app/src/main/java/com/paintracker/app/
  data/            Room entities, DAOs, database, repository (now includes ReminderEntity)
  reminder/        AlarmScheduler, ReminderReceiver, BootReceiver, RescheduleAlarmsWorker
  viewmodel/       TrackerViewModel (single shared ViewModel for all trackers + reminders)
  ui/theme/        Compose theme, colors, typography
  ui/navigation/   Bottom nav + NavHost wiring (Reminders is a pushed screen, not a bottom tab)
  ui/screens/      Dashboard, Pain, Medication, Wellness, History, Reminders
  ui/components/   Shared EntryCard, PainLineChart, date formatting
  MainActivity.kt  Wires database → repository → viewmodel → Compose UI, requests notification permission
```

Note: the Room database version was bumped from 1 to 2 to add the reminders table, using `fallbackToDestructiveMigration()`. That's fine pre-release, but if you've already installed a previous build and want to keep your logged data, uninstall and reinstall (or write a proper `Migration` instead).

## Extending it

Some natural next steps if you want to keep building:
- **Export**: add a "Share as CSV" button so you can bring the data to a doctor's appointment
- **Backup**: Room supports auto-backup to Google Drive via `android:allowBackup` (already enabled) or you could add manual JSON export/import
