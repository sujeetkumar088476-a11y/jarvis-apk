# Overview

Android WebView wrapper that loads `http://127.0.0.1:5000`.

# Known Issues

- Duplicate Java/Kotlin app implementations.
- Duplicate or conflicting Gradle configurations.
- Missing Gradle wrapper and Android SDK repository configuration.
- CI builds failing because the Android Gradle plugin cannot be resolved.
- App target is a localhost server, which may not run directly on the device.

# Setup & Next Steps

- Configure the Gradle wrapper.
- Set up Android SDK repository paths.
- Fix Gradle dependencies to build successfully.
