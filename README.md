# Battery Alert (Android)

A native Android app written in Kotlin. It monitors the battery while its foreground service is running and plays a short alert when the battery reaches the selected threshold while the phone is unplugged.

## Features

- Preset thresholds: 10%, 15%, 20%, 25%, 30%; custom threshold from 1% to 99%.
- Choose a system alarm, notification, or ringtone sound.
- Test the selected sound.
- Alert duration: 5 or 10 seconds.
- Foreground-service monitoring with an ongoing notification.
- One alert per discharge cycle; monitoring re-arms after the battery rises above the threshold.
- Saves settings and attempts to resume monitoring after reboot or app update.
- No internet permission, ads, account, or sign-in.

## Build an APK with GitHub Actions

1. Create an empty GitHub repository. Do not add a README, license, or `.gitignore` because these files are already included.
2. Extract this ZIP. The extracted folder itself is the Android project root: it contains `app/`, `.github/`, `build.gradle.kts`, and `settings.gradle.kts`.
3. Open PowerShell or a terminal **inside that extracted folder** and run:

   ```bash
   git init
   git add .
   git commit -m "Initial Battery Alert project"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
   git push -u origin main
   ```

4. In GitHub, open the repository's **Actions** tab and select **Build Debug APK**. The workflow also runs automatically after a push or pull request.
5. When the run succeeds, open it and download the `battery-alert-debug-apk` artifact. Extract the downloaded artifact ZIP to get `app-debug.apk`.

You can also start a build manually from **Actions → Build Debug APK → Run workflow**.

## Install on an Android phone

1. Copy `app-debug.apk` to the phone and open it.
2. If Android asks, allow the file manager or browser to install unknown apps.
3. Install and open Battery Alert.
4. Enable **Monitor battery** and grant notification permission when requested.
5. On phones with aggressive background management (including some OPPO/ColorOS devices), use the in-app battery-optimization shortcut and the phone's battery settings to allow background activity and auto-launch where available.

## Test

- Use **Test** to play the selected sound for the chosen duration. Tap it again to stop.
- To test the threshold alert, unplug the phone and choose a threshold at or above the current battery percentage, then enable monitoring. The alert should trigger immediately if the battery is already at or below that threshold.
- To re-arm after an alert, charge above the selected threshold, then unplug and allow the battery to fall to the threshold again.

## Local build

Open this project root in Android Studio with JDK 17 and Android SDK Platform 34 installed. The CI workflow uses Gradle 8.7 and builds with:

```bash
gradle --no-daemon assembleDebug
```

The output APK is:

`app/build/outputs/apk/debug/app-debug.apk`

## Important behaviour and limitations

- Battery monitoring is performed by a foreground service. Android and phone manufacturers can still restrict background services; battery-optimization and auto-start settings may be needed.
- Reboot recovery is best-effort and depends on Android/OEM background-start restrictions.
- Notification permission is needed to display notifications on Android 13 and newer. Sound playback and notification visibility are separate behaviours.
- This ZIP has a GitHub Actions build workflow, but an APK has not been built or device-tested as part of preparing this source archive. A successful Actions run and real-phone testing are still required.
