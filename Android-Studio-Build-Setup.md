# Android Studio Build Setup

Complete guide for building and running Zelara mobile app in Android Studio, including automated Metro integration and troubleshooting build issues encountered during initial setup.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Initial Build Setup](#initial-build-setup)
3. [Automating Metro in Android Studio](#automating-metro-in-android-studio)
4. [Build Configuration Details](#build-configuration-details)
5. [Troubleshooting Build Issues](#troubleshooting-build-issues)

---

## Prerequisites

### Required Software

- **JDK 17** - Installed at `C:\Program Files\Java\jdk-17` (or equivalent path)
- **Android Studio** - Latest stable version
- **Android SDK** - API 35 (compileSdk), API 34 (targetSdk), API 24+ (minSdk)
- **Android NDK** - 27.2.12479018
- **Node.js** - >= 18.x

### Environment Variables

Ensure these are set:

```bash
# Windows
JAVA_HOME=C:\Program Files\Java\jdk-17
ANDROID_HOME=C:\Users\<username>\AppData\Local\Android\Sdk

# Linux/Mac
export JAVA_HOME=/path/to/jdk-17
export ANDROID_HOME=~/Android/Sdk
```

Verify Java installation:
```bash
java -version
# Should show: java version "17.0.x"
```

---

## Initial Build Setup

### 1. Open Project in Android Studio

1. Launch Android Studio
2. **Open** → Navigate to `apps/mobile/android/`
3. Wait for Gradle sync to complete

### 2. Verify Build Configuration

The project uses these versions (configured in [android/build.gradle](../android/build.gradle)):

```gradle
buildToolsVersion = "35.0.0"
minSdkVersion = 24
compileSdkVersion = 35
targetSdkVersion = 34
ndkVersion = "27.2.12479018"
kotlinVersion = "2.0.21"  // Updated from 1.9.24 to fix compilation errors
```

### 3. Install Dependencies

Before first build, install npm dependencies:

```bash
cd apps/mobile
npm install
```

**Known Dependency Fixes:**

- `react-native-screens` **must be 4.4.0** (not 4.18.0+) to avoid Kotlin compilation errors
- This was fixed in [package.json](../package.json#L24)

### 4. First Build

**Option A: Using Gradle directly**

```bash
cd apps/mobile/android
./gradlew assembleDebug
```

**Option B: Using Android Studio**

1. Select **Build > Make Project** (Ctrl+F9 / Cmd+F9)
2. Or click the hammer icon in toolbar

**Build Output Location:**
```
apps/mobile/android/app/build/outputs/apk/debug/app-debug.apk
```

**Expected APK Size:** ~148 MB (debug build)

---

## Automating Metro in Android Studio

By default, Android Studio **does not** start Metro bundler automatically. You have two options:

### Option 1: Manual Metro (Current Recommended)

**Always run this before Shift+F10:**

```bash
cd apps/mobile
npm start
```

Then in Android Studio: `Shift + F10` to build and run.

See [Development-Setup.md](Development-Setup.md#android-studio--metro) for detailed workflow.

---

### Option 2: Automated Metro via Run Configuration (Recommended)

Make Android Studio automatically start Metro when you press `Shift + F10`.

#### Prerequisites

A background script is provided at [start-metro-background.bat](../start-metro-background.bat) that:
- Checks if Metro is already running (avoids duplicates)
- Starts Metro in a separate window (non-blocking)
- Exits immediately so Android Studio continues with the build

#### Steps to Configure

1. **In Android Studio:** Click run configuration dropdown → **Edit Configurations...**

2. **Select your "app" configuration** (should already exist)

3. **Scroll down to "Before launch" section** at the bottom

4. **Click the "+" button** → Select **"Run External tool"**

5. **Click "+" again** to create new external tool

6. **Configure the external tool:**

   **⚠️ Critical:** Don't use `npm start` directly - it's a **blocking command** that prevents Android Studio from continuing to build.

   **Use the background script instead:**

   | Field | Value |
   |-------|-------|
   | **Name** | `Start Metro Bundler` |
   | **Program** | `C:\Users\rudae\Documents\core\apps\mobile\start-metro-background.bat` |
   | **Arguments** | *(leave empty)* |
   | **Working directory** | `C:\Users\rudae\Documents\core\apps\mobile` |

   **Advanced Options** (expand at bottom of dialog):
   - ✅ **Synchronize files after execution** (checked)
   - ✅ **Open console for tool output** (checked)
   - ❌ Make console active on message in stdout (unchecked)
   - ❌ Make console active on message in stderr (unchecked)

7. **Click OK** to save the external tool

8. **Click OK** to save the run configuration

#### Verification

Now when you press `Shift + F10`:

1. **External tool runs** - You'll see a brief console message:
   - "Starting Metro in background..." (if Metro not running)
   - "Metro already running on port 8081" (if already started)
2. **A new Metro window opens** (only if Metro wasn't already running)
3. **Android Studio continues immediately** - Gradle builds the APK
4. **APK installs on device**
5. **App launches and connects to Metro**

**Expected Behavior:**
- **First run:** New window titled "Metro Bundler" opens with Metro logs
- **Subsequent runs:** Sees Metro already running, skips launching
- **No blocking:** Android Studio doesn't wait for Metro to finish

#### Script Details

The [start-metro-background.bat](../start-metro-background.bat) script contains:

```batch
@echo off
REM Check if Metro is already running on port 8081
netstat -ano | findstr :8081 | findstr LISTENING >nul
if %errorlevel% equ 0 (
    echo Metro already running on port 8081
    exit /b 0
) else (
    echo Starting Metro in background...
    REM Start Metro in a new detached window that stays open
    start "Metro Bundler" cmd /k npm start
    REM Wait 3 seconds for Metro to initialize
    timeout /t 3 /nobreak >nul
    echo Metro started successfully
    exit /b 0
)
```

**Key points:**
- `start "Metro Bundler" cmd /k npm start` - Opens new window (`/k` keeps it open)
- `timeout /t 3` - Waits for Metro to initialize
- `exit /b 0` - Script exits successfully, Android Studio continues

#### Linux/Mac Alternative

For Linux/Mac, create `start-metro-background.sh`:

```bash
#!/bin/bash
if lsof -Pi :8081 -sTCP:LISTEN -t >/dev/null 2>&1 ; then
    echo "Metro already running on port 8081"
    exit 0
else
    echo "Starting Metro in background..."
    # Start Metro in background
    npm start > /tmp/metro.log 2>&1 &
    # Wait for Metro to initialize
    sleep 3
    echo "Metro started successfully"
    exit 0
fi
```

Make executable:
```bash
chmod +x apps/mobile/start-metro-background.sh
```

Then use this as the **Program** in the external tool configuration.

---

## Build Configuration Details

### Gradle Build Files

#### [android/build.gradle](../android/build.gradle)

Root-level build configuration:

```gradle
ext {
    buildToolsVersion = "35.0.0"
    minSdkVersion = 24
    compileSdkVersion = 35
    targetSdkVersion = 34
    ndkVersion = "27.2.12479018"
    kotlinVersion = "2.0.21"
}
```

**Why Kotlin 2.0.21?**
- Original version `1.9.24` caused compilation errors with `react-native-screens`
- Updated to fix `Operator '!=' cannot be applied to 'Insets' and 'EdgeInsets'` error

#### [android/app/build.gradle](../android/app/build.gradle)

App-level configuration includes React Native bundle settings:

```gradle
project.ext.react = [
    enableHermes: true,          // Use Hermes JS engine
    bundleInDebug: false,        // Don't bundle JS in debug APK
    bundleInRelease: true,       // Bundle JS in release APK
    devDisabledInRelease: true
]
```

**Key Implications:**

- **Debug builds** require Metro server (APK has no JS bundled)
- **Release builds** are standalone (JS bundled inside APK)

### Build Variants

Access via: **Build > Select Build Variant**

| Variant | Use Case | Metro Required? | Output |
|---------|----------|-----------------|--------|
| **debug** | Development/testing | ✅ Yes | `app-debug.apk` |
| **release** | Production deployment | ❌ No | `app-release.apk` (requires signing) |

---

## Troubleshooting Build Issues

### Issue: Kotlin Compilation Error

**Error Message:**
```
e: file:///.../react-native-screens/android/.../SafeAreaView.kt:109:13
Operator '!=' cannot be applied to 'Insets' and 'EdgeInsets'
```

**Root Cause:**
- `react-native-screens 4.18.0` has incompatibility with certain Kotlin versions
- Codegen also fails with `accessibilityContainerViewIsModal: "undefined"` error

**Solution:**

Downgrade to known working version:

```bash
cd apps/mobile
npm install react-native-screens@4.4.0 --save
```

Then clean and rebuild:
```bash
cd android
./gradlew clean assembleDebug
```

**Verification:**
Check [package.json](../package.json):
```json
"react-native-screens": "4.4.0"
```

---

### Issue: Prefab Build Failure

**Error Message:**
```
[CXX1429] error when building with cmake using CMakeLists.txt
C++ build system [prefab] failed while executing
Error: invalid value for <package_path>: directory "...react-native-vision-camera/.../prefab" is not readable
```

**Root Cause:**
- `react-native-vision-camera` native library not built yet
- Gradle tries to reference prefab package before it's created

**Solution:**

Build vision camera library separately first:

```bash
cd apps/mobile/android
./gradlew :react-native-vision-camera:assembleDebug
```

Then build full app:
```bash
./gradlew assembleDebug
```

**Alternative:** Use `./gradlew clean assembleDebug` which rebuilds all dependencies in order.

---

### Issue: JDK Not Found or Wrong Version

**Error Message:**
```
Unsupported class file major version XX
```

**Root Cause:**
- Wrong JDK version installed
- `JAVA_HOME` not set or pointing to wrong JDK

**Solution:**

1. **Install JDK 17:**
   - Download from: https://adoptium.net/ or Oracle
   - Install to: `C:\Program Files\Java\jdk-17` (Windows)

2. **Set environment variable:**
   ```bash
   # Windows (PowerShell as Administrator)
   setx JAVA_HOME "C:\Program Files\Java\jdk-17" /M

   # Or set in System Properties > Environment Variables

   # Linux/Mac (add to ~/.bashrc or ~/.zshrc)
   export JAVA_HOME=/usr/lib/jvm/java-17-openjdk
   ```

3. **Restart Android Studio** to pick up new environment

4. **Verify in terminal:**
   ```bash
   java -version
   # Should show: java version "17.0.x"
   ```

---

### Issue: Metro Port Already in Use

**Error Message:**
```
Error: listen EADDRINUSE: address already in use :::8081
```

**Root Cause:**
- Metro server already running from previous session
- Another process using port 8081

**Solution:**

**Find and kill the process:**

```bash
# Windows
netstat -ano | findstr :8081
taskkill /PID <PID> /F

# Linux/Mac
lsof -i :8081
kill -9 <PID>
```

**Or use different port:**
```bash
npm start -- --port 8082
```

Then update port forwarding:
```bash
adb reverse tcp:8082 tcp:8082
```

---

### Issue: Build Successful but APK Fails to Install

**Error Message:**
```
Installation failed with message INSTALL_FAILED_UPDATE_INCOMPATIBLE
```

**Root Cause:**
- Existing app installed with different signing key
- Package name conflict

**Solution:**

1. **Uninstall old version:**
   ```bash
   adb uninstall ai.zelara.mobile
   ```

2. **Reinstall:**
   ```bash
   cd apps/mobile
   npm run android
   ```

**Or in Android Studio:**
- Run > Clean and Rerun 'app'

---

### Issue: Native Libraries Missing (New Architecture)

**Error Message:**
```
dlopen failed: library 'libreact_featureflagsjni.so' not found
```

**Root Cause:**
- New Architecture enabled but native libs not built
- Build cache corruption

**Solution:**

1. **Clean all build artifacts:**
   ```bash
   cd apps/mobile/android
   ./gradlew clean
   rm -rf .gradle
   rm -rf app/build
   ```

2. **Clear node_modules:**
   ```bash
   cd apps/mobile
   rm -rf node_modules
   npm install
   ```

3. **Verify New Architecture enabled:**
   Check [android/gradle.properties](../android/gradle.properties):
   ```properties
   newArchEnabled=true
   ```

4. **Full rebuild:**
   ```bash
   cd apps/mobile
   npm run android
   ```

---

## Build Verification Checklist

After successful build, verify:

- [ ] **APK exists:** `android/app/build/outputs/apk/debug/app-debug.apk`
- [ ] **APK size:** ~148 MB (debug build is larger due to unoptimized code)
- [ ] **App ID:** `ai.zelara.mobile` (check `output-metadata.json`)
- [ ] **Version:** 1.0 (versionCode: 1)
- [ ] **Min SDK:** 24 (Android 7.0+)

**Check build output metadata:**
```bash
cat android/app/build/outputs/apk/debug/output-metadata.json
```

Expected output:
```json
{
  "applicationId": "ai.zelara.mobile",
  "variantName": "debug",
  "versionCode": 1,
  "versionName": "1.0",
  "minSdkVersionForDexing": 24
}
```

---

## Testing on Physical Device

### Connect Device (USB Debugging)

1. **Enable Developer Options on device:**
   - Settings > About Phone > Tap "Build Number" 7 times

2. **Enable USB Debugging:**
   - Settings > Developer Options > USB Debugging (ON)

3. **Connect via USB**

4. **Verify connection:**
   ```bash
   adb devices
   # Should show: <device-id>    device
   ```

5. **⚠️ CRITICAL: Port forwarding (required for Metro):**

   **This step is mandatory** for your phone to reach Metro bundler running on your PC:

   ```bash
   adb reverse tcp:8081 tcp:8081
   ```

   **What this does:**
   - Maps port 8081 on your phone → port 8081 on your PC
   - Allows app to connect to Metro at `localhost:8081` from the device

   **When to run this:**
   - **Every time you connect your phone** (after unplugging/replugging)
   - **After Metro starts** for the first time
   - If you see "Unable to load script" error on device

   **Verification:**
   - Metro window should show bundling activity when you launch the app
   - App should load successfully without red error screen

### Run App

**In Android Studio:**
1. Ensure Metro is running (automatic if using [start-metro-background.bat](../start-metro-background.bat))
2. Ensure port forwarding is active: `adb reverse tcp:8081 tcp:8081`
3. Device should appear in dropdown (e.g., "Samsung SM-S928B")
4. Press `Shift + F10`

**Via CLI:**
```bash
cd apps/mobile
npm run android
```

### Troubleshooting Device Connection

**Error: "Unable to load script. Make sure you're either running Metro..."**

**Screenshot Reference:** Red error screen with stack trace starting with `loadJSBundleFromAssets`

**Root Cause:**
- App is installed and running, but can't connect to Metro bundler
- Port forwarding not configured or lost connection

**Solution:**

1. **Verify Metro is running:**
   - Look for "Metro Bundler" window or terminal showing "Dev server ready"

2. **Re-establish port forwarding:**
   ```bash
   adb reverse tcp:8081 tcp:8081
   ```

3. **Reload app:**
   - Tap "RELOAD (R, R)" on device
   - Or shake device → Reload

4. **Check ADB connection:**
   ```bash
   adb devices
   # Should show your device, not "unauthorized"
   ```

5. **If still failing, check Windows Firewall:**
   - Windows Security → Firewall & network protection
   - Allow an app through firewall → Node.js
   - Ensure both Private and Public networks are checked

---

## Next Steps

After successful build:

1. **Review [Development-Setup.md](Development-Setup.md)** for debugging workflows
2. **Configure permissions:** See [PERMISSIONS_SETUP.md](../PERMISSIONS_SETUP.md)
3. **Test camera integration:** Device linking QR code scanner
4. **Setup signing config** for release builds (future)

---

**Last Updated:** 2025-02-24
**Android Gradle Plugin:** 8.6.0
**Gradle Version:** 8.10.2
**Kotlin Version:** 2.0.21
**React Native Version:** 0.76.6
