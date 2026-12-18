# Spark Women — Android Safety Application

Spark Women is an Android application project developed with Java and Android Studio. Its intended purpose is to help users send emergency alerts to trusted contacts and share their last known location.

## Intended functionality

The original project description identifies the following features:

- Shake-based SOS activation.
- Emergency messages to registered contacts.
- Sharing the device's last known location.
- Firebase Authentication and Realtime Database integration.

These are project-described features; the source code for the Android app is not currently present in this repository, so the implementation has not been independently verified here.

## Technology stack

- Java
- Android Studio
- Firebase Authentication
- Firebase Realtime Database
- Android location services

## Repository status

**This repository is currently incomplete and is not buildable as-is.** It contains top-level Gradle configuration files, but the Android application module referenced by `settings.gradle` (the `app/` directory, including its module build file, manifest, Java source, and resources) is missing.

The complete Android Studio project needs to be added before these setup instructions can be used to build and run the application.

## Expected project structure

Once the full application module is restored, the repository should contain a structure similar to:

```text
Spark-women/
├── app/
│   ├── build.gradle
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           ├── java/
│           └── res/
├── gradle/
│   └── wrapper/
├── .gitignore
├── build.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
├── settings.gradle
└── README.md
```

This is the expected structure, not a claim that all listed files are currently present.

## Setup requirements

After the complete Android project has been added:

1. Clone this repository:
   ```bash
   git clone https://github.com/amugole/Spark-women.git
   ```
2. Open the project folder in Android Studio.
3. Configure Firebase using your own Firebase project and a locally supplied `google-services.json`, if required by the app.
4. Allow Gradle to sync, then build and run on an emulator or Android device.

Do not commit local machine configuration such as `local.properties` or private credentials.

## Author

**Amruta Gole**  
GitHub: [@amugole](https://github.com/amugole)

---

*The repository will be updated with screenshots, verified build instructions, and implementation details once the complete Android source module is restored.*
