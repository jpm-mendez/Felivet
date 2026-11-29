<a href="https://github.com/jpm-mendez/Felivet">
  <img src="assets/felinew.svg" width="100%" alt="FeliVet Insight — on-device feline skin screening with YOLOv11 and clinical triage." />
</a>
<p align="center">
  <b>FeliVet Insight</b> uses an on-device <b>YOLOv11</b> model to screen cat skin photos for
  <b>Scabies</b>, <b>Ringworm</b>, and <b>Flea Allergy</b>. It combines the visual findings with
  optional symptoms to give a clear urgency level of <b>Stable</b>, <b>Moderate</b>, or <b>High</b>.
  Everything runs <b>locally on your phone</b>, so no photos are ever uploaded.
</p>

> **Triage aid only, not a medical diagnosis.** Always consult a licensed veterinarian.

## Screens

### Screening & Tracking

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/readme/dashboard.jpg" width="220" alt="Dashboard — camera/gallery upload, systemic symptoms, and Analyze Health button." />
      <br /><sub><b>Dashboard</b><br />Pick a photo via Camera or Gallery, toggle systemic symptoms (Vomiting, Lethargy, Loss of Appetite), and run the scan.</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/readme/result_screen.jpg" width="220" alt="Detection Result — urgency badge, detected area count, clinical risk, and PDF export." />
      <br /><sub><b>Detection Result</b><br />Shows urgency level, detected areas, clinical risk, expandable breakdown, tap-to-enlarge preview, and PDF export.</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/readme/status.jpg" width="220" alt="Status — scan progress over time for the active cat profile." />
      <br /><sub><b>Status</b><br />Tracks scan trends and changes over time for the currently selected cat profile.</sub>
    </td>
  </tr>
</table>

### Cat Profiles, History & Settings

<table>
  <tr>
    <td align="center" width="25%">
      <img src="docs/readme/cat_profile.jpg" width="180" alt="Select cat — bottom sheet to switch or delete cat profiles." />
      <br /><sub><b>Switch Cat</b><br />Keep scans separated per cat from the top-right switcher.</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/readme/cat_profile2.jpg" width="180" alt="Add cat profile — photo, name, and optional breed modal." />
      <br /><sub><b>Add Cat Profile</b><br />Create a profile with photo, name, and optional breed.</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/readme/history.jpg" width="180" alt="Analysis History — saved on-device scan records." />
      <br /><sub><b>History</b><br />Browse or remove past analyses stored locally on device.</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/readme/settings.jpg" width="180" alt="Settings — manage cat profiles, exported PDF reports, and app version." />
      <br /><sub><b>Settings & Reports</b><br />Manage cat profiles and view, share, or delete exported PDFs.</sub>
    </td>
  </tr>
</table>

## How It Works

1. **Image screening (`assets/best.tflite`)** — YOLOv11 TFLite scans the photo locally for `Scabies`, `Ringworm`, and `Flea Allergy` (`assets/labels.txt`).
2. **Clinical triage** — A deterministic expert system weighs visual evidence strength, condition-specific clinical risk, and any checked systemic symptoms independently.
3. **Output** — Produces a `Stable`, `Moderate`, or `High` urgency card with plain-language reasoning that can be exported as a PDF report.

### Vendored YOLO Decoder Note

The repository vendors `packages/flutter_vision` directly so the Android TFLite decoder patch survives `flutter clean` and `flutter pub get`. It decodes Ultralytics YOLO11 rows as `[x, y, w, h, class_0, class_1, class_2]` instead of the legacy YOLOv5 objectness format.

## Quick Start

### Download APK (Android)

[![Download APK](https://img.shields.io/badge/Download-FelivetInsight.apk-8B5CF6?style=for-the-badge&logo=android&logoColor=white)](https://drive.google.com/file/d/150_MN2LM-3U2U-kvvrjaPV9O4TnDYOIm/view?usp=sharing)

Install directly on any Android phone — no build steps needed.

---

### Build from Source

#### Requirements

| Tool | Version | Notes |
|---|---|---|
| [Flutter SDK](https://docs.flutter.dev/get-started/install) | stable channel, **≥ 3.32.x** | Dart SDK `^3.11.1` is bundled |
| [Android Studio](https://developer.android.com/studio) | Ladybug or later | Provides the Android SDK, emulator, and ADB |
| Android SDK | API **35** (compileSdk) | Install via Android Studio → SDK Manager |
| Android NDK | Bundled via Flutter Gradle plugin | No separate install needed |
| Java / JDK | **17** | Android Studio ships Jetbrains Runtime 17; set `JAVA_HOME` if using a system JDK |
| Git | any recent | For cloning and submodule handling |
| Connected Android device **or** emulator | Android 7.0+ (API 24+) | Physical device recommended for camera |

> **Windows only:** Enable [Developer Mode](ms-settings:developers) (`Settings → System → Developer Mode`) before running `flutter pub get` — it is required for Flutter's package symlinks.

---

#### 1. Install Flutter

```bash
# Verify installation
flutter doctor
```

All items under **Flutter**, **Android toolchain**, and **Connected device** must show a green checkmark. If Android Studio is flagged, run:

```bash
flutter doctor --android-licenses   # accept all SDK licenses
```

---

#### 2. Clone and fetch dependencies

```bash
git clone https://github.com/jpm-mendez/Felivet.git
cd Felivet
flutter pub get
```

`flutter_vision` is **vendored locally** at `packages/flutter_vision/` (not fetched from pub.dev). The path dependency in `pubspec.yaml` resolves it automatically — no extra steps needed.

---

#### 3. Connect a device

```bash
flutter devices          # list connected devices / running emulators
adb devices              # alternative: verify ADB sees your phone
```

Enable **USB Debugging** on your phone: `Settings → About phone → tap Build number 7× → Developer Options → USB Debugging`.

---

#### 4. Run in debug mode

```bash
flutter run              # auto-picks the only connected device
flutter run -d <device>  # specify if multiple devices are connected
```

Grant **camera** and **photo library** permissions on first launch. The app will load `assets/best.tflite` and `assets/labels.txt` from the bundle — no network required.

---

#### 5. Build a release APK

```bash
flutter build apk --release
```

Output: `build/app/outputs/flutter-apk/app-release.apk`

> The release build is signed with the debug keystore by default (see `android/app/build.gradle.kts`). For a Play Store submission you would need a proper signing config.

To split by ABI (smaller download size):

```bash
flutter build apk --split-per-abi --release
# produces: app-arm64-v8a-release.apk  app-armeabi-v7a-release.apk  app-x86_64-release.apk
```

---

#### VS Code workflow

1. Open the `Felivet/` folder in VS Code.
2. Install the **Flutter** and **Dart** extensions.
3. Select your connected device in the status bar (bottom-right).
4. Press **F5** to launch in debug mode, or run **Flutter: Run** from the command palette.

---

#### Key project files

```
Felivet/
├── assets/
│   ├── best.tflite          # YOLOv11 TFLite model
│   └── labels.txt           # class names: Scabies, Ringworm, Flea Allergy
├── lib/                     # Dart source
│   └── main.dart
├── packages/
│   └── flutter_vision/      # vendored — patched TFLite decoder for YOLO11 row format
├── android/
│   └── app/build.gradle.kts # compileSdk, minSdk, NDK, coreLibraryDesugaring
└── pubspec.yaml             # Dart ^3.11.1, all pub.dev dependencies
```

## Limitations

- **Supported classes only** — Trained exclusively on Scabies, Ringworm, and Flea Allergy; other feline skin conditions are not detected and look-alike lesions may be misclassified.
- **Dataset & photo sensitivity** — Trained on a small curated set; lighting, fur color, and focus affect confidence.
- **Single-image scope** — Evaluates one photo per scan without cloud cross-checking.

## Contributing

1. Fork the repository and create a focused branch (one feature or fix per PR).
2. Run `flutter analyze` and test on a physical device or emulator before opening a PR.
3. Open an issue first for new detection classes, model swaps, or major UI changes.
