# Hand Launcher Plus — Android starter

Blue Neon dark-gaming Android app starter for Samsung Galaxy S10 and other Android devices.

## Included
- Dark blue-neon UI
- Navigation: Play, Versions, Mods, NeoForge, Forge, Fabric, Settings
- GitHub Actions workflow to compile a debug APK in the cloud

## Build an APK using only your phone
1. Create a GitHub account or sign in using your phone browser.
2. Create a new **public or private** repository named `HandLauncherPlus`.
3. Upload the contents of this project ZIP to the repository (including the hidden `.github` folder).
4. Open the repository's **Actions** tab and run **Build Hand Launcher Plus APK** (or wait for the first push build).
5. When the workflow finishes successfully, open its run and download the artifact named `hand-launcher-plus-debug-apk`.
6. Extract the artifact ZIP on your phone. Install the APK only if Android permits installation from the browser/files app you used.

## Important status and limitations
This is a UI starter, not yet a functional Minecraft Java launcher. The Play button is not connected.
Microsoft authentication, game runtime setup, libraries/assets, version downloads, mod-loader installation,
storage handling, and actual game launching remain to be implemented and tested.
Do not enter Microsoft credentials into this unfinished app.

## Technical details
- Android Gradle Plugin 8.7.3
- Kotlin 2.0.21
- Gradle 8.9 (GitHub Actions workflow)
- Java 17
- compileSdk 35; minSdk 26
