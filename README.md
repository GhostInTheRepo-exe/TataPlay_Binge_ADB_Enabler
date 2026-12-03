# TataPlay Binge ADB Enabler

An Android TV utility and technical write-up for toggling Android Debug Bridge (ADB) debugging on the **Tata Play Binge+** Android TV set-top box (**Technicolor `usw4026tat`**, Android 11 / API 30).

## Overview

On the Tata Play Binge+ (`usw4026tat`), the standard **USB Debugging** toggle inside Android Developer Options is greyed out and locked by OEM firmware configuration. This project documents the system IPC mechanism that still manages ADB state on the device and provides a lightweight Android TV app (`com.tataplay.adbtrigger`) to toggle and monitor `Settings.Global.adb_enabled` using a TV remote.

## Features

- **On-demand ADB control:** Toggle ADB debugging ON and OFF with D-pad-friendly buttons.
- **Live status monitoring:** Polls `Settings.Global.adb_enabled` (`1` / `0`) every 2 seconds and verifies toggle actions.
- **Reboot-safe default:** ADB resets to disabled (`0`) after a set-top box reboot.
- **Zero third-party dependencies:** Pure Android SDK `Activity` compiled directly with `javac`, `d8`, `aapt2`, `zipalign`, and `apksigner` (~25 KB APK).

## Target Environment

| Component | Specification |
|---|---|
| Device | Tata Play Binge+ |
| Model | Technicolor `usw4026tat` |
| Operating System | Android 11 (API Level 30) |
| App Package | `com.tataplay.adbtrigger` |
| App Version | 1.0 |

## Repository Layout

```text

├── app/
│   ├── AndroidManifest.xml
│   ├── compile_and_package.py
│   └── src/com/tataplay/adbtrigger/MainActivity.java
├── Installation.md
├── TECHNICAL_DETAILS.md
├── TataPlayAdbTrigger.apk   # Prebuilt v1.0 binary (V1.0 release)
└── LICENSE
```

## Documentation

- **Setup & Usage:** See [Installation.md](Installation.md) for sideloading, **mandatory USB Client mode** setup, USB-A cable connection, and troubleshooting.
- **Architecture & IPC Details:** See [TECHNICAL_DETAILS.md](TECHNICAL_DETAILS.md) for the broadcast gateway, system components, and security notes.

## Building from Source

Requires Python 3, JDK (8+), and an Android SDK installation (`ANDROID_HOME` or `ANDROID_SDK_ROOT` set):

```bash
python3 app/compile_and_package.py
```

The signed APK is written to `dist/TataPlayAdbTrigger.apk` (pass `-o <path>` to customize).

## License & Disclaimer

This is an independent community project and is not affiliated with, endorsed by, or supported by Tata Play, Technicolor, or Google.

This project is intended strictly for educational and research purposes only. Use it only on hardware you own or are explicitly authorized to administer.

Enabling ADB provides access to device debugging capabilities and may expose sensitive system functions. Always disable ADB when it is not in use.
