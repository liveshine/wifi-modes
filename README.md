# Wi-Fi Modes for Android · v1.3

A native Android app that applies saved Do Not Disturb (DND) and optional app-blocking preferences when your phone joins a saved Wi-Fi network.

## What's new in v1.3

- Replaced the hand-built screen with Jetpack Compose and Material 3 components.
- Uses Android 12+ dynamic system colors and responsive Material 3 cards, chips, switches and dialogs.
- Added manual DND controls: Off, Priority, Alarms and Total silence.
- Added an **Allow media sounds** switch for Priority-only DND (music, games and navigation).
- Added the same media-audio choice to each saved Wi-Fi rule.
- Kept Google Digital Wellbeing Focus Mode separate from Wi-Fi Modes' optional Accessibility-based app blocker.
- Preserved existing saved network rules and selected apps. Old rules default to allowing media in Priority mode.

## Android support

- Minimum Android: Android 12 (API 31).
- Compile SDK: 34.
- Target SDK: 32, retained for this personal sideload build to avoid introducing Android 13+ notification and foreground-service behavior changes unrelated to the requested features.
- UI: Kotlin, Jetpack Compose, Material 3.

## Do Not Disturb and media sounds

The main screen includes direct DND controls. The app needs **Do Not Disturb access** from Android Settings before it can change the system interruption filter.

The **Allow media sounds** setting controls Android's Priority-mode media category. When enabled, media, game and voice-navigation sounds are included as allowed Priority interruptions; when disabled, that category is removed from the Priority policy. This setting does not mute media when DND is Off, and Total silence remains total silence. Android or an OEM may apply additional audio behavior.

Each saved Wi-Fi rule has its own media setting. When the rule applies a DND mode, Wi-Fi Modes updates the media category and then changes the interruption filter. Other existing Priority policy categories are preserved.

## Wi-Fi rules

- Save one rule per Wi-Fi SSID.
- Per network choose: keep DND as-is, Off, Priority only, Alarms only or Total silence.
- Per network choose whether the app's own Focus blocker should be left alone, switched off or switched on.
- Per network choose whether media sounds may pass Priority-only DND.
- A foreground service monitors network changes; reboot resume is attempted where Android/OEM settings permit.
- When no SSID rule matches, the app leaves the current DND and Focus states unchanged.
- Rules and selected app names stay on the phone. No account or Internet connection is required at runtime.

## Focus Mode distinction

Android does not provide ordinary third-party apps with a supported public API to turn Google's Digital Wellbeing Focus Mode on or off. The **Open Android Digital Wellbeing** button opens that system app when it is installed. You turn Google's Focus Mode on or off there.

Wi-Fi Modes also has its own optional app blocker. When its Accessibility service is enabled, it checks the app package name in a window-change event. If a selected app opens while Wi-Fi Modes Focus is active, the service sends the phone Home. It does not retrieve screen content or text and does not use overlay permission. It is reactive rather than an OS-level lock: an app may flash briefly before the Accessibility event is delivered.

### Android's Restricted setting message

On Android 13 and newer, Android may block Accessibility for an app installed from an APK until you explicitly allow its restricted settings. This is a system security measure, not a missing permission in Wi-Fi Modes. The app cannot enable this protection itself.

1. In Wi-Fi Modes, tap **Set up access** and choose **Open app info**.
2. On the app info screen, tap the three-dot menu.
3. Choose **Allow restricted settings** and confirm with your device PIN, pattern or biometrics.
4. Return to **Settings → Accessibility → Downloaded apps → Wi-Fi Modes**.
5. Enable the Wi-Fi Modes Accessibility service.

Only allow restricted settings when you trust the app and understand what its Accessibility service does. You can leave app blocking unused; Wi-Fi-based DND automation does not require Accessibility.

## Other access required

- **Do Not Disturb access** lets the app change Android's interruption filter and Priority policy.
- **Precise Location permission** and the phone's Location switch let Android reveal the connected Wi-Fi SSID. Wi-Fi Modes does not collect or derive your physical location.
- **Accessibility service** is optional and only needed for Wi-Fi Modes' own app blocker.

## Build the APK without a computer

The repository includes a GitHub Actions workflow at `.github/workflows/android.yml`. It builds a debug APK on each push to `main` and can also be started manually from the **Actions** tab. Open the latest successful **Build Android APK** run, download **WiFiModes-debug-apk**, extract it on Android and install `app-debug.apk`. GitHub retains the artifact for 14 days.

The cloud workflow uses Java 17, Gradle 8.2.1, Android Gradle Plugin 8.2.2, Kotlin 1.9.22 and Android SDK 34. This is a debug sideload APK, not a Play Store release.

## POCO / Xiaomi notes

For background Wi-Fi monitoring, allow Autostart and set battery usage to **No restrictions** where available. OEM battery management can otherwise stop monitoring. Test DND with one network rule before relying on it.
