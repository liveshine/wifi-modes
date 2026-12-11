# Wi-Fi Modes for Android

A native Android app that applies per-Wi-Fi preferences for Do Not Disturb (DND) and its optional Focus blocker.

## v1.2 changes

- Redesigned with a cleaner, more minimal interface: a current-network panel, a single automation control, compact Wi-Fi rules, a Focus section and small permission statuses.
- The Focus setup flow now explains Android's **Restricted setting** protection and opens the app's App info page to help you allow it explicitly.
- The Accessibility-service disclosure states what it checks and what it does not access.

## Features

- Multiple saved Wi-Fi network rules.
- DND actions: keep as-is, off, priority only, alarms only or total silence.
- Optional app-blocking Focus Mode using Accessibility.
- Foreground Wi-Fi monitor and reboot receiver.
- Rules and selected apps stay on the phone. No root, overlay permission or factory reset.

**Focus Mode distinction:** Android does not provide third-party apps with a supported public API to switch Google's Digital Wellbeing Focus Mode. Wi-Fi Modes uses its own optional Accessibility-based blocker. It checks the foreground app's package name and sends selected apps back to Home while Focus is active. It does not read screen text or retrieve window content; an app may appear briefly before interception.

## Android 13+ Accessibility restriction

When an app is installed from an APK, Android may block its Accessibility service until you explicitly allow restricted settings. This is Android's security protection; Wi-Fi Modes cannot grant it silently.

1. In the app, tap **Set up access** → **Open app info**.
2. Tap the three-dot menu on the App info screen.
3. Choose **Allow restricted settings** and confirm your phone lock.
4. Return to **Settings → Accessibility → Downloaded apps → Wi-Fi Modes** and enable the service.

Only approve this when you trust the app and understand its Accessibility function. Focus is optional; DND automation does not require Accessibility.

## First-run setup

- Grant **Do Not Disturb access** for automatic DND changes.
- Grant **Precise Location** and turn on Location so Android can reveal the connected Wi-Fi SSID. Wi-Fi Modes does not collect or derive your physical location.
- Enable Accessibility only when using the app's own Focus blocker.
- On Xiaomi/POCO, allow Autostart and use **No restrictions** battery mode where available.

When no network rule matches, current DND and Focus states are left unchanged.

## Build without a computer

GitHub Actions automatically builds a debug APK on each push to `main`. Open [Actions](https://github.com/liveshine/wifi-modes/actions), select the latest successful **Build Android APK** run, and download the **WiFiModes-debug-apk** artifact. Extract it on Android and install `app-debug.apk`. Artifacts are retained for 14 days.

The cloud workflow uses Java 17, Gradle 8.2.1, Android Gradle Plugin 8.2.2 and SDK 34. The APK is a debug sideload build, not a Play Store release.

See the in-app help and project README for additional setup details.
