# Intuit Connect SDK for Android

Android SDK for the Intuit Connect 3-legged OAuth experience.

> **Maven coordinates:** `com.intuit.android.intuitconnsdkandroidapplication:intuitconnsdkandroid:<version>`

## Requirements

- Android 8.0+ (API 26+)
- Kotlin 1.9+
- Gradle 8+

## Installation

Artifacts are published to a Maven repository hosted on this repo's `gh-pages` branch.

### 1. Add the Maven repository

In your project's `settings.gradle.kts` (or root `build.gradle` if you use the older repository DSL):

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://intuit.github.io/intuitconnect-android/")
        }
    }
}
```

**Groovy (`settings.gradle`):**

```groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url 'https://intuit.github.io/intuitconnect-android/'
        }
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

**Groovy (`build.gradle`):**

```groovy
dependencies {
    implementation 'com.intuit.android.intuitconnsdkandroidapplication:intuitconnsdkandroid:1.0.0'
}
```

Replace `1.0.0` with the latest version published under [`com/intuit/android/intuitconnsdkandroidapplication/intuitconnsdkandroid`](https://github.com/intuit/intuitconnect-android/tree/gh-pages/com/intuit/android/intuitconnsdkandroidapplication/intuitconnsdkandroid) on the `gh-pages` branch.
