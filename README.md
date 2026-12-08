# Underwater Diner – Android (Kotlin)

Kotlin Android app (package `com.underwaterdiner.game`) that runs Underwater Diner v9
fully offline. The game lives in `app/src/main/assets/underwater_diner.html`.

## Build the APK

**Android Studio:** File > Open this folder, wait for sync, then Build > Build APK(s).
Output: `app/build/outputs/apk/debug/app-debug.apk`

**Command line** (JDK 17 + Android SDK installed):

    ./gradlew assembleDebug

**GitHub Actions:** push this folder to a repo; the *Build APK* workflow uploads the APK as an artifact.

Install on a phone: copy the APK over and open it (allow "install unknown apps"), or
`adb install app/build/outputs/apk/debug/app-debug.apk`.

## Behaviour
- Forced landscape, immersive fullscreen, screen stays on.
- Saves (levels, stars, coins, store skins, settings) persist in WebView localStorage.
- Back button: pause / back to menu inside the game; exit from the main menu.
- Shift auto-pauses when the app goes to the background.
