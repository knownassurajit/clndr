# 📦 Clndr Core Modules (`clndr/core`)

The core Gradle modules provide shared date calculations, persistence, domain operations, and design-system components.

---

## 🏗️ Module Structure

```text
core/
├── database/       # Room database, MilestoneEntity, DAO, and migrations
├── datetime/       # Pure-JVM life-grid, progress, and sunrise/sunset calculations
├── designsystem/   # Shared Compose components, theme, and tokens
└── domain/         # Milestone models, repository, scheduling, and use cases
```

---

## ⚙️ Testing

```bash
# Pure-JVM calculation tests
./gradlew :core:datetime:test

# Room DAO instrumentation tests (requires an emulator/device)
./gradlew :core:database:connectedDebugAndroidTest
```
