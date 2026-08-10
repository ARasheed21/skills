# BDD & Gherkin

## Core Principle

The `.feature` file is the **executable specification** signed off by the PM.
It is the acceptance contract — every row in `Examples` is a business rule, not a technical detail.

---

## Basic Pattern

```gherkin
# test/features/weight.feature
Feature: Weight Validation

  Scenario Outline: ISP partition coverage
    Given the app is loaded
    When the user enters "<input>" into the weight field
    And taps save
    Then they should see "<outcome>"

    Examples:
      | input | outcome                         |
      | 29.9  | Weight must be at least 30.0 kg |
      | 75.5  | Weight saved successfully!      |
      | 250.1 | Weight cannot exceed 250.0 kg   |
      | abc   | Please enter a valid number     |
```

Each `Examples` row = one ISP partition (invalid low, valid, invalid high, non-numeric).

---

## Enterprise Pattern — Multi-Condition Rules

For features with interacting rules, the `Examples` table becomes a decision matrix:

```gherkin
Feature: Checkout Pipeline

  Background:
    Given the app is initialized
    And the user wallet balance is "150.00" USD

  Scenario Outline: Checkout paths across inventory and balance boundaries
    Given inventory has "<stock>" units at "<price>" USD
    When the user adds "<qty>" units and applies promo "<promo>"
    And taps Confirm Order
    Then they see "<feedback>"
    And wallet shows "<balance>" USD

    Examples:
      | stock | price  | qty | promo     | feedback                     | balance |
      | 10    | 50.00  | 2   | NONE      | Order Placed Successfully!   | 50.00   |
      | 5     | 100.00 | 1   | SAVE20    | Order Placed Successfully!   | 70.00   |
      | 3     | 60.00  | 5   | NONE      | Insufficient product stock!  | 150.00  |
      | 20    | 200.00 | 1   | NONE      | Insufficient wallet balance! | 150.00  |
      | 15    | 80.00  | 2   | INVALID99 | Invalid promo code           | 150.00  |
```

---

## Top-Down Derivation

One `Examples` row drives tests at every architecture layer:

| Layer | Derived Test | What It Verifies |
|-------|-------------|-----------------|
| Repository | `fetchProduct returns ProductEntity from raw JSON` | JSON → domain entity mapping |
| UseCase | `calculateDiscount returns 80.0 for SAVE20` | Business math |
| BLoC | `blocTest(..., expect: [Processing(), Success()])` | Event → state sequence |
| Widget | `expect(find.text('\$80.00'), findsOneWidget)` | Discounted price renders |
| E2E | `Full checkout with coupon completes` | Full user journey |

Every derived test traces back to a signed-off business rule. No orphan tests.

---

## Business vs. Technical Edge Cases

| Type | Where it lives | Examples |
|------|---------------|---------|
| Business (user-facing) | `Examples:` table row | Expired coupon, zero stock, overdraft |
| Technical (code-facing) | Unit tests only | Leading whitespace, emoji, null payload, double decimal |

```dart
// These derive from a Gherkin step — no new .feature rows needed
test('should handle leading/trailing whitespace in promo code');
test('should reject emoji in price field');
test('should reject malformed JSON payload');
```

---

## Type-Safe Step Generation (Preventing Semantic Drift)

```bash
# pubspec.yaml: add bdd_widget_test
dart run build_runner build
```

`build_runner` reads your `.feature` file and generates Dart step skeletons automatically.
Fill in implementation logic only — no manual regex matching.
If PM updates the Gherkin matrix, skeletons regenerate on next build → always in sync.

**Tools:** `flutter_gherkin`, `bdd_widget_test` + `build_runner`
