# Selfie check for KYC in Flutter

Here is a Flutter project in Dart that handles this case. Matches a new customer's selfie against the ID photo at signup.

The user takes a selfie, we compare it with the document photo and store only the score.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Gotchas

The gallery lives on the device, so enrolled faces are gone after an uninstall.

Not production code. Review the thresholds before you ship anything.
