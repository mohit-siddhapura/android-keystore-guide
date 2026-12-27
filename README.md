<p align="center">
  <img src="images/android-keystore-guide-github-banner.png" alt="Android Keystore (JKS) Guide" width="100%">
</p>

# 🔐 Android Keystore (JKS) Guide

A practical guide to creating an Android signing keystore, getting SHA-1 / SHA-256 fingerprints, configuring Gradle signing and using Google Play App Signing - with commands for **macOS, Linux and Windows**.

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Java](https://img.shields.io/badge/JDK-17%2B-orange?logo=openjdk)
![OS](https://img.shields.io/badge/OS-macOS%20%7C%20Linux%20%7C%20Windows-blue)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
![Contributions](https://img.shields.io/badge/Contributions-Welcome-brightgreen)
[![dev.to](https://img.shields.io/badge/dev.to-Read%20the%20blog-0A0A0A?logo=devdotto&logoColor=white)](https://dev.to/mohit-siddhapura/how-to-create-an-android-keystore-get-sha-1sha-256-macos-linux-windows-2g9l)
[![Medium](https://img.shields.io/badge/Medium-Read%20the%20blog-000000?logo=medium&logoColor=white)](https://medium.com/@mohit-siddhapura/how-to-create-an-android-keystore-get-sha-1-sha-256-macos-linux-windows-4e79fa5e4304)

Works for native Android (Kotlin/Java), Flutter and React Native projects.

> 📖 **Prefer reading it as a blog post?** This guide is also published on:
> - [dev.to](https://dev.to/mohit-siddhapura/how-to-create-an-android-keystore-get-sha-1sha-256-macos-linux-windows-2g9l)
> - [Medium](https://medium.com/@mohit-siddhapura/how-to-create-an-android-keystore-get-sha-1-sha-256-macos-linux-windows-4e79fa5e4304)

---

## ⚡ Quick Start

macOS / Linux:

```bash
# 1. Create the keystore
keytool -genkeypair -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-release-key

# 2. Show the SHA-1 and SHA-256 fingerprints
keytool -list -v -keystore my-release-key.jks -alias my-release-key | grep -E "SHA1|SHA256"
```

Windows (Command Prompt or PowerShell):

```cmd
keytool -genkeypair -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-release-key

keytool -list -v -keystore my-release-key.jks -alias my-release-key | findstr "SHA1 SHA256"
```

Read on for what each step means and how to use the key safely.

---

## 📦 Prerequisites

You need a **JDK 17 or later** (Android Gradle Plugin 8+ requires JDK 17). `keytool` comes with every JDK.

### Install a JDK

**macOS** (Homebrew):

```bash
brew install --cask temurin@17
```

**Linux**:

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install openjdk-17-jdk

# Fedora / RHEL
sudo dnf install java-17-openjdk-devel

# Arch
sudo pacman -S jdk17-openjdk
```

**Windows** (Command Prompt or PowerShell):

```cmd
winget install EclipseAdoptium.Temurin.17.JDK
```

### Check the installation

**macOS / Linux:**

```bash
java -version
which keytool
```

**Windows (Command Prompt):**

```cmd
java -version
where keytool
```

**Windows (PowerShell):**

```powershell
java -version
Get-Command keytool
```

### Already have Android Studio?

Android Studio ships its own JDK, so you can use its `keytool` directly without installing anything:

| OS | keytool location |
|----|------------------|
| macOS | `/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool` |
| Linux | `<android-studio-folder>/jbr/bin/keytool` |
| Windows | `C:\Program Files\Android\Android Studio\jbr\bin\keytool.exe` |

> You can also create a keystore from Android Studio: **Build → Generate Signed App Bundle / APK → Create new…**

---

## 🔐 What Is a Keystore?

A **keystore** is a password-protected file that holds your private signing key and its certificate. Android uses the signature to confirm that every update comes from the same developer.

- One keystore can hold several keys, each identified by an **alias**.
- **All** APKs must be signed. Debug builds are signed automatically with a debug key; release builds need your own key.
- If you lose the key (and don't use Google Play App Signing), you **cannot publish updates** to your app.

### JKS vs PKCS12

Since JDK 9, `keytool` creates keystores in **PKCS12** format by default, even if the file ends in `.jks`. This is fine — Android and Gradle fully support it. The main difference:

| | PKCS12 (default) | JKS (legacy) |
|---|---|---|
| Passwords | One password for the keystore **and** key | Separate keystore and key passwords |
| `-keypass` option | Ignored (with a warning) | Used |
| Recommended | ✅ Yes | Only for old toolchains |

If you specifically need legacy JKS, add `-storetype JKS` to the create command. In `key.properties`, use the same value for `storePassword` and `keyPassword` when using PKCS12.

### How signing works with Google Play

```text
Your project
     │
     ▼
Build release AAB  ──signed with──▶  Upload key (yours)
     │
     ▼
Upload to Google Play Console
     │
     ▼
Google checks the upload key
     │
     ▼
Google re-signs with the App signing key (stored by Google)
     │
     ▼
Users install the app
```

---

## 🚀 Create a Keystore

### macOS / Linux

```bash
keytool -genkeypair -v \
  -keystore my-release-key.jks \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -alias my-release-key
```

### Windows (Command Prompt)

```cmd
keytool -genkeypair -v ^
  -keystore my-release-key.jks ^
  -keyalg RSA ^
  -keysize 2048 ^
  -validity 10000 ^
  -alias my-release-key
```

### Windows (PowerShell)

```powershell
keytool -genkeypair -v `
  -keystore my-release-key.jks `
  -keyalg RSA `
  -keysize 2048 `
  -validity 10000 `
  -alias my-release-key
```

### What keytool asks for

1. **Keystore password** (twice). With PKCS12 this also protects the key.
2. **Certificate details**:

| Field | Meaning | Example |
|-------|---------|---------|
| First and last name (CN) | Your name or company | `Mohit Siddhapura` |
| Organizational unit (OU) | Team | `Mobile Development` |
| Organization (O) | Company | `ABC Technologies` |
| City or Locality (L) | City | `Rajkot` |
| State or Province (ST) | State | `Gujarat` |
| Country code (C) | Two-letter ISO code | `IN` |

3. Type `yes` to confirm.

These details only identify the certificate owner; they don't affect how your app works. The alias is not asked for because you set it with `-alias`.

### Options explained

| Option | Meaning |
|--------|---------|
| `-genkeypair` | Create a new private/public key pair |
| `-v` | Verbose output |
| `-keystore` | Keystore file name (created if missing) |
| `-keyalg RSA` | Use RSA keys |
| `-keysize 2048` | 2048-bit key (Google Play's minimum for upload keys) |
| `-validity 10000` | Valid for about 27 years. Google Play requires validity beyond **22 October 2033**. |
| `-alias` | Name of the key inside the keystore |
| `-storetype JKS` | *(Optional)* Use legacy JKS instead of PKCS12 |

### Non-interactive (scripts)

Pass the certificate details with `-dname`; keytool will still ask for the password.

**macOS / Linux:**

```bash
keytool -genkeypair -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 \
  -alias my-release-key \
  -dname "CN=Your Name, OU=Mobile, O=Your Company, L=City, ST=State, C=IN"
```

**Windows (Command Prompt / PowerShell):**

```cmd
keytool -genkeypair -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-release-key -dname "CN=Your Name, OU=Mobile, O=Your Company, L=City, ST=State, C=IN"
```

---

## 📂 Store the Keystore Safely

Keep the keystore **outside your project folder** and keep encrypted backups (e.g. a password manager or encrypted cloud storage).

### macOS / Linux

```bash
mkdir -p ~/Keystores
mv my-release-key.jks ~/Keystores/
chmod 600 ~/Keystores/my-release-key.jks
```

### Windows (Command Prompt)

```cmd
mkdir "%USERPROFILE%\Keystores"
move my-release-key.jks "%USERPROFILE%\Keystores\"
```

### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\Keystores"
Move-Item my-release-key.jks "$env:USERPROFILE\Keystores\"
```

---

## 🔍 Check the Keystore

The same command works on all three systems:

```bash
keytool -list -v -keystore my-release-key.jks
```

Enter the keystore password when asked. You'll see the keystore type, alias, creation date, validity dates and fingerprints.

---

## 🔑 Get SHA-1 & SHA-256 Fingerprints

Needed for Firebase, Google Sign-In, Google Maps SDK, Google Play services and OAuth clients.

> **Tip:** Don't put your password on the command line (`-storepass ...`) - it gets saved in your shell history. Leave it out and keytool will ask for it.

### Release key

**macOS / Linux:**

```bash
keytool -list -v -keystore ~/Keystores/my-release-key.jks -alias my-release-key | grep -E "SHA1|SHA256"
```

**Windows (Command Prompt):**

```cmd
keytool -list -v -keystore "%USERPROFILE%\Keystores\my-release-key.jks" -alias my-release-key | findstr "SHA1 SHA256"
```

**Windows (PowerShell):**

```powershell
keytool -list -v -keystore "$env:USERPROFILE\Keystores\my-release-key.jks" -alias my-release-key | Select-String "SHA1|SHA256"
```

> The password prompt may be hidden by the filter. Just type the password and press Enter.

### Debug key (for development)

The debug keystore is created automatically by Android Studio. Its password is `android`.

**macOS / Linux:**

```bash
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android | grep -E "SHA1|SHA256"
```

**Windows (Command Prompt):**

```cmd
keytool -list -v -keystore "%USERPROFILE%\.android\debug.keystore" -alias androiddebugkey -storepass android | findstr "SHA1 SHA256"
```

**Windows (PowerShell):**

```powershell
keytool -list -v -keystore "$env:USERPROFILE\.android\debug.keystore" -alias androiddebugkey -storepass android | Select-String "SHA1|SHA256"
```

### All variants at once with Gradle

Run from your project root (for Flutter, inside the `android` folder):

| OS | Command |
|----|---------|
| macOS / Linux | `./gradlew signingReport` |
| Windows (Command Prompt) | `gradlew signingReport` |
| Windows (PowerShell) | `.\gradlew signingReport` |

### ⚠️ Using Google Play App Signing?

Your installed app is signed by **Google's App signing key**, not your upload key. Add the App signing key's SHA-1 and SHA-256 to Firebase / Google Cloud as well, or Google Sign-In and Maps will fail on Play Store builds.

Find it in **Play Console → your app → App integrity → App signing**.

---

## 📄 key.properties

Keep signing details out of your Gradle file. Create `key.properties` in the project root (Flutter: `android/key.properties`).

**macOS:**

```properties
storePassword=YOUR_PASSWORD
keyPassword=YOUR_PASSWORD
keyAlias=my-release-key
storeFile=/Users/your-name/Keystores/my-release-key.jks
```

**Linux:**

```properties
storePassword=YOUR_PASSWORD
keyPassword=YOUR_PASSWORD
keyAlias=my-release-key
storeFile=/home/your-name/Keystores/my-release-key.jks
```

**Windows** (use forward slashes or double backslashes):

```properties
storePassword=YOUR_PASSWORD
keyPassword=YOUR_PASSWORD
keyAlias=my-release-key
storeFile=C:/Users/your-name/Keystores/my-release-key.jks
```

> With a PKCS12 keystore (the default), `storePassword` and `keyPassword` are the same.
> **Never commit `key.properties` or your keystore to Git.**

---

## ⚙️ Gradle Signing Configuration

### Kotlin DSL - `app/build.gradle.kts`

```kotlin
import java.io.FileInputStream
import java.util.Properties

plugins {
    // ... your existing plugins
}

val keystorePropertiesFile = rootProject.file("key.properties")
val keystoreProperties = Properties()
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(FileInputStream(keystorePropertiesFile))
}

android {
    // ... your existing config

    signingConfigs {
        if (keystorePropertiesFile.exists()) {
            create("release") {
                keyAlias = keystoreProperties["keyAlias"] as String
                keyPassword = keystoreProperties["keyPassword"] as String
                storeFile = file(keystoreProperties["storeFile"] as String)
                storePassword = keystoreProperties["storePassword"] as String
            }
        }
    }

    buildTypes {
        release {
            signingConfig = signingConfigs.findByName("release")
        }
    }
}
```

### Groovy DSL - `app/build.gradle`

```groovy
def keystorePropertiesFile = rootProject.file('key.properties')
def keystoreProperties = new Properties()
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}

android {
    // ... your existing config

    signingConfigs {
        release {
            if (keystorePropertiesFile.exists()) {
                keyAlias keystoreProperties['keyAlias']
                keyPassword keystoreProperties['keyPassword']
                storeFile file(keystoreProperties['storeFile'])
                storePassword keystoreProperties['storePassword']
            }
        }
    }

    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
```

The `exists()` checks let the project still build (unsigned) on machines without `key.properties`, such as a teammate's laptop or CI.

---

## 🙈 .gitignore

```gitignore
# Signing files
*.jks
*.keystore
*.p12
key.properties
keystore.properties
local.properties
```

---

## 📦 Build a Signed Release

Run from the project root (Flutter: the `android` folder, or use `flutter build appbundle` / `flutter build apk`).

### App Bundle (AAB) — required for Google Play

| OS | Command |
|----|---------|
| macOS / Linux | `./gradlew bundleRelease` |
| Windows (Command Prompt) | `gradlew bundleRelease` |
| Windows (PowerShell) | `.\gradlew bundleRelease` |

Output: `app/build/outputs/bundle/release/app-release.aab`

### APK

| OS | Command |
|----|---------|
| macOS / Linux | `./gradlew assembleRelease` |
| Windows (Command Prompt) | `gradlew assembleRelease` |
| Windows (PowerShell) | `.\gradlew assembleRelease` |

Output: `app/build/outputs/apk/release/app-release.apk`

---

## ✅ Verify the Signature

### AAB (all systems)

```bash
keytool -printcert -jarfile app/build/outputs/bundle/release/app-release.aab
```

### APK

`apksigner` is in the Android SDK's `build-tools/<version>/` folder.

**macOS:**

```bash
~/Library/Android/sdk/build-tools/<version>/apksigner verify --print-certs app/build/outputs/apk/release/app-release.apk
```

**Linux:**

```bash
~/Android/Sdk/build-tools/<version>/apksigner verify --print-certs app/build/outputs/apk/release/app-release.apk
```

**Windows (Command Prompt):**

```cmd
"%LOCALAPPDATA%\Android\Sdk\build-tools\<version>\apksigner.bat" verify --print-certs app\build\outputs\apk\release\app-release.apk
```

**Windows (PowerShell):**

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\build-tools\<version>\apksigner.bat" verify --print-certs app\build\outputs\apk\release\app-release.apk
```

Check that the SHA-256 printed matches your keystore's fingerprint.

---

## 🤖 Using the Keystore in CI/CD

Store the keystore as a base64 text secret (e.g. a GitHub Actions secret), then decode it during the build.

**Encode on macOS:**

```bash
base64 -i my-release-key.jks -o keystore.b64
```

**Encode on Linux:**

```bash
base64 -w 0 my-release-key.jks > keystore.b64
```

**Encode on Windows (PowerShell):**

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("my-release-key.jks")) | Out-File -Encoding ascii keystore.b64
```

Paste the contents of `keystore.b64` into your CI secret, then delete the `.b64` file. Store the password as a separate secret.

---

## ☁️ Google Play App Signing

With Play App Signing (the default for new apps), Google keeps the key that signs what users install, and you sign uploads with your own **upload key**.

| | App signing key | Upload key |
|---|---|---|
| Kept by | Google Play | You |
| Signs | The app users install | The AAB you upload |
| If lost or leaked | Can't be reset; can be upgraded once (key rotation) | Can be reset via Play Console |

### Lost your keystore?

- **Play App Signing on:** request an **upload key reset** in Play Console (App integrity → App signing). Create a new keystore, export its certificate and follow the steps there.
- **Play App Signing off:** you can't publish updates to the existing app. Keep backups so this never happens.

To export a certificate for an upload key reset (all systems):

```bash
keytool -export -rfc -keystore my-release-key.jks -alias my-release-key -file upload_certificate.pem
```

---

## ⚠️ Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `'keytool' is not recognized` (Windows) / `command not found` (macOS, Linux) | JDK not installed or not on PATH | Install a JDK, or use Android Studio's `keytool` path above |
| `Keystore was tampered with, or password was incorrect` | Wrong keystore password | Re-check the password (it's case-sensitive) |
| `Cannot recover key` | Wrong key password (JKS keystores) | Use the key password, or the store password for PKCS12 |
| `Alias <name> already exists` | That alias is already in the keystore | Use a different `-alias` or a new file name |
| `Tag number over 30 is not supported` / `Invalid keystore format` | Old JDK reading a PKCS12 keystore | Build with JDK 17+ |
| `Different store and key passwords not supported for PKCS12` | `-keypass` used with PKCS12 | Ignore it — the store password is used for the key |
| Google Sign-In fails only on Play Store builds | App signing key SHA not registered | Add the App signing key SHA-1/SHA-256 from Play Console |

---

## 🛡 Best Practices & Release Checklist

- [ ] Strong, unique keystore password, saved in a password manager
- [ ] Keystore stored outside the project, with encrypted backups in at least two places
- [ ] `.jks`, `.keystore` and `key.properties` excluded from Git
- [ ] No passwords hard-coded in Gradle files or typed on the command line
- [ ] Google Play App Signing enabled
- [ ] Debug, upload and App signing key SHAs added to Firebase / Google Cloud
- [ ] Release AAB/APK signature verified before upload
- [ ] Same key used for every update - never create a new keystore for an existing app

> Example passwords like `Store@123` are for illustration only. Never use them for a real key.

---

## ❓ FAQ

**Can one keystore hold several keys?**
Yes. Each key has its own alias.

**Is Android Studio required?**
No. Any JDK's `keytool` is enough.

**Can I rename the `.jks` file?**
Yes. Renaming doesn't change the key; just update `storeFile` in `key.properties`.

**Should I use `.jks` or `.keystore` as the extension?**
Either works. The extension doesn't change the format.

**Can I reset my upload key?**
Yes, if you use Google Play App Signing. Request it in Play Console.

---

## 🤝 Contributing

Issues and pull requests are welcome. If this guide helped you, consider giving the repository a ⭐.

## 📄 License

Licensed under the [MIT License](LICENSE).

## 👨‍💻 Author

**Mohit Siddhapura** — Senior Mobile Application Developer (Android & Flutter)

- GitHub: https://github.com/mohit-siddhapura
- LinkedIn: https://www.linkedin.com/in/mohit-siddhapura
