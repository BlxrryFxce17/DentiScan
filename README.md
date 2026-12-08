<div align="center">
  <img src="https://raw.githubusercontent.com/BlxrryFxce17/DentiScan/main/assets/icon/app_icon.png" alt="DentiScan logo" width="80" height="80" />
  <h1>DentiScan</h1>
  <p>A Flutter prototype for turning dental document images into editable, structured records and PDF exports.</p>
  <p>
    <a href="https://blxrryfxce17.github.io/DentiScan/"><img src="https://img.shields.io/badge/Live_Demo-111827?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="Live Demo" /></a>
    <a href="https://github.com/BlxrryFxce17/DentiScan/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/Android_Release-16794A?style=for-the-badge&amp;logo=android&amp;logoColor=white" alt="Android Release" /></a>
    <a href="#getting-started"><img src="https://img.shields.io/badge/Getting_Started-0D9488?style=for-the-badge" alt="Getting Started" /></a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&amp;logo=flutter&amp;logoColor=white" alt="Flutter" />
    <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&amp;logo=dart&amp;logoColor=white" alt="Dart" />
    <img src="https://img.shields.io/badge/Hive-B45309?style=for-the-badge" alt="Hive" />
    <img src="https://img.shields.io/badge/ML_Kit-1967D2?style=for-the-badge&amp;logo=google&amp;logoColor=white" alt="ML Kit" />
  </p>
</div>

---

## Overview
DentiScan combines OCR, a side-by-side review editor, and on-device record storage. It is a portfolio prototype for document processing, not a validated clinical system. Use synthetic documents in the demo. Do not upload patient records, prescriptions, or other identifying information.

## Features
- Import an image from a camera, gallery, or file picker where supported.
- Combine outputs from Gemini Vision and Mistral Pixtral, with single-provider fallback. The supported native build can use on-device ML Kit for offline text recognition.
- Review the original image alongside editable extracted fields, an FDI tooth chart, and an INR cost breakdown.
- Group visits into local records, track balances, and generate a PDF after review.

## How it works
Image intake → preprocessing → OCR → parsing and reconciliation → review → local Hive storage or PDF export.

| Area | Role |
| --- | --- |
| `lib/core/` | Image processing, dental constants, PDF export, and theme |
| `lib/models/` | Record, tooth procedure, and prescription item schemas |
| `lib/services/` | OCR providers, parsing, consensus, and persistence |
| `lib/presentation/` | Image preview, review editor, tooth chart, and record screens |
| `test/` | Parser, reconciliation, and widget tests |

## Getting started
Use a Flutter SDK that includes Dart 3.13.2 or a compatible later Dart 3 release, as declared in [`pubspec.yaml`](pubspec.yaml). Install Android tooling for a native build or Chrome for web development.

```bash
git clone https://github.com/BlxrryFxce17/DentiScan.git
cd DentiScan
flutter pub get
flutter run -d chrome
```

For an Android device or emulator, use `flutter run`. For a release APK:

```bash
flutter build apk --release --shrink --obfuscate --split-debug-info=./debug_info
```

The APK is written to `build/app/outputs/flutter-apk/app-release.apk`. A prebuilt APK is listed under [Releases](https://github.com/BlxrryFxce17/DentiScan/releases).

## Checks
```bash
flutter test
flutter analyze
```

With a synthetic image, verify the preview, review and edit one extracted field, change a cost, and export a PDF. The balance calculation subtracts insurance and advance payment from the procedure total.

## Data handling and limitations
- Records are stored locally in Hive. Turning on a cloud OCR provider sends the selected image to that provider for processing; local storage alone does not make cloud OCR private.
- API keys belong in private development or server-side configuration. Do not commit secrets or distribute builds with embedded API keys.
- OCR can miss handwriting and misread fields. Review all extracted data before using or sharing any output. The web and Android builds do not have identical device capabilities.
