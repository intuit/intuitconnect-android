# Intuit Connect SDK for Android

Android SDK for the Intuit Connect 3-legged OAuth experience.

> **Maven coordinates:** `com.intuit.android.intuitconnsdkandroidapplication:intuitconnsdkandroid:<version>`

## Requirements

- Android 8.0+ (API 26+)
- Kotlin 1.9+
- Gradle 8+

## Installation

Artifacts are published to Maven Central.

### 1. Add the Maven Central repository

In your project's `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

### 2. Add the dependency

In your **app module's** `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.intuit.android.intuitconnsdkandroidapplication:intuitconnsdkandroid:1.0.0")
}
```

Replace `1.0.0` with the latest version published to [Maven Central](https://central.sonatype.com/artifact/com.intuit.android.intuitconnsdkandroidapplication/intuitconnsdkandroid).
