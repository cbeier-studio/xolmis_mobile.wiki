> [!WARNING]
> This page is under review and may contain incorrect information.

This page outlines the technical structure of Xolmis Mobile, including folder organization, state management, and data flow.

# Folder Structure

```
lib/ 
├── core/               # Constants, enums and global variables 
├── data/               # Models, repositories, and data sources 
|   ├── daos/           # Data access objects 
|   ├── database/       # Database helpers 
|   └── models/         # Data models 
├── generated/          # Generated files of translations 
├── l10n/               # i18n setup and translations 
├── providers/          # Background tasks, notifications, permissions 
├── screens/            # Screens and dialogs 
|   ├── images/       
|   ├── inventory/        
|   ├── journal/        
|   ├── nest/       
|   ├── settings/       
|   ├── specimen/       
|   └── statistics/       
├── services/           # Background tasks, notifications, permissions 
├── utils/              # Shared utilities, constants 
├── widgets/            # Widgets and UI components 
├── main.dart           # App entry point
└── main_screen.dart    # App main screen
```

# State Management

Xolmis uses **Provider** for dependency injection and state management. Each feature module has its own `ChangeNotifier` or `StateNotifier` to encapsulate logic.

# Data Layer

- **Local Database**: SQLite via `sqflite`
- **Data Access Objects (DAOs)**: Data access for each module
- **Models**: Plain Dart classes with `fromJson` / `toJson` methods

# Modular Design

Each feature is self-contained:
- UI components
- Data models
- Data Access Objects
- State management

This makes it easy to maintain and scale the app.
