---
name: flutter-bloc-fsm
description: Design and implement Flutter BLoC features as a rigorous Finite State Machine (FSM). Produces the transition matrix, state/event sealed classes, BLoC handlers with FSM guards, use-case-based clean architecture, BlocObserver tracing, and bloc_test matrix coverage. Use when creating a BLoC feature, refactoring a BLoC, designing state/event classes, building a transition plan, or reviewing BLoC architecture. Triggers: "create bloc", "design bloc", "bloc feature", "state machine", "state transitions", "bloc FSM", "bloc architecture", "flutter state management".
---

# Flutter BLoC FSM

## Quick start

Before writing any Dart, complete the design checklist. Then implement top-to-bottom.

```
FSM → BLoC mapping
  Q  (states)      →  sealed @freezed XxxState
  Σ  (events)      →  sealed @freezed XxxEvent
  δ  (transitions) →  on<Event> handlers + FSM guards
  q₀ (init state)  →  super(XxxState.initial())
  F  (terminals)   →  states with no outgoing transitions
  λ  (UI output)   →  BlocBuilder  switch(state) { ... }
  ACT (side effect)→  BlocListener { ... }
```

> **Clean architecture rule:** BLoC depends on **use cases only** — never on repositories directly. Use cases return `Either<Failure, T>`.

## Design checklist

Run through this for every new BLoC, **before** creating any Dart files.

- [ ] **Q** — list every distinct UI condition as a named state (no boolean flags)
- [ ] **Σ** — list every user action and system signal as a named event (name after trigger, not target state)
- [ ] **q₀** — pick the single initial state
- [ ] **F** — identify intended terminal states (no outgoing transitions)
- [ ] **Δ matrix** — fill every (state × event) cell; see [REFERENCE.md → Transition Matrix](REFERENCE.md#transition-matrix)
  - Per row (state): which events make sense? which are impossible → `(ignore)`? which are illegal → `(!)`?
  - Per column (event): from which states can it arrive? what guard blocks invalid arrival states?
- [ ] **λ** — annotate UI output and ACT side effects per state
- [ ] **Reachability** — trace all paths from q₀; delete or wire any unreachable state
- [ ] **Implement** — states → events → use cases → BLoC handlers → UI consumption
- [ ] **Tests** — one `blocTest` per non-trivial Δ cell, named `δ(State, Event) → NextState`

## Workflows

### Design phase (steps 1–7)
See [REFERENCE.md → Design Process](REFERENCE.md#design-process) for the full step-by-step with filled examples.

### Implementation phase (step 8)
See [REFERENCE.md → Implementation](REFERENCE.md#implementation) for state, event, use-case, BLoC, and UI code patterns.

### Testing
See [REFERENCE.md → Testing](REFERENCE.md#testing) for `bloc_test` matrix coverage patterns.

### Anti-patterns to avoid
See [REFERENCE.md → Anti-Patterns](REFERENCE.md#anti-patterns) for the six most common FSM violations with fixes.

## Complete example

See [EXAMPLES.md](EXAMPLES.md) for a full Auth feature walkthrough: FSM spec → transition matrix → reachability check → use cases → BLoC implementation.
