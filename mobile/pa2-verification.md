# Flutter client (Android first)

The Android project files are generated locally. Run these commands from `mobile/`:

```bash
flutter create --platforms=android --project-name fraud_check .
flutter pub get
flutter test
flutter run                       # emulator, API on the same computer (10.0.2.2:8000)
flutter run --dart-define=API_BASE_URL=http://<computer-ip>:8000   # physical phone
```

## Verification — 27 Dec 2026

All 3 Flutter widget tests passed on Windows with Flutter 3.50.4 and Dart 3.14.4.

Four manual checks passed on the Android 16 (API 36) emulator:

- D-01 (Russian): the app returned high risk and explained the detected indicators.
- D-02 (Kazakh): the app returned high risk and displayed the explanation in Kazakh.
- Empty input: the app displayed a validation message.
- API stopped: the app displayed a connection error and kept the entered text.

A release build must use HTTPS (NFR-02).