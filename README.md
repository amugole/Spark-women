# Spark Women — Android Safety Application

Spark Women is a Java-based Android safety application project developed using Android Studio. The uploaded source includes activities for the main screen, emergency-contact registration, splash screen, and a background service that listens for a shake gesture and sends an SOS SMS containing the device's last known location.

## Features represented in the uploaded source

- Register and save an emergency contact number using Android SharedPreferences.
- Start a foreground service that listens for a device shake.
- Send an SOS text message to the saved contact when a shake is detected.
- Include a Google Maps location link based on the device's last known location.
- Start and stop the safety service from the main screen.

These are descriptions of the checked-in source code; the project has not yet been built or tested on a device as part of this repository review.

## Technology

- Java
- Android SDK / Android Studio
- Android foreground services
- Google Play Services Location
- Shake Detector library
- Android SMS and location permissions

## Files currently uploaded

The repository currently contains these Java source files and Android configuration/assets at the repository root:

- `MainActivity.java`
- `RegisterNumberActivity.java`
- `SplashScreen.java`
- `ServiceMine.java`
- `AndroidManifest.xml`
- `build.gradle`, `settings.gradle`, `gradle.properties`
- `gradlew`, `gradlew.bat`
- `proguard-rules.pro`
- Image assets: `img1.jpeg`, `img2.jpeg`, `img3.jpeg`, `img4.jpeg`, `womenSafety.png`

## Current repository limitation

The source files have been uploaded, but the repository currently does not preserve the standard Android Studio module structure. In particular, the configured `:app` module directory and its required resources are not present in the repository tree.

To make this a reproducible Android Studio project, restore the original module structure, including:

- `app/build.gradle`
- `app/src/main/AndroidManifest.xml`
- `app/src/main/java/com/tanya0201/wsafety/` (Java source files)
- `app/src/main/res/layout/` (layouts referenced by the activities)
- `app/src/main/res/drawable/` and `mipmap/` (referenced image and launcher resources)
- `app/src/main/res/values/` (strings, themes, and other values)
- `gradle/wrapper/` (Gradle wrapper configuration and JAR)

The current `settings.gradle` includes an `:app` module, while the checked-in `build.gradle` contains application-module configuration at the repository root. This needs to be reconciled when restoring the project layout.

## Run the project

Open the restored project root in Android Studio, allow Gradle to sync, then build and run on an Android device. Runtime testing should verify permission handling, foreground-service behavior, shake detection, SMS delivery, and location availability.

**Safety note:** This project sends SMS messages and accesses location. Test only with a contact who has agreed to receive test messages. Last-known location may be unavailable or stale; do not rely on this application as the sole means of emergency assistance.

## Author

**Amruta Gole** · [GitHub](https://github.com/amugole)
