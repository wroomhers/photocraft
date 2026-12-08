# Android validation

The `android` branch has a dedicated GitHub Actions workflow:
[`Android port CI`](../.github/workflows/android-ci.yml).

The workflow runs on pushes to `android`, pull requests targeting `android`, and manual dispatch (when available in Actions). It does not deploy to Google Play or sign a release build. CI results are a merge gate, not proof of hardware compatibility.

## Automated checks

- Rust formatting: `cargo +1.95.0 fmt --all -- --check`
- Android crate unit tests: `cargo +1.95.0 test -p photocraft-android --locked`
- Android crate Clippy: `cargo +1.95.0 clippy -p photocraft-android --all-targets --locked -- -D warnings`
- Shared egui UI Clippy: `cargo +1.95.0 clippy -p photocraft-ui-egui --all-targets --locked -- -D warnings`
- Android ARM64 compile check: `cargo +1.95.0 check -p photocraft-android --target aarch64-linux-android --locked`
- Gradle `assembleDebug`, compiling Rust for ARM64 and x86_64; verify both native libraries are packaged

The successful APK job uploads an unsigned-for-release **debug APK** artifact retained for seven days. This artifact is not a store-ready production release.

## Required on-device checks

CI builds and verifies packaging, but it cannot establish that input and document operations work correctly on a physical tablet. Before merging changes affecting input, document storage, or rendering, manually verify:

1. Stylus pressure while drawing, with and without S Pen barrel-button contact.
2. Two-finger pinch zoom and two-finger tap / secondary click.
3. Open and Save As through Android's document picker, including round-trips.
4. Recovery after app restart or forced activity recreation.
5. Full-screen and interface scale behavior during rotation, pause/resume, and focus changes.

Report the device, Android version, steps, expected behavior, and actual behavior in the pull request. Never claim these checks passed without executing them. Tilt, pen rotation and eraser-end input remain limited by the Android input backend.

## Local test prerequisites

Use Rust 1.95.0, Java 17, Android SDK platform 36 and Android NDK 30. The Android app is in `apps/photocraft-android/android`. See [the Android README](../apps/photocraft-android/README.md).
