# MVI (Model–View–Intent) for Android

A small Kotlin Android sample demonstrating the Model–View–Intent (MVI) approach to UI state and user actions. The goal is to make the flow from user intent to state update and rendered UI easier to follow.

## Core concepts

- **Model:** the application state and the logic that produces state changes.
- **View:** renders the current state and forwards user interactions.
- **Intent:** represents an action or event from the user or UI.
- **Unidirectional flow:** intents are handled by the state/business logic, which produces state for the view to render.

## Tech stack

Kotlin, AndroidX, and Gradle. Open the app module's build files to verify the exact dependency versions used by this sample.

## Run locally

1. Install Android Studio, an Android SDK, and a compatible JDK.
2. Clone the repository:
   ```bash
   git clone https://github.com/nrjaby/MVI.git
   ```
3. Open the project in Android Studio and allow Gradle to sync.
4. Run the `app` configuration on an emulator or Android device.

To build from the command line, run `./gradlew assembleDebug` from the repository root.

## Project structure

The Android application is under `app/`; Gradle wrapper and build configuration are at the repository root. Follow the source packages to trace how intents are translated into state and displayed by the UI.

## Project status

This is an educational sample rather than a production-ready architecture library. Treat the code as a starting point for experimentation and adapt error handling, persistence, testing, and lifecycle behavior before production use.

## Contributing

Issues and pull requests with focused improvements, examples, and documentation are welcome.
