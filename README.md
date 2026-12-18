# 🚨 Spark Women — Android Safety Application

**A mobile safety project focused on helping users send emergency alerts to trusted contacts.**

## 💜 About the Project

Spark Women is an Android application project built with Java. Its source code includes emergency-contact management, a foreground location service, shake detection, and SOS messaging functionality.

## ✨ Features

- 🚨 **SOS alerts:** Send an emergency message to a saved contact.
- 📳 **Shake detection:** Use a shake gesture to trigger the alert flow.
- 📍 **Location sharing:** Include a map link based on the device's last known location.
- 📱 **Emergency contact setup:** Save the contact number used by the alert flow.

## 🛠️ Technologies

- Java
- Android SDK
- Google Play Services Location
- Android foreground services
- SMS and location permissions
- Shake Detector library

## 📂 Repository Status

The Java source files and several project configuration and image files are present in this repository. However, the project is not currently arranged as a complete standard Android app module: `settings.gradle` includes `:app`, while the application-level Gradle configuration and Java files are currently at the repository root.

The Android resource files (such as layouts, drawable assets, and values) and the Gradle wrapper structure also need to be checked/restored in their expected locations before the project can be reliably built in Android Studio.

**Build status:** Not yet verified. This repository should not be considered a confirmed runnable build until the Android project structure is repaired and a successful build is recorded.

## 🚀 Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/amugole/Spark-women.git
   ```

2. Open the project folder in Android Studio.
3. Restore the standard `app/src/main/` structure and required Android resources.
4. Ensure the Gradle files and wrapper are correctly placed.
5. Sync Gradle, then build and test on an emulator or Android device.

## ⚠️ Safety Note

Location sharing may use the device's last known location, which can be outdated. Test SMS functionality only with a consenting contact. This educational project should not be relied on as the sole method of obtaining emergency help.

## 👩‍💻 Author

**Amruta Gole** · [GitHub](https://github.com/amugole)
