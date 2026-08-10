---
name: atdd
description: >
  ATDD (Acceptance Test-Driven Development) skill for Flutter. Extends the core TDD skill with
  V-Model top-down test derivation, BDD/Gherkin acceptance scenarios, MDTD model-driven coverage,
  and Flutter-specific tooling + CI/CD. Use when the user has a PRD/requirements and wants to
  build features with end-to-end traceability from business rules to code.
---

# ATDD for Flutter

> **This skill extends — never replaces — the core TDD skill.**
> The inner Red → Green → Refactor loop is unchanged. This skill wraps it in an outer acceptance loop
> and prescribes how to derive tests top-down from requirements.

---

## The Double Loop

```
OUTER (ATDD): Gherkin feature fails
  │
  └─► INNER (TDD):  Red → Green → Refactor   (per layer)
  │
  └─► All inner loops green → re-run Gherkin → outer loop turns green ✓
      = Business requirement confirmed as met
```

The outer loop enforces correctness from the user's perspective.
The inner loop enforces correctness at the code level. Neither is sufficient alone.

---

## Workflow (5 Phases)

### Phase 1 — Acceptance Contract (V-Model Top)

> Pair with QA/BA before any code is written.

- [ ] Convert PRD into a `.feature` file with `Scenario Outline` + `Examples` table
- [ ] `Examples` rows = ISP partitions: happy path, business edge cases, error states
- [ ] Get PM/BA sign-off — this file is the executable specification
- [ ] **Do not add technical edge cases here** (whitespace, nulls, malformed JSON) → those go in unit tests

See [bdd.md](bdd.md) for Gherkin patterns and `Scenario Outline` examples.

### Phase 2 — Architecture Contracts

> Derive interfaces from the signed-off feature file, not from imagination.

- [ ] Define Repository interfaces and return types from the `Examples` table data shapes
- [ ] Draw the BLoC FSM (states = nodes, events = edges) from the scenario steps
- [ ] Write the UseCase boolean rules and their MC/DC truth tables
- [ ] Confirm public interfaces with the team before proceeding

See [mdtd.md](mdtd.md) for the modeling approach per layer.

### Phase 3 — TDD Inner Loop (per layer, bottom-up)

For each layer (Repository → UseCase → BLoC → Widget → E2E), apply the core TDD cycle:

```
RED:    Write one failing test for one behavior
GREEN:  Minimal code to pass
REFACTOR: Clean up; run all tests
```

Derive technical edge cases directly into unit tests here — not into Gherkin.
Follow the tracer-bullet + incremental loop from the core TDD skill exactly.

See [flutter-layers.md](flutter-layers.md) for layer-specific test patterns and tools.

### Phase 4 — Close the Outer Loop

- [ ] Run `build_runner` to regenerate Gherkin step skeletons if `.feature` changed
- [ ] Implement step definitions (glue code) pointing to real app under test
- [ ] Execute full Gherkin suite — outer loop must turn green before PR is opened

### Phase 5 — Coverage Gate & CI

- [ ] Run `flutter test --coverage` and strip generated files
- [ ] Verify per-layer coverage targets (see [coverage.md](coverage.md))
- [ ] Run mutation tests on high-risk logic (nightly, not per PR)
- [ ] CI pipeline blocks merge if syntactic coverage < 80% or analysis fails

See [ci.md](ci.md) for the full GitHub Actions pipeline.

---

## Planning Checklist (before any code)

```
[ ] PRD exists and is scoped
[ ] Gherkin feature file written and signed off
[ ] Repository interfaces defined from Examples table
[ ] BLoC FSM drawn
[ ] UseCase MC/DC truth table written
[ ] Technical edge cases listed for unit tests
[ ] Team agreed on public interfaces
```

---

## Files in This Skill

| File | Contents |
|------|----------|
| `bdd.md` | Gherkin patterns, `Scenario Outline`, top-down derivation |
| `mdtd.md` | MDTD 4-lens model mapped to Flutter layers |
| `flutter-layers.md` | Test patterns + tools per layer (Repo, UseCase, BLoC, Widget, E2E) |
| `coverage.md` | Coverage criteria, targets, mutation testing |
| `ci.md` | GitHub Actions pipeline YAML |
