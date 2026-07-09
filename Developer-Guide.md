> [!WARNING]
> This page is under review and may contain incorrect information.

Welcome to the Xolmis Mobile developer onboarding guide. This page will help you set up the project locally, understand the workflow, and contribute effectively.

# Getting Started

## 1. Clone the Repository

```bash
git clone https://github.com/xolmis-mobile/xolmis-mobile.git
cd xolmis-mobile
```

## 2. Install Dependencies

Ensure you have Flutter installed. Then run:

```bash
flutter pub get
```

## 3. Sign the app

To compile Android App Bundles you will need to [sign the app](https://developer.android.com/studio/publish/app-signing).

Put the upload key file generated while signing the app in the following folder: `android/app`

Create a `key.properties` file in the `android` folder with the following content:

```
properties
storePassword=yourPassword
keyPassword=yourPassword
keyAlias=yourAlias
storeFile=yourUploadKeyFileName
```

## 4. Generate Localization Files

```bash
flutter pub run intl_utils:generate
```

## 5. Run the App

```bash
flutter run
```

## 6. Build the app

### Android

```bash
flutter build apk --release
flutter build appbundle --release
```

### iOS/iPadOS

```bash
flutter build ipa --release
```

# Testing

Run unit and widget tests:

```bash
flutter test
```

Use `mockito` for mocking services and repositories.

# Development Workflow

- Each feature lives in its own folder under `lib/features/`
- Use `Provider` for state management
- Follow the MVVM pattern: Model → View → ViewModel

# Code Style

- Use `dart format` to format code
- Follow Dart/Flutter naming conventions
- Avoid logic in UI widgets — delegate to ViewModels

# Branching Strategy

- `main`: Stable release
- `dev`: Active development
- `feature/*`: New features
- `fix/*`: Bug fixes

# Contributing

- Fork the repo
- Create a feature branch
- Submit a pull request with a clear description
- Link issues if applicable

# Documentation

Update the Wiki when adding new features or changing architecture. Use Markdown and keep it concise.

# Troubleshooting

- If localization fails, re-run `intl_utils`
- If exports don’t work, check storage permissions
- For background tasks, verify WorkManager setup in `AndroidManifest.xml`
