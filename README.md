# Intuit Connect SDK for Android

Android SDK for the Intuit Connect 3-legged OAuth experience.

> **Maven coordinates:** `com.intuit.android.intuitconnsdkandroidapplication:intuitconnsdkandroid:<version>`

## Requirements

- Android 8.0+ (API 26+)
- Kotlin 1.9+
- Gradle 8+

## Installation

Artifacts are published to [GitHub Packages](https://github.com/intuit/intuitconnect-android/packages). The Intuit team provisions a GitHub Personal Access Token (PAT) with **`read:packages`** scope to external developers as part of onboarding.

### 1. Set `GPR_TOKEN`

Your Intuit contact will provide a PAT for resolving this dependency. Set it as `GPR_TOKEN` so Gradle can authenticate to GitHub Packages.

**Current terminal session (macOS / Linux):**

```bash
export GPR_TOKEN="ghp_your_token_here"
```

Verify it is set:

```bash
echo "$GPR_TOKEN"
```

**Persist across sessions** — add the export to your shell profile, then reload it:

```bash
# zsh (default on macOS)
echo 'export GPR_TOKEN="ghp_your_token_here"' >> ~/.zshrc
source ~/.zshrc

# bash
echo 'export GPR_TOKEN="ghp_your_token_here"' >> ~/.bashrc
source ~/.bashrc
```

### 2. Configure the Maven repository

In your project's `settings.gradle.kts` (or root `build.gradle` if you use the older repository DSL), add the GitHub Packages repository:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://maven.pkg.github.com/intuit/intuitconnect-android")
            credentials {
                // GitHub Packages requires a non-empty username; the value is not validated.
                username = "token"
                password = System.getenv("GPR_TOKEN")
                    ?: providers.gradleProperty("gpr.token").orNull
            }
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
            url = uri("https://maven.pkg.github.com/intuit/intuitconnect-android")
            credentials {
                username = "token"
                password = System.getenv("GPR_TOKEN") ?: providers.gradleProperty("gpr.token").orNull
            }
        }
    }
}
```

### 3. Add the dependency

In your **app module's** `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.intuit.android.intuitconnsdkandroidapplication:intuitconnsdkandroid:0.0.7")
}
```

**Groovy (`build.gradle`):**

```groovy
dependencies {
    implementation 'com.intuit.android.intuitconnsdkandroidapplication:intuitconnsdkandroid:0.0.7'
}
```

Replace `0.0.7` with the [latest release version](https://github.com/intuit/intuitconnect-android/packages).
