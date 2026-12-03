# Installation & Usage Guide

This guide explains how to install and use **Tata Sky ADB Enabler** on a compatible Tata Sky Binge+ Android TV set-top box.

## 1. Requirements

- **Device:** Tata Sky Binge+ (`Technicolor usw4026tat`, Android 11 / API 30)
- **Hardware:**
  - A USB flash drive (for initial sideloading)
  - A **USB-A male-to-male cable** to connect the set-top box to your workstation
- **Workstation:** Android Platform Tools (`adb`) installed

> **Note:** Wireless Debugging is omitted by the OEM firmware on this device, so ADB requires a wired USB connection.

## 2. Obtain the APK

Download `TataPlayAdbTrigger.apk` from [GitHub Releases](https://github.com/GhostInTheRepo-exe/TataPlay_Binge_ADB_Enabler/releases) (or from the repository root), or build it from source using `python3 app/compile_and_package.py`.

You can verify the prebuilt `v1.0` APK checksum (`V1.0` release) before installing:

```bash
sha256sum TataPlayAdbTrigger.apk
# Expected: a7bf925983379691b5db39a578aa99a343cc8ed2478978c84d3f83bce067e65b
```

## 3. Sideload the Application

1. Copy `TataPlayAdbTrigger.apk` onto a USB flash drive.
2. Plug the flash drive into the set-top box (while USB mode is still in its default **Host** mode).
3. Open a file manager on the set-top box, select `TataPlayAdbTrigger.apk`, and grant *Install unknown apps* permission if prompted (`Settings -> Device Preferences -> Security & restrictions -> Unknown sources`).
4. Complete the installation.

## 4. Enable Developer Options & Switch USB Mode to Client

By default, the USB port operates in **Host** mode (for flash drives). You must switch it to **Client** mode before your PC can detect the set-top box over ADB:

1. If **Developer Options** is not yet visible, go to **Settings -> Device Preferences -> About** and click **Build** 7 times until *"You are now a developer!"* appears.
2. Open **Settings -> Device Preferences -> Developer Options**.
3. Locate **Change USB Mode** and set it to **Client** (`persist.sys.usb.config.mode = client`).

*(If you need to read USB flash drives again later, switch **Change USB Mode** back to **Host**.)*

## 5. Enable ADB & Connect to Your PC

1. Launch **Tata Sky ADB Enabler** from the app drawer.
2. Select **1. Force ADB ON** using the remote D-pad.
3. Verify the live status banner updates to `SYSTEM ADB: ENABLED (1)`.
4. Connect the your PC and the set-top box.
5. On your PC, run:

```bash
adb devices
```

6. Approve the **Allow USB debugging** RSA key prompt on the TV screen (check *Always allow from this computer* if desired).

## 6. Disable ADB & Reboot Behaviour

- Select **2. Force ADB OFF** inside the app when you are done debugging.
- On reboot, `Settings.Global.adb_enabled` resets to `0` (disabled) by default, so you must re-enable it via the app after a restart if needed.

## 7. Troubleshooting

- **`adb devices` shows nothing:**
  - Confirm **Change USB Mode** is set to **Client** (Step 4), not **Host**.
  - Verify the live badge in the app reads `SYSTEM ADB: ENABLED (1)`.
  - Ensure you are using a data-capable USB-A male-to-male cable (not a charge-only cable) and try another USB port on the PC.
- **App dispatches broadcast but `adb_enabled` stays `0`:**
  - Confirm you are running compatible firmware on `usw4026tat` and that the operator launcher (`tv.accedo.studio.paytv.tatasky`) has not been disabled or removed.
- **Installation blocked:**
  - Enable *Install unknown apps* permission for your file manager in Android Security settings.

## 8. Disclaimer

This is an independent community project and is not affiliated with, endorsed by, or supported by Tata sky/play, Google.

This project is intended strictly for educational and research purposes only. Use it only on hardware you own or are explicitly authorized to administer.

Enabling ADB provides access to device debugging capabilities and may expose sensitive system functions. Always disable ADB when it is not in use.
