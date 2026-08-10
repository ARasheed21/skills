# CI/CD Pipeline

Automate the full V-Model test process on every pull request.
Pipeline blocks merge if coverage gate or static analysis fails.

---

## GitHub Actions — Full Pipeline

```yaml
# .github/workflows/flutter_ci.yml
name: Flutter CI

on: pull_request

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2

      - run: flutter pub get

      # 1. Code generation (freezed, mocktail, bdd_widget_test skeletons)
      - run: dart run build_runner build --delete-conflicting-outputs

      # 2. Static analysis
      - run: flutter analyze

      # 3. Unit + Widget tests with coverage
      - run: flutter test --coverage

      # 4. Strip generated files from coverage data
      - run: dart pub global activate remove_from_coverage
      - run: remove_from_coverage -f coverage/lcov.info -r '\.g\.dart$|\.freezed\.dart$'

      # 5. Enforce coverage gate (blocks merge if below threshold)
      - uses: verygoodopensource/very_good_coverage@v3
        with:
          path: ./coverage/lcov.info
          min_coverage: 80

      # 6. BDD / Acceptance tests (on emulator — runs after unit tests pass)
      - run: flutter test test/gherkin_test_runner.dart

  mutation:
    runs-on: ubuntu-latest
    # Nightly only — mutation testing is slow
    if: github.event_name == 'schedule'
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
      - run: flutter pub get
      - run: dart pub global activate mutation_test
      - run: mutation_test lib/core/
```

---

## Pipeline Stage Summary

| Stage | Tool | Blocks PR? |
|-------|------|-----------|
| Code generation | `build_runner` | Yes (build must succeed) |
| Static analysis | `flutter analyze` | Yes |
| Unit + Widget tests | `flutter test --coverage` | Yes |
| Coverage gate | `very_good_coverage` ≥ 80% | Yes |
| Acceptance (BDD) | `flutter_gherkin` suite | Yes |
| Mutation tests | `mutation_test` | No (nightly only) |

---

## pubspec.yaml — Testing Dependencies

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  bloc_test: ^9.0.0
  mocktail: ^1.0.0
  flutter_gherkin: ^3.0.0
  bdd_widget_test: ^1.0.0
  build_runner: ^2.0.0
  remove_from_coverage: ^1.0.0
  integration_test:
    sdk: flutter
  # Optional: for Patrol E2E
  patrol: ^3.0.0
```
