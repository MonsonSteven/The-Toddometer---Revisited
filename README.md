# The Toddometer

An Android step counter and lightweight fitness tracker built for Todd.

## What is scaffolded

- Kotlin Android app module
- Jetpack Compose dashboard
- Step counter sensor wiring using `Sensor.TYPE_STEP_COUNTER`
- Runtime request for `ACTIVITY_RECOGNITION`
- Simple daily goal progress display

## Requirements

- Android Studio
- JDK 17 or newer
- Android SDK with compile SDK 35

This machine currently does not appear to have Android Studio, Gradle, or an Android SDK on `PATH`, so the project files are scaffolded but not locally built yet.

## Run

Open this folder in Android Studio, let Gradle sync, then run the `app` configuration on a physical Android phone. A real phone is recommended because emulators usually do not provide a hardware step counter sensor.

