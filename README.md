[README.md](https://github.com/user-attachments/files/30683757/README.md)
# Pain & Wellness Tracker (Android)

A native Android app built with Kotlin + Jetpack Compose + Room for tracking:

- **Pain levels** — 0–10 scale, with optional body location and notes
- **Medication taken** — name, dosage, notes, with quick-add chips for meds you log often
- **Wellness episodes** — light-headedness, dizzy spells, fatigue, nausea, headache, near-fainting, or custom, each with a 1–5 severity rating and optional duration

All data is stored locally on-device in a Room (SQLite) database — nothing is sent anywhere.

## Screens

- **Home** — 7-day summary (average pain, doses taken, dizzy/light-headed episode count) and most recent entries
- **Pain** — log a new pain entry
- **Meds** — log a new medication entry
- **Wellness** — log a new symptom episode
- **History** — full chronological timeline of everything, filterable by type; tap the trash icon on any entry to delete it

## Opening the project

1. Install **Android Studio** (Koala or newer, 2024.1+) if you don't have it: https://developer.android.com/studio
2. `File > Open` and select the `PainTracker` folder.
3. Android Studio will sync Gradle automatically. Because this project's Gradle wrapper jar isn't bundled here (it's a binary file), Android Studio will offer to fix/regenerate it on first sync — accept that prompt (or it will just use Android Studio's own bundled Gradle). No manual steps needed.
4. Once sync finishes, click **Run ▶** with an emulator or a physical device connected (min Android 8.0 / API 26).

## Project structure

```
app/src/main/java/com/paintracker/app/
  data/            Room entities, DAOs, database, repository
  viewmodel/       TrackerViewModel (single shared ViewModel for all three trackers)
  ui/theme/        Compose theme, colors, typography
  ui/navigation/   Bottom nav + NavHost wiring
  ui/screens/      Dashboard, Pain, Medication, Wellness, History
  ui/components/   Shared EntryCard + date formatting
  MainActivity.kt  Wires database → repository → viewmodel → Compose UI
```

## Extending it

Some natural next steps if you want to keep building:
- **Reminders**: schedule notifications to log medication at set times (WorkManager + AlarmManager)
- **Charts**: add a pain-over-time line chart on the Home screen (e.g. with Vico or a simple Canvas chart)
- **Export**: add a "Share as CSV" button so you can bring the data to a doctor's appointment
- **Backup**: Room supports auto-backup to Google Drive via `android:allowBackup` (already enabled) or you could add manual JSON export/import
