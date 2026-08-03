---
name: flutter-code-smell-checker
description: Detect, explain, and refactor the 12 classic code smells in Flutter/Dart codebases. Covers Duplicated Code, Long Method, Conditional Complexity, Primitive Obsession, Indecent Exposure, Solution Sprawl, Different Interfaces, Lazy Class, Large Class, Switch Statements, Combinatorial Explosion, and Oddball Solution. Use when user shares Flutter or Dart code for review, asks about code quality, refactoring, clean code, design patterns, or mentions any of the 12 smell names.
---

# Flutter Code Smell Checker

## Quick Start

When given Flutter/Dart code:
1. Scan for all 12 smells (see checklist below)
2. Report each smell found with a one-line reason
3. Show the bad snippet → then the refactored fix
4. End with a priority order: fix highest-impact smells first

---

## Detection Checklist

Run through each smell in order:

- [ ] **Duplicated Code** — same widget tree or logic in 2+ places
- [ ] **Long Method** — `build()` or any method over ~30 lines
- [ ] **Conditional Complexity** — nested `if/else` deeper than 2 levels
- [ ] **Primitive Obsession** — raw `String`/`int` used for email, phone, age, money
- [ ] **Indecent Exposure** — public mutable fields on `ChangeNotifier` or BLoC
- [ ] **Solution Sprawl** — validation/logic copy-pasted across UI + BLoC + model
- [ ] **Different Interfaces** — two services doing the same job with different method names
- [ ] **Lazy Class** — a class with only one method that wraps a simple operation
- [ ] **Large Class** — class over ~200 lines or with more than ~5 dependencies
- [ ] **Switch Statements** — same `switch` on the same type repeated in multiple places
- [ ] **Combinatorial Explosion** — subclass count growing as features multiply (N×M pattern)
- [ ] **Oddball Solution** — one file uses a different pattern than the rest of the codebase

---

## Workflow

### Step 1 — Triage
List every smell found, one line each:
```
🔴 Long Method   — build() is 87 lines in ProductScreen
🟡 Lazy Class    — PriceFormatter has one method
🟢 No issues     — state management is consistent
```
Severity: 🔴 High (breaks maintainability) | 🟡 Medium (worth fixing soon) | 🟢 Low / Fine

### Step 2 — Explain & Fix
For each 🔴 or 🟡 smell, show:
- **Why it's a problem** (one sentence)
- **Bad code** (the relevant snippet)
- **Fixed code** (with the correct pattern applied)
- **Pattern used** (e.g., Extract Widget, Value Object, Decorator)

### Step 3 — Prioritize
Give a numbered fix order based on impact. Fix smells that cause bugs first
(Indecent Exposure, Solution Sprawl), then readability (Long Method, Large Class),
then nice-to-haves (Lazy Class, Oddball Solution).

---

## Quick Fix Map

| Smell | Fix Pattern |
|---|---|
| Duplicated Code | Extract Widget / Pull Up Method |
| Long Method | Compose Method → `_buildX()` helpers |
| Conditional Complexity | Strategy Pattern / Map Lookup |
| Primitive Obsession | Value Objects (`EmailAddress`, `Age`) |
| Indecent Exposure | Private fields + unmodifiable getters |
| Solution Sprawl | Single `ValidationService` or Value Object |
| Different Interfaces | Adapter Pattern + shared abstract class |
| Lazy Class | Inline as Dart `extension` |
| Large Class | Extract Class (split by responsibility) |
| Switch Statements | Enum `extension` / Polymorphism |
| Combinatorial Explosion | Decorator Pattern |
| Oddball Solution | Standardize to team's chosen pattern |

---

## Advanced Reference

See [REFERENCE.md](REFERENCE.md) for full before/after code for all 12 smells.
See [EXAMPLES.md](EXAMPLES.md) for complete real-world review sessions.
