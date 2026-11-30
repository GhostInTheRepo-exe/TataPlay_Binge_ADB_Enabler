# Technical Details

## 1. Problem Summary

On the Tata Play Binge+ (`Technicolor usw4026tat`, Android 11 / API 30), the standard **USB Debugging** toggle in Android TV Settings (`Developer Options`) is disabled in the UI so users cannot toggle `Settings.Global.adb_enabled` directly. Additionally, the OEM firmware omits Wireless Debugging (`adb` over Wi-Fi pairing).

At the same time, the device's system software still exposes an internal control path used by the operator launcher and Technicolor's privileged ADB enabler service for diagnostics/provisioning.

## 2. System Components & IPC Mechanism

| Component | Package / Identifier | Role |
|---|---|---|
| Operator Launcher | `tv.accedo.studio.paytv.tatasky` | Receives launcher control broadcasts and forwards privileged commands |
| Privileged ADB Enabler | `com.technicolor.tv.settings.device.adbenabler` | System/privileged component responsible for toggling ADB |
| Global Setting | `Settings.Global.ADB_ENABLED` (`adb_enabled`) | Reflects live ADB daemon state (`1` = enabled, `0` = disabled) |
| USB Role Property | `persist.sys.usb.config.mode` | Controls USB port role (`host` for USB drives, `client` for PC ADB) |

### Broadcast Contract

`MainActivity` toggles ADB without requiring root or special permissions in its own manifest by sending an explicit broadcast to the operator launcher gateway:

- **Action:** `tv.accedo.studio.paytv.tatasky.LAUNCHER_ACTION`
- **Target Package:** `tv.accedo.studio.paytv.tatasky`
- **Extras:**
  - `LauncherControlActionParams`: `"ADB_TOGGLE"`
  - `extraParams`: `"{\"enableAdb\":true}"` or `"{\"enableAdb\":false}"`
  - `requestID`: `"adb_trigger_<timestamp>"`

As a best-effort fallback, the app also dispatches the direct Technicolor platform broadcast:

- **Action:** `technicolor.intent.action.DEVELOPER_ENABLE`
- **Target Package:** `com.technicolor.tv.settings.device.adbenabler`
- **Extra:** `toggle_value` (`boolean`)

## 3. Application Architecture (`com.tataplay.adbtrigger`)

- **UI (`MainActivity.java`):** Built programmatically using core Android views (`LinearLayout`, `ScrollView`, `Button`, `TextView`) with no AndroidX or Leanback support-library dependencies, keeping the APK minimal (~25 KB).
- **D-Pad Support:** Declares `LEANBACK_LAUNCHER` in `AndroidManifest.xml`, sets `android:required="false"` on `leanback` and `touchscreen` features, and applies a `StateListDrawable` + focus listener for clear remote-control focus highlighting.
- **Confirmation & Verification:** Sends an initial broadcast, repeats a confirmation pulse after 500 ms (in case the target receiver is cold-started), and reads `Settings.Global.getInt(getContentResolver(), Settings.Global.ADB_ENABLED, -1)` at 900 ms (plus 2-second polling while resumed) to report actual system state.
- **Runtime Device Info:** Reads `Build.MANUFACTURER`, `Build.MODEL`, `Build.VERSION.RELEASE`, `Build.VERSION.SDK_INT`, and `Build.VERSION.SECURITY_PATCH` dynamically.

## 4. Build Pipeline (`app/compile_and_package.py`)

Instead of a full Gradle project, the app builds directly against the Android SDK command-line tools:

1. `javac --release 8` compiles `MainActivity.java` against `android.jar`.
2. `d8` converts `.class` bytecode into `classes.dex`.
3. `aapt2 link` packages `AndroidManifest.xml` into `intermediate.apk`, and `classes.dex` is added to the archive.
4. `zipalign -p 4` aligns the archive.
5. `apksigner` signs the APK with a locally generated debug keystore (`app/debug.keystore`, ignored by git).

## 5. Security Considerations & Limitations

- **ADB Authorization:** Even after ADB is enabled (`adb_enabled = 1`), connecting from a workstation still triggers Android's standard RSA key confirmation dialog on the TV screen.
- **USB Role Switching:** Enabling ADB does not switch the USB controller out of `host` mode; `Change USB Mode` -> `Client` must still be selected in Developer Options for wired host-to-PC communication.
- **Reboot Persistence:** ADB defaults back to `0` on reboot.
- **Firmware Dependency:** Relies on OEM receiver actions in `tv.accedo.studio.paytv.tatasky` / `com.technicolor.tv.settings.device.adbenabler`; future OTA firmware updates could restrict or remove these receivers.
- **Security Hygiene:** Disable ADB when finished (`2. Force ADB OFF`), only authorize trusted workstations, and do not leave `adb_enabled = 1` permanently.
