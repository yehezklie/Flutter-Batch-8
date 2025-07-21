# Copilot Instructions for `flutter_batch_8`

## Project Overview
- This is a standard Flutter application targeting mobile (Android/iOS), web, desktop (Windows, macOS, Linux).
- Main entry point: `lib/main.dart` (uses `MyApp` and `MyHomePage` widgets).
- Follows default Flutter project structure and conventions.

## Key Workflows
- **Build & Run:**
  - Use `flutter run` to launch the app on a connected device or emulator.
  - Use `flutter build <platform>` for production builds (see [Flutter docs](https://docs.flutter.dev/deployment)).
- **Testing:**
  - Run all widget tests with `flutter test` (see `test/widget_test.dart` for example).
- **Linting & Analysis:**
  - Run `flutter analyze` to check for code issues. Lint rules are defined in `analysis_options.yaml` and extend `flutter_lints`.
- **Dependency Management:**
  - Use `flutter pub get` to fetch dependencies. Update versions in `pubspec.yaml`.

## Project-Specific Conventions
- No custom architectural patterns or folder structures beyond Flutter defaults.
- All business logic and UI are currently in `lib/main.dart`.
- No custom build scripts or CI/CD configuration present.
- No custom code generation or external API integration as of this version.

## Integration Points
- Uses only core Flutter and `cupertino_icons` (see `pubspec.yaml`).
- No platform-specific code or plugins beyond what Flutter generates by default.

## Examples
- To add a new screen, create a new widget in `lib/` and set it as `home` in `MaterialApp`.
- To add a dependency, update `pubspec.yaml` and run `flutter pub get`.
- To run tests: `flutter test`.

## References
- [Flutter Official Documentation](https://docs.flutter.dev/)
- See `README.md` for more getting started resources.

---
If you add custom architecture, workflows, or integrations, update this file to help future AI agents and developers.
