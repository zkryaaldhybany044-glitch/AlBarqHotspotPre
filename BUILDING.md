# Android build on GitHub Actions

The Android Studio project source archive is stored at the repository root:
`al-barq-net-hotspot-simulator-oct-29-2026-6-58-35-pm.zip`.

Every push to `main`, pull request targeting `main`, or manual run from the Actions tab triggers the Android CI workflow.

## Build output

The workflow runs:

- Android SDK setup (API 36 / extension 1)
- Gradle 9.3.1 with Java 17
- `:app:assembleDebug`
- `:app:testDebugUnitTest`

On success, the generated debug APK is uploaded as the workflow artifact named
`AL-BARQ-Hotspot-Simulator-debug` for 14 days.

## Download the APK

1. Open the repository's **Actions** tab.
2. Open the latest **Android CI** run.
3. Wait for the build job to finish successfully.
4. Download **AL-BARQ-Hotspot-Simulator-debug** from Artifacts.

This CI build uses the debug signing configuration in the supplied Android project.
It does not create a Play Store/release-signed APK.
