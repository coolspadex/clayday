# ClayDay

A calm, clay-style daily planner for Android that keeps your moods, habits, plans, notes and to-dos in one place. Built with Kotlin and Jetpack Compose.

## Features

- **Today:** daily overview with habit progress, tasks left, events and a quick mood check-in
- **Habits:** custom daily goals with your own units, icons and colors
- **Mood tracker:** mood and energy check-ins, notes and a 7-day mood chart
- **Calendar:** events with times, categories and colors, shown alongside moods and due tasks
- **Notes:** searchable, color-tinted notes that you can pin
- **To-Do list:** priorities, categories and due dates
- **Appearance:** light, dark and system modes, color palettes (including Material You and a custom color) and adjustable animations

## Sign-in and data

- **Sign in with Google** to sync your data with Cloud Firestore.
- **Skip sign-in** to use the app locally. Guest data stays on your device.

## Tech stack

- Kotlin and Jetpack Compose (Material 3)
- Firebase Authentication and Cloud Firestore
- Android Credential Manager for Google Sign-In
- Minimum Android version: 7.0 (API 24)

## Build the APK with GitHub Actions

This setup expects the project in `clayday.zip` and the workflow in `.github/workflows/build-apk.yml`.

1. Open the **Actions** tab.
2. Select **Build APK**, then **Run workflow**.
3. Download **ClayDay-apk** from the finished run's **Artifacts**.
4. Unzip it and install `app-debug.apk`.

For Google Sign-In to work, add the SHA-1 printed in the **Prepare signing key** step to your Firebase project.

## Credits

Created with [Google AI Studio](https://ai.studio/apps/ba2a3ae3-c4f7-4154-8011-5e179206b00b).
