# Workout Logs

An Android application for tracking workout activities and progress.

## Project Structure

```
workoutLogs/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/workoutlogs/
│   │       │   └── MainActivity.kt
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   │   └── activity_main.xml
│   │       │   ├── values/
│   │       │   │   ├── strings.xml
│   │       │   │   ├── colors.xml
│   │       │   │   └── themes.xml
│   │       │   └── mipmap/
│   │       └── AndroidManifest.xml
│   ├── build.gradle
│   └── proguard-rules.pro
├── gradle/
│   └── wrapper/
│       └── gradle-wrapper.properties
├── build.gradle
├── settings.gradle
├── gradle.properties
├── .gitignore
└── README.md
```

## Requirements

- Android Studio Hedgehog | 2023.1.1 or later
- JDK 8 or higher
- Android SDK with minimum API level 24 (Android 7.0)
- Gradle 8.2

## Setup Instructions

1. Clone this repository
2. Open the project in Android Studio
3. Let Gradle sync the project
4. Run the app on an emulator or physical device

## Build Configuration

- **Compile SDK**: 34
- **Min SDK**: 24 (Android 7.0)
- **Target SDK**: 34
- **Language**: Kotlin

## Dependencies

- AndroidX Core KTX
- AppCompat
- Material Design Components
- ConstraintLayout
- JUnit (for testing)
- Espresso (for UI testing)

## License

This project is open source and available for personal and educational use.
