# Installation Guide

## Tata Play Binge ADB Enabler

This guide explains how to install and use Tata Play ADB Enabler on a compatible Tata Play Binge+ Android TV Set-Top Box.

### 1. Device Requirements

| Component | Requirement |
|---|---|
| Device | Tata Play Binge+ |
| Model | Technicolor usw4026tat |
| Operating System | Android 11 |
| API Level | 30 |
| Application Version | v5.2 |

Compatibility with other Android TV devices is not guaranteed.

### 2. Download

Download the application APK from the repository's [GitHub Releases](https://github.com/GhostInTheRepo-exe/TataPlay_Binge_ADB_Enabler/releases).

If no release is available, check the repository for the installation package.

### 3. Install the Application

1. Download the APK to your workstation or USB storage.
2. Transfer the APK to your set-top box.
3. Enable installation from the relevant unknown-app source, if required by the device.
4. Open the APK using a compatible file manager.
5. Follow the on-screen installation instructions.

Only install APK files obtained from the official project repository.

### 4. Enable ADB Debugging

1. Launch Tata Play ADB Enabler.
2. Use the **Enable ADB** option.
3. Connect the set-top box to your workstation using a supported USB connection.
4. Verify the connection using the Android Debug Bridge command-line tool.

```bash
adb devices
```

If the device displays an authorization prompt, approve the connection where supported.

### 5. Disable ADB Debugging

1. Open Tata Play ADB Enabler.
2. Select **Disable ADB**.
3. Verify that ADB access is no longer available.

### 6. Reboot Behaviour

ADB is designed to remain disabled by default after a device reboot, according to the project's intended behaviour.

### 7. Troubleshooting

**Device not detected by ADB**

- Check the USB cable and connection.
- Verify that the workstation has ADB installed.
- Try another USB port.
- Check whether the ADB service is enabled on the set-top box.

**Application does not enable ADB**

- Verify device compatibility.
- Restart the application.
- Check whether the required system components are available in the device firmware.

**Installation blocked**

- Verify that the APK is compatible with the device.
- Check the Android security settings for permission to install applications from the selected source.

### 8. Disclaimer

This project is intended for educational purposes, Android development, security research, and device interoperability.

Use it only on hardware you own or are authorized to administer. Enabling debugging can expose device functionality and should be done responsibly.
