# Veles Watchface Studio

Android workspace for the Veles Watchface Studio and Industrial Pulse Amazfit Balance 2 project.

## Current source bundle

Upload the archive `VelesWatchfaceStudio_0.12.0-alpha_BUILD_PIPELINE.zip` to the repository root (GitHub web: **Add file → Upload files**) and commit it to `main`.

The GitHub Actions workflow `.github/workflows/android-apk.yml` unpacks that bundle, builds the Android debug APK, and publishes it as a workflow artifact.

## Build status

The repository bootstrap is in place. The APK is not considered built until the Actions run completes successfully and the artifact is available.

## Device target

Phone for testing: Google Pixel 10a.
Watch project: Amazfit Balance 2 / Industrial Pulse.
