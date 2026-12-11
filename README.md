# Wi-Fi Modes for Android

A native Android app that applies per-Wi-Fi rules for Do Not Disturb and an optional app-blocking Focus Mode. The Android Studio project is in `source/WifiModes/` in the source archive `WifiModes-Android-Project-With-CI.zip`.

## Build on GitHub Actions

Every push to `main` builds a debug APK. Open **Actions → Build Android APK**, then download the `WiFiModes-debug-apk` artifact from the completed run. You can also start a build manually with **Run workflow**.

## Device setup

Designed for Android 13 Go and similar Android versions. DND requires granting Do Not Disturb access. SSID matching requires Location permission and Location services enabled. The built-in Focus feature is a custom Accessibility-based app blocker, not Google's Digital Wellbeing Focus Mode. It requires explicitly enabling the app's Accessibility service and may allow a brief app flash before redirecting to Home.

No root, overlay permission, or factory reset is required. Xiaomi/POCO battery management may require Autostart and No restrictions for reliable background monitoring.

See `WifiModes-Android-Project-With-CI.zip` for the complete source project and detailed setup instructions.