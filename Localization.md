> [!WARNING]
> This page is under review and may contain incorrect information.

Xolmis Mobile supports internationalization (i18n) using Flutter’s `flutter_localizations` and `intl`.

# Supported Languages

- English (`en`)
- Portuguese (`pt`)
- Spanish (`es`) *(planned)*

# Setup

## 1. Add `intl` to `pubspec.yaml`

```yaml
dependencies:
  flutter_localizations:
    sdk: flutter
  intl: ^0.18.0
```

## 2. Create ARB Files

Located in `lib/l10n/`:

- `intl_en.arb`
- `intl_pt.arb`

Each file contains key-value pairs:

```json
{
  "appTitle": "Xolmis Mobile",
  "exportSuccess": "Export completed successfully."
}
```

## 3. Generate Localization Code

Run:

```bash
flutter gen-l10n
```

This creates `S.dart` with localized getters.

## 4. Use in Widgets

```dart
Text(S.of(context).exportSuccess);
```

# Locale Resolution

Handled in `MaterialApp`:

```dart
localizationsDelegates: [
  S.delegate,
  FleatherLocalizations.delegate,
  ...GlobalMaterialLocalizations.delegates,
],
supportedLocales: S.supportedLocales,
```

# Testing

Use `flutter_localizations` and mock `Locale` settings to test translations.
