# Coverage

## Syntactic Coverage (Line / Branch)

```bash
# 1. Run tests + collect
flutter test --coverage

# 2. Strip generated files (critical — otherwise numbers are misleading)
dart pub global activate remove_from_coverage
remove_from_coverage -f coverage/lcov.info -r '\.g\.dart$|\.freezed\.dart$'

# 3. HTML report
genhtml coverage/lcov.info -o coverage/html
```

### Targets by Layer

| Layer | Line | Branch | Criterion |
|-------|------|--------|-----------|
| Repository | 85–95% | 80%+ | ISP: one test per partition |
| UseCase | 90–100% | 100% | MC/DC: each boolean independently flips outcome |
| BLoC | 95–100% | 100% | FSM: every state visited, every transition triggered |
| Widget | 60–70% | — | State-rendering matrix; boilerplate is noise |

> High line coverage ≠ meaningful tests. A test that calls a function without asserting detects nothing.

---

## Semantic Coverage — Mutation Testing

Mutation testing injects small faults (`>` → `>=`, `&&` → `||`) and checks whether tests catch them.

**Metric:** `Mutation Score = Killed Mutants / Total Mutants × 100%`

```bash
dart pub global activate mutation_test
mutation_test lib/validators/weight_validator.dart
```

**When to run:**
- High-risk logic only: validators, auth rules, pricing, permission checks
- In nightly CI pipeline — too slow for every PR

**Tool:** `mutation_test` (Dart)

---

## Coverage Criteria Reference

### Structural (White-Box)

| Criterion | Definition |
|-----------|-----------|
| Statement | % of executable lines hit at least once |
| Branch / Decision | % of True/False outcomes of `if`/`switch` exercised |
| Condition | Every boolean sub-expression evaluates to both T and F independently |
| MC/DC | Each sub-condition independently changes the overall decision outcome |
| Path | Every unique logical path from entry to exit (most rigorous) |

### Specification (Black-Box)

| Criterion | Definition |
|-----------|-----------|
| Requirements | % of requirements with at least one passing test |
| BVA | Tests endpoints and edges of valid/invalid input ranges |
| ISP | Divides inputs into equivalence classes; one rep value per class |

### Behavioral

| Criterion | Definition |
|-----------|-----------|
| Risk | High-consequence features tested more rigorously |
| Mutation | Faults injected; metric measures whether suite detects them |

---

## ISP Quick Reference

For any input parameter with a range, define partitions before writing tests:

| Partition | Range | Test Values |
|-----------|-------|------------|
| Invalid (below) | `< min` | `min - 0.1`, midpoint below |
| Valid | `min – max` | midpoint, `min`, `max` (BVA boundaries) |
| Invalid (above) | `> max` | `max + 0.1`, midpoint above |
| Non-numeric / null | — | `""`, `null`, `"abc"`, emoji |
