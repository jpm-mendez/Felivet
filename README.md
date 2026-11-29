<a href="https://github.com/jpm-mendez/Felivet">
  <img src="assets/felinew.svg" width="100%" alt="FeliVet Insight — on-device feline skin screening with YOLOv8 and clinical triage." />
</a>

<div align="center">

**On-device feline skin screening and clinical urgency triage in Flutter**

[Screens](#screens) · [How It Works](#how-it-works) · [Quick Start](#quick-start) · [Limitations](#limitations) · [Contributing](#contributing)

</div>

FeliVet Insight runs an on-device YOLOv8 model to screen cat skin photos for **Scabies**, **Ringworm**, and **Flea Allergy**, then pairs visual findings with optional systemic symptoms to produce a **Stable**, **Moderate**, or **High** urgency summary. Everything runs locally on your phone — no photos are uploaded.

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

1. **Image screening (`assets/best.tflite`)** — YOLOv8 TFLite scans the photo locally for `Scabies`, `Ringworm`, and `Flea Allergy` (`assets/labels.txt`).
2. **Clinical triage** — A deterministic expert system weighs visual evidence strength, condition-specific clinical risk, and any checked systemic symptoms independently.
3. **Output** — Produces a `Stable`, `Moderate`, or `High` urgency card with plain-language reasoning that can be exported as a PDF report.

### Vendored YOLO Decoder Note

The repository vendors `packages/flutter_vision` directly so the Android TFLite decoder patch survives `flutter clean` and `flutter pub get`. It decodes Ultralytics YOLOv8/YOLO11 rows as `[x, y, w, h, class_0, class_1, class_2]` instead of the legacy YOLOv5 objectness format.

## Quick Start

### Download APK (Android)

[![Download APK](https://img.shields.io/badge/Download-FelivetInsight.apk-8B5CF6?style=for-the-badge&logo=android&logoColor=white)](https://drive.google.com/file/d/150_MN2LM-3U2U-kvvrjaPV9O4TnDYOIm/view?usp=sharing)

### Build from Source

**Requirements:** [Flutter SDK](https://docs.flutter.dev/get-started/install) (stable, Dart ≥ 3.11.1), Android Studio or Xcode (or a physical phone with USB debugging), and **Developer Mode** on Windows (`start ms-settings:developers`) for plugin symlinks.

```bash
git clone https://github.com/jpm-mendez/Felivet.git
cd Felivet
flutter pub get
flutter devices
flutter run
```

Or open the folder in **VS Code**, pick your connected phone in the bottom-right device selector, and press **F5**. Grant camera/gallery permissions on first launch.

## Limitations

- **Supported classes only** — Trained exclusively on Scabies, Ringworm, and Flea Allergy; other feline skin conditions are not detected and look-alike lesions may be misclassified.
- **Dataset & photo sensitivity** — Trained on a small curated set; lighting, fur color, and focus affect confidence.
- **Single-image scope** — Evaluates one photo per scan without cloud cross-checking.

## Contributing

1. Fork the repository and create a focused branch (one feature or fix per PR).
2. Run `flutter analyze` and test on a physical device or emulator before opening a PR.
3. Open an issue first for new detection classes, model swaps, or major UI changes.
