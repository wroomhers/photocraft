# Contributing to PhotoCraft Android

Thanks for helping improve the Android tablet port of PhotoCraft.

This repository is a community-maintained fork of [PhotoCraft](https://github.com/storytold/photocraft). The **`android` branch** is the development target for this port. The fork is not an official Android release from the upstream maintainers.

## What to contribute

Bug fixes, Android compatibility improvements, tablet and stylus support, accessibility, performance work, tests, and documentation are all welcome. Small, focused pull requests are easier to review and keep compatible with upstream.

The Android port currently supports Android's document picker, application-private recovery files, touch gestures, and S Pen pressure. **Pen tilt, rotation and eraser-end tool type are not currently exposed by the upstream Android input backend**, so please do not assume those inputs work without additional implementation and device testing.

For substantial architecture changes, new dependencies, or features that affect shared desktop/editor code, open an issue describing the approach before implementing it.

## Picking the correct branch

- Open issues at: https://github.com/wroomhers/photocraft/issues
- Start your work from **`android`**, not `main` or `feat/android-tablet-stylus`.
- Open pull requests **into `wroomhers/photocraft:android`**.
- The upstream repository (`storytold/photocraft`) and its PR #5468 are separate from this fork's review process.

### Git workflow

```sh
git clone https://github.com/YOUR-USERNAME/photocraft.git
cd photocraft
git remote add upstream-android https://github.com/wroomhers/photocraft.git
git fetch upstream-android android
git switch -c fix/my-android-change upstream-android/android
# Make your changes, then commit and push your branch
git push -u origin fix/my-android-change
```

When creating the GitHub pull request, select **base repository: `wroomhers/photocraft`, base: `android`**.

## Build and test

Requirements:

- Rust toolchain **1.95.0** (and the `aarch64-linux-android` target for device builds)
- Android Studio or Android SDK with platform tools, Android SDK compatible with `compileSdk = 36`, and **Android NDK 30**
- A Java 17 toolchain
- An Android device or emulator to validate Android-specific behavior

For Rust-side checks, from the repository root:

```sh
rustup toolchain install 1.95.0
rustup target add aarch64-linux-android --toolchain 1.95.0
cargo +1.95.0 fmt --check
cargo +1.95.0 test -p photocraft-android
cargo +1.95.0 check -p photocraft-android --target aarch64-linux-android
```

Build and install a debug Android APK:

```sh
cd apps/photocraft-android/android
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

The Android Gradle build invokes the Rust build script. Set up `ANDROID_SDK_ROOT` (or `sdk.dir` in `local.properties`) and `ANDROID_NDK_ROOT` when the SDK/NDK cannot be detected automatically. See [the Android README](apps/photocraft-android/README.md) for platform details.

If a command could not be run in your environment, mention that in the pull request rather than marking it as passed.

## Pull request expectations

1. Explain the problem and the approach; link the related issue if available.
2. Keep changes scoped where possible. Note modifications to shared Rust editor/UI crates, because they can affect desktop behavior and future upstream merges.
3. Add or update automated tests when practical.
4. For input, brush, or document-handling changes, describe real-device testing (model, Android version, pen type, expected/actual behavior).
5. Include screenshots or a short recording for visible UI changes, without sharing private documents.
6. Never commit signing keys, tokens, keystores, `local.properties`, or other machine-specific secrets.
7. Avoid unnecessary changes to original PhotoCraft branding; upstream trademarks/brand assets may have separate restrictions.

Maintainers may request revisions. Passing CI does not guarantee acceptance.

## Licensing and attribution

This fork retains PhotoCraft's **MIT OR Apache-2.0** code licensing. By contributing, make sure you have the rights to submit your code under the repository's existing license terms. Preserve upstream copyright, license, attribution and any applicable notice files. New third-party dependencies and assets must have compatible licenses.

## Reporting vulnerabilities

Please avoid posting exploit details or sensitive user data publicly. Contact the repository owner privately for a security-sensitive issue before opening a public ticket.
