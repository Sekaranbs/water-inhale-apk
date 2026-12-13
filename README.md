# Water Inhale Monitor — Android MQTT Dashboard (APK Only)

This folder contains the **Flutter Android app** (`mobile_app/`) and an automated **cloud APK build workflow** (`.github/workflows/build-apk.yml`) for your ESP32 Wi-Fi + MQTT project.

You write your own **C / C++ program** on your ESP32 in your IDE, and this app connects over Wi-Fi + MQTT to display live readings and send commands.

---

## 1. MQTT Contract for Your C Program

Connect your ESP32 C program to an MQTT broker (for quick testing, the app defaults to `broker.hivemq.com` on port `1883`, and you can change the broker IP/host, port, TLS, username, password, and Device ID inside the app's **Settings** gear icon).

With default Device ID `esp32_01`:

### Topics Your ESP32 Publishes
1. **`water_tracker/esp32_01/status`** *(recommended with MQTT Last Will & Testament, retained)*
   - Payload: `"online"` when connected, `"offline"` on disconnect.
2. **`water_tracker/esp32_01/telemetry`** *(JSON string)*
   ```json
   {
     "tof_mm": 64,
     "water_level_pct": 72,
     "volume_ml": 360,
     "session_total_ml": 1250,
     "goal_ml": 2000,
     "tilt_deg": 42.5,
     "state": "inhaling",
     "oled_enabled": true
   }
   ```
   - `state` values recognized by the app: `"idle"`, `"tilted"`, or `"inhaling"`.

### Topic Your ESP32 Subscribes To (Optional Controls)
3. **`water_tracker/esp32_01/command`** *(published by buttons in the APK)*
   - `{"cmd":"set_oled","enabled":true}`
   - `{"cmd":"calibrate_full"}`
   - `{"cmd":"calibrate_empty"}`
   - `{"cmd":"reset_total"}`
   - `{"cmd":"set_goal","goal_ml":2500}`

---

## 2. Procedure to Create the `.apk` File

Choose **either** Option A (easiest—no heavy SDK installs on your PC) or Option B (build locally on Windows).

### Option A: Cloud APK Build via GitHub Actions (Recommended, Zero Local SDK Needed)
1. Create a free account at <https://github.com> and create a **New repository** (e.g., `water-inhale-apk`).
2. Upload the contents of `C:\Users\Sekaran\.gemini\antigravity\scratch\water_inhale_mqtt` to that repository (including the hidden `.github` folder, `mobile_app`, and `README.md`).
3. On GitHub, open the **Actions** tab → click **Build Android APK** → click **Run workflow** (or it runs automatically on push).
4. Wait ~3–4 minutes for the green checkmark, open the finished run, and download **`water-inhale-dashboard-apk`** under **Artifacts**.
5. Unzip it to get **`app-release.apk`**, transfer it to your Android phone, and tap it to install.

### Option B: Build Locally on This Windows PC
1. **Install Git, Android Studio, and Flutter** (run in PowerShell or use their installers):
   - Git: <https://git-scm.com/download/win>
   - Android Studio: <https://developer.android.com/studio> (open once, complete the Standard Setup Wizard, and install **Android SDK Command-line Tools (latest)** from **SDK Manager → SDK Tools**).
   - Flutter SDK: <https://docs.flutter.dev/get-started/install/windows/mobile> (extract to `C:\src\flutter` and add `C:\src\flutter\bin` to your Windows **Path**).
2. Open a new PowerShell window and accept Android licenses:
   ```powershell
   flutter doctor --android-licenses
   flutter doctor
   ```
3. Generate the Android wrapper and build the release `.apk`:
   ```powershell
   cd C:\Users\Sekaran\.gemini\antigravity\scratch\water_inhale_mqtt\mobile_app
   flutter create --platforms=android .
   flutter pub get
   flutter build apk --release
   ```
4. Your installable APK will be created at:
   ```text
   C:\Users\Sekaran\.gemini\antigravity\scratch\water_inhale_mqtt\mobile_app\build\app\outputs\flutter-apk\app-release.apk
   ```

---

## 3. Testing the APK on Your Phone
1. Install `app-release.apk` on your Android phone (enable *Install unknown apps* if Android asks).
2. Tap **Demo** in the top-right corner of the app to verify the UI and animated readings immediately without hardware.
3. Tap the **Settings** gear icon to enter your MQTT broker IP/host, port, credentials (if any), and Device ID, then tap **Save & Connect**.
