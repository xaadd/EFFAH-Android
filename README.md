# EFFAH Android v0.2

Native Android starter project for the EFFAH personal assistant interface.

## Build from an Android phone (cloud build)
This project includes a GitHub Actions workflow so a Windows PC is not required.

1. Extract this ZIP on your Android phone.
2. In a browser, create a new GitHub repository named `EFFAH-Android`.
3. Upload the **contents** of this folder (including `.github/workflows/build-apk.yml`) to the repository's `main` branch. Ensure hidden folders such as `.github` are included.
4. Open the repository's **Actions** tab and select **Build EFFAH APK**.
5. Tap **Run workflow** if it has not started automatically.
6. When it finishes, open the run and download the `EFFAH-debug-apk` artifact.
7. Extract the downloaded artifact ZIP and install `app-debug.apk`. Android may ask you to allow installation from the browser or file manager you used. Only install the APK you built from your own repository.

## What's in this prototype
- Native Android Activity and custom EFFAH-themed screens.
- Overview, tracking, scanner and fitness sections.
- Speech input using Android's system speech-recognition activity, after microphone permission.
- Text-to-speech using the device's installed voice.
- On-demand last-known location lookup after location permission.
- Local demo commands; no cloud AI service is connected.

## Limitations
- The voice is whichever English voice is installed and selected by Android. A specific female voice is not guaranteed on every device.
- Voice activation is button-based. No always-listening wake word.
- Location shows a recent cached fix; it is not continuous live tracking.
- Other-device tracking, camera scanning, Health Connect, AI backend, account login and sync are not implemented.
- This debug APK is for testing, not Play Store release.

## Technical
- Java Android app (native Android; no PC required for cloud build).
- compileSdk 35, targetSdk 35, minSdk 26.
- Android Gradle Plugin 8.7.3, Gradle 8.9, JDK 17.
