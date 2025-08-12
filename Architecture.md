> [!WARNING]
> This page is under review and may contain incorrect information.

This page outlines the technical structure of Xolmis Mobile, including folder organization, state management, and data flow.

# Folder Structure

```
lib/ 
├── core/               # Shared utilities, constants, and base classes 
├── data/               # Models, repositories, and data sources 
├── features/           # Feature-specific modules (e.g., nests, specimens) 
├── localization/       # i18n setup and translations 
├── services/           # Background tasks, notifications, permissions 
├── ui/                 # Widgets, screens, and UI components 
└── main.dart           # App entry point
```

# State Management

Xolmis uses **Provider** for dependency injection and state management. Each feature module has its own `ChangeNotifier` or `StateNotifier` to encapsulate logic.

# Data Layer

- **Local Database**: SQLite via `sqflite`
- **Repositories**: Abstract data access for each module
- **Models**: Plain Dart classes with `fromJson` / `toJson` methods

# Modular Design

Each feature is self-contained:
- UI components
- Data models
- Repository
- State management

This makes it easy to maintain and scale the app.
