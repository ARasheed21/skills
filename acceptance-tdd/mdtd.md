# Model-Driven Test Design (MDTD)

MDTD separates **what** to test from **how** to test it.
Every artifact goes through the same 4-step process:

```
Artifact → 1. Model It → 2. Apply Criteria → 3. Write Abstract Tests → 4. Implement Concrete Tests
```

---

## The 4 Modeling Lenses

| Model | What It Captures | Flutter Use |
|-------|-----------------|------------|
| **Input Domain (ISP)** | Equivalence partitions + boundary values | Repository payloads, validator inputs, UseCase params |
| **Graph (FSM / CFG)** | States (nodes) + transitions (edges) | BLoC state machines, page navigation flows |
| **Logical Expression** | Boolean formulas from business rules | UseCase rules, driving MC/DC coverage |
| **Syntactical / Grammar** | Structural mutations, malformed inputs | JSON parsing, API error codes, form validation |

---

## Flutter Layer Mapping

| Flutter Layer | V-Model Phase | Primary MDTD Model | What to Test |
|--------------|--------------|-------------------|-------------|
| **Repository** | Detailed Design | Input Domain + Syntactical | JSON serialization, status code mapping, exception types |
| **UseCase** | Detailed Design | Logical Expression + Input Domain | Business rule booleans, MC/DC truth table |
| **BLoC / Cubit** | Functional Specs | Graph + Logical Expression | State transitions, event → state sequences |
| **Widget** | Functional Specs | Graph (FSM) | Rendering per injected state, tap triggers |
| **E2E** | User Requirements | Graph (High-Level) | Full user journeys, page navigation edges |

---

## Applying MDTD Before Writing Tests

### Step 1 — Repository: ISP Analysis

Before writing any Dart:

```
API: GET /users/{id}

Partitions:
  P1 — 200 OK + valid JSON    → returns User entity
  P2 — 200 OK + empty body    → throws FormatException
  P3 — 401 Unauthorized       → throws AuthException
  P4 — 503 Timeout            → throws NetworkException
  P5 — 200 OK + wrong schema  → throws FormatException
```

Each partition becomes one test. No more, no fewer.

### Step 2 — UseCase: MC/DC Truth Table

Business rule: `canView = (isLoggedIn && !isBanned) || isAdmin`

| # | isLoggedIn | isBanned | isAdmin | canView | Purpose |
|---|-----------|---------|--------|--------|---------|
| 1 | T | F | F | T | baseline |
| 2 | T | T | F | F | `!isBanned` flips outcome |
| 3 | F | F | F | F | `isLoggedIn` flips outcome |
| 4 | F | T | T | T | `isAdmin` overrides all |

MC/DC requires each variable to independently flip the outcome — minimum 4 tests here.

### Step 3 — BLoC: FSM Diagram

Draw before writing tests:

```
Initial ──FetchEvent──► Fetching ──► Success(data)
                                └──► Failure(error)
Failure ──RetryEvent──► Fetching
```

Tests needed: one per edge (arrow). State coverage = visit every node.
Transition coverage = trigger every edge.

### Step 4 — Widget: State-Rendering Matrix

| Injected State | Expected Widget |
|---------------|----------------|
| `Initial()` | Empty / placeholder |
| `Fetching()` | `CircularProgressIndicator` |
| `Success(posts)` | `ListView` with items |
| `Failure(msg)` | Snackbar / error text |

One `testWidgets` per row — inject state via `whenListen`, assert rendered widget.
