# GTA FREE STEM for Android

I'm building GTA FREE STEM to make free STEM programs easier to find across the Greater Toronto Area. This is the native Android app, built with Kotlin and Jetpack Compose.

[iOS app](https://github.com/rupayon123/gta-free-stem-ios) · [Web app](https://github.com/rupayon123/gta-free-stem-opportunities) · [Try the website](https://gta-free-stem.pages.dev/)

## The Android experience

<table>
  <tr><th width="33%">Home</th><th width="33%">Browse</th><th width="33%">Support</th></tr>
  <tr>
    <td align="center"><a href="docs/showcase/2026-12-23-android/home.png"><img src="docs/showcase/2026-12-23-android/home.png" alt="GTA FREE STEM home with search, city and age filters, and an illustrated logo" width="240"></a></td>
    <td align="center"><a href="docs/showcase/2026-12-23-android/browse.png"><img src="docs/showcase/2026-12-23-android/browse.png" alt="GTA FREE STEM Browse with the search field, Filters, List, and Map" width="240"></a></td>
    <td align="center"><a href="docs/showcase/2026-12-23-android/support.png"><img src="docs/showcase/2026-12-23-android/support.png" alt="Android Support section with the Report an issue link" width="240"></a></td>
  </tr>
</table>

Captured on December 23, 2026 on an API 26 Android emulator running the development build of the public source. Home and Browse show the bundled offline catalogue checked October 27, 2026. [Capture provenance and earlier screenshots](docs/showcase/README.md).

## Find and save an activity

1. Tap **Search** or **Opportunities**. Enter an interest, library, or city; open **Filters** to narrow by age, category, and place.
2. Choose **List** or **Map** when location data is available. Open a result to read its schedule, age range, location, and original provider.
3. Follow the provider link to confirm availability and any registration requirements. Save an activity for later on this device.
4. Use **High School** to explore volunteer hours, co-op, SHSM, and mentorship. If the feed is offline, check the last-checked date and refresh when connected.

## About the app

Search programs by location, age, category, and language. The High School section focuses on volunteer hours, co-op, SHSM, and mentorship. Saved opportunities, profile preferences, and optional new-match alerts stay on your device.

There's no account to create, and no ads or analytics. Nearby search uses an approximate location only when you ask for it. Program links open the provider's website.

## Development status

I'm working on version 1.1.0. It isn't a public Google Play release. Version 1.0.1 was made available to internal testers only.

The screenshots show an installed development APK at a recorded source revision. They do not establish that the current GitHub head builds or that the app is ready for Google Play. Check the linked CI and release checklist for current status.

[Build status](https://github.com/rupayon123/gta-free-stem-android/actions) · [Release notes and checklist](docs/ANDROID_RELEASE_RUNBOOK.md) · [Previous verification records](verification/V1.1.0-LOCAL-VERIFICATION.md)

## Run locally

You'll need Android Studio, Android SDK 36, and Java 17. The app supports Android 8.0 and newer.

1. Open this repository in Android Studio.
2. Let Android Studio configure the SDK location in `local.properties`.
3. Run the `app` configuration on an emulator or Android device.

To run the unit tests, lint, and debug build:

```bash
./gradlew --no-daemon testDebugUnitTest lintDebug assembleDebug
```

Debug builds aren't Google Play upload artifacts. Signing files and passwords belong outside this repository.

## Contributing

This is my personal project, separate from my work at SARIT. Help with accessibility, translations, device testing, and bug fixes is welcome.

- [Contributing](CONTRIBUTING.md)
- [Localization](docs/LOCALIZATION.md)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Security](SECURITY.md)
- [Privacy and data safety](docs/PRIVACY_AND_DATA_SAFETY_DRAFT.md)

## License

[MIT](LICENSE) for the app's source and documentation. Program descriptions and third-party names and materials belong to their respective owners.
