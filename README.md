# Wi-Fi Modes for Android

Wi-Fi-triggered automation for Android. Create rules for saved Wi-Fi network names (SSIDs) and choose what happens to Do Not Disturb (DND) and the app's built-in Focus blocker when the phone joins that network.

## Version 1.1 fixes

- Declares Android's Do Not Disturb policy-access permission, so Wi-Fi Modes appears in Android's DND access list.
- Reads Wi-Fi SSIDs through an Android 12+ location-aware network callback, avoiding the default SSID redaction.
- Requests Coarse and Fine Location together and explains that **Precise** Location plus the device Location toggle are needed for SSID matching.
- The Refresh button re-registers the Wi-Fi callback to read the currently connected network.

## Features

- Multiple Wi-Fi network rules.
- Apply or clear Android Do Not Disturb when a matching network connects.
- Optional app-blocking Focus Mode powered by an Accessibility service.
- Persistent foreground Wi-Fi monitor and reboot receiver.
- No root, overlay permission, or factory reset required.

**Focus Mode note:** Android does not provide a supported public API for third-party apps to switch Google Digital Wellbeing Focus Mode. This app instead provides its own Accessibility-based blocker. It can redirect selected apps to Home; a brief app flash may occur before interception.

## Build the APK on GitHub (no computer needed)

A push to `main` starts a GitHub Actions build automatically. You can also start one from the Actions tab.

1. Open the **Actions** tab.
2. Select **Build Android APK** and open its latest successful run.
3. Download the **WiFiModes-debug-apk** artifact.
4. Extract the downloaded artifact ZIP, then tap `app-debug.apk` on your Android phone to install it.

The complete Android source is archived as base64 chunks in `source/v1.1/`; the workflow restores it before compiling. The APK is a debug build for sideloading, not a Play Store release.

## First-run setup

- Grant **Do Not Disturb access** in Android's special access settings.
- Grant **Precise Location** (not Approximate) and enable the phone's Location setting so Android can reveal the connected Wi-Fi SSID.
- Enable the app's Accessibility service only if you want its Focus blocker.
- On Xiaomi/POCO, allow Autostart and set battery use to No restrictions where available, to help the background monitor stay alive.

The app is intended for Android 13 Go and similar devices. Actual background reliability depends on the device manufacturer's power-management settings.
