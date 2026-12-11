# HR Onboarding Document Check Flutter Dart, a small integration example

> Match a new hire's selfie to the identity document during onboarding.

**Engine:** Flutter plugin, on device  
**Deployment:** Offline on device  
**Language:** Dart  
**SDK repo:** [Face-Recognition-SDK-Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter)

## How it works

```
Camera  ->  App (Dart)  ->  FaceOnLive engine on device  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Run it

1. Run `flutter pub get`.
2. Point the `face_recognition_sdk` path dependency at the plugin.
3. Run `flutter run` on an Android or iOS device.

## Troubleshooting

- **Activation fails.** Licenses are bound to the app ID or bundle ID. Check that the key was issued for this app.
- **UI freezes.** Run engine calls on a background thread, never the main thread.

## Files

- `lib/main.dart`
- `lib/checker.dart`
- `pubspec.yaml`

## About the use case

HR teams verify right-to-work checks in one step. Keep the process consistent for every new hire.

## Notes

Keep your license key out of commits. If you improve the glue code, a pull request is welcome.
