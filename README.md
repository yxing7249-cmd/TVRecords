# TVRecords Android 9 compatibility build

This repository is intended for the Android 9 / Android TV compatibility build.

## Target
- Android 6.0+ (minSdk 23)
- Android 9 / API 28 compatible
- Android TV remote-control friendly UI
- Recordings saved to Movies/TVRecords

## Android 9 audio limitation
Android 9 does not provide the public app-level playback-capture API. Microphone recording is supported; internal system audio capture is not. Choose microphone or mute.

## Build
The GitHub Actions workflow builds a debug APK and publishes it as an Actions artifact once the Android project source is present.
