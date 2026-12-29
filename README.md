# BatteryGuard — Phone Battery Monitor

BatteryGuard is a Flutter app for monitoring live battery level, battery-side power, and device-reported battery health information.

## Screenshots

| Dashboard | Battery health |
| --- | --- |
| ![BatteryGuard dashboard](screenshots/01-dashboard.png) | ![Battery health screen](screenshots/02-battery-health.png) |

## Features

- **Live dashboard** with the current battery level and battery-side power readings
- **Battery health screen** that shows a health assessment based on what the device reports
- **History tracking** for power and health readings (see `lib/services`)
- **Settings** for light or dark theme, animations on or off, and °C or °F temperature units
- **Android battery details** read through a native Kotlin platform channel that listens to Android's `BatteryManager`

## Tech stack

- [Flutter](https://flutter.dev) with Material 3 (Dart SDK `^3.13.4`)
- [`battery_plus`](https://pub.dev/packages/battery_plus) for battery information
- Kotlin (`MainActivity.kt`) for the Android battery-details channel

## Getting started

### Prerequisites

- A Flutter SDK that includes Dart `^3.13.4` (see `pubspec.yaml`)
- An Android device or emulator. Android is the primary target because the detailed readings come from Android APIs. The other platform folders are standard Flutter scaffolding.

### Run the app

```bash
git clone https://github.com/Shujaa396/BatteryGuard.git
cd BatteryGuard
flutter pub get
flutter run
```

### Test and build

```bash
flutter test
flutter build apk --release
```

## Project structure

```text
lib/
  main.dart            App entry point, theme and settings state
  screens/             Dashboard (battery_home) and battery health screen
  widgets/             Battery card, indicator, power monitor and settings sheet
  services/            Device battery details and power/health history stores
  models/              Health assessment, health record and power record models
android/               Android project, including the native battery channel
test/                  Widget tests
screenshots/           README images
```

## Notes

Battery details such as health and temperature depend on what each device and Android version reports, so some values may be unavailable on certain phones.

## License

Released under the [MIT License](LICENSE).
