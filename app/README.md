# 📱 Clndr App Module (`clndr/app`)

The `app` module serves as the primary entry point for the Clndr Android widget & calendar application. It orchestrates dependency injection, Glance widget host services, activity navigation, and theme initialization.

---

## 🏗️ Architecture & Component Layout

```text
app/
├── src/main/
│   ├── java/com/knownassurajit/clndr_widget/app/
│   │   ├── MainActivity.kt        # Compose activity and application entry point
│   │   ├── ClndrApplication.kt    # Application subclass and dependency setup
│   │   ├── shell/                 # Navigation, onboarding, settings, and app shell
│   │   ├── reminders/             # Alarm, notification, calendar, and boot handling
│   │   ├── widget/                # Widget pinning and refresh worker
│   │   └── settings/              # App preferences repository
│   ├── res/                       # Android XML drawables, values, strings, & launcher assets
│   └── AndroidManifest.xml        # App permissions, widget receiver declarations, entry points
├── build.gradle.kts               # Android App module dependencies & packaging rules
└── proguard-rules.pro             # R8 / ProGuard obfuscation & code shrinking rules
```

---

## ⚙️ Build & Verification Commands

```bash
# Build debug APK
./gradlew :app:assembleDebug

# Run app module unit tests
./gradlew :app:testDebugUnitTest

# Run Room DAO instrumentation tests (requires an emulator/device)
./gradlew :core:database:connectedDebugAndroidTest
```
