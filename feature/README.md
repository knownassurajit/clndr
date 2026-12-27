# 🎨 Clndr Feature Modules (`clndr/feature`)

The `feature` directory contains regular Gradle modules for Clndr's life-grid, milestone, and widget interfaces.

---

## 📂 Feature Module Inventory

```text
feature/
├── lifegrid/              # Life-grid, year-calendar, and year-progress screens
├── milestones/            # Milestone list and edit screens with ViewModels
└── widgets/               # Jetpack Glance life, year, and goals widgets
```

---

## 🛠️ Components

- **`lifegrid`**: Implements `LifeGridScreen.kt`, `YearCalendarScreen.kt`, and `YearProgressScreen.kt`.
- **`milestones`**: Implements milestone list and editor screens; persistence and reminder scheduling are implemented in `core/domain` and the application module.
- **`widgets`**: Implements Glance widgets, shared widget UI, and refresh behavior.
