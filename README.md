# planesign_mobile

Flutter app that talks to a [PlaneSign](https://github.com/dmod/PlaneSign) Raspberry Pi over Bluetooth Low Energy.

## Upgrading Flutter and tooling

Upgrade in batches, roughly once per quarterly Flutter stable release, rather than reacting to each
deprecation announcement. Deprecated APIs keep working for a while before removal, and most migrations
are automated by `dart fix`.

1. Skim the [breaking changes index](https://docs.flutter.dev/release/breaking-changes) for the new release.
2. Upgrade and migrate:

   ```sh
   flutter upgrade
   flutter pub upgrade --tighten
   dart fix --apply
   flutter analyze
   flutter build appbundle --release
   ```

3. Update the `flutter:` pin in `pubspec.yaml` to the new version (the release workflow reads it via `flutter-version-file`).

Android `compileSdk`, `targetSdk`, and `ndkVersion` come from Flutter (`flutter.*Version` in
`android/app/build.gradle.kts`), so they move with the Flutter SDK and don't need manual bumps.
The Android Gradle Plugin and Gradle versions (`android/settings.gradle.kts`,
`android/gradle/wrapper/gradle-wrapper.properties`) are only bumped when a Flutter release asks for it.
