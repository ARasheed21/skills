# Flutter BLoC FSM — Reference

## Transition Matrix

Build before writing any Dart. Rows = states, columns = events, cells = `NextState / OutputType`.

```
           │  EventA      │  EventB        │  EventC       │
───────────┼──────────────┼────────────────┼───────────────┤
InitState  │ StateB / UI  │ (ignore)       │ StateC / ACT  │
StateB     │ (ignore)     │ StateC / UI    │ InitState / ─ │
StateC     │ StateB / UI  │ (ignore)       │ (ignore)      │
ErrorState │ InitState /─ │ (ignore)       │ (ignore)      │
```

| Symbol | Meaning |
|--------|---------|
| `/ UI` | BlocBuilder triggers widget rebuild |
| `/ ACT` | BlocListener fires: navigate, dialog, toast |
| `/ UI+ACT` | Rebuild + side effect |
| `/ ─` | Intermediate state, no direct output |
| `(ignore)` | Event discarded in this state; guard with `return` |
| `(!)` | Illegal transition; assert or log warning |

**Moore rule:** `UI = f(State)` — BlocBuilder renders purely from state, never from which event caused it. For one-time side effects, use a transient state that BlocListener catches, then emit the final state.

---

## Design Process

### Step 1 — Name the feature

```
Feature:  <FeatureName>
BLoC:     <FeatureName>Bloc
Path:     lib/features/<feature_name>/bloc/
```

### Step 2 — Identify all states (Q)

Ask: *"What are all the distinct conditions this feature's UI can be in?"*

| Question | → State category |
|----------|-----------------|
| What shows on first load? | Initial |
| What shows during async work? | Loading / Processing |
| What shows on success? | Loaded / Success (one per distinct success scenario) |
| What shows on failure? | Error / Failure |
| Is there a "no going back" condition? | Terminal |
| Does the UI need to see an intermediate step? | Transient |

```
Q = {
  ProductListInitial,
  ProductListLoading,
  ProductListLoaded,   // carries List<Product>
  ProductListEmpty,    // consciously distinct from Loaded([])
  ProductListError,    // carries String message
}
```

> ⚠️ Boolean flags (`isLoading`, `hasError`) on one class = 2ⁿ implicit states. Name every state explicitly.

### Step 3 — Identify all events (Σ)

Ask: *"What user actions or system signals can change this feature's state?"*

| Source | Examples |
|--------|---------|
| Screen lifecycle | `Started`, `Resumed` |
| User gestures | `Refreshed`, `Retried`, `ItemSelected(id)` |
| Form actions | `SubmitPressed`, `FieldChanged` |
| Pagination | `NextPageRequested` |
| External signals | `TokenExpired`, `WebSocketMessageReceived` |

```
Σ = {
  ProductListStarted,
  ProductListRefreshed,
  ProductListRetried,
  ProductListItemSelected(productId),
}
```

> Events are named after **triggers**, not target states. ❌ `SetLoadingEvent` → ✅ `ProductListStarted`.

### Step 4 — Set q₀ and F

```
q₀ = ProductListInitial          // passed to super() in BLoC constructor

F  = {}                          // no terminal; user can always refresh
// or:
F  = { OrderPlaced }             // terminal; navigate away, feature done
```

### Step 5 — Build the transition matrix (Δ)

Fill every cell. Decide each one intentionally.

```
              │ Started │ Refreshed │ Retried │ ItemSelected(id)
──────────────┼─────────┼───────────┼─────────┼──────────────────
Initial       │Loading/─│ (ignore)  │(ignore) │ (ignore)
Loading       │(ignore) │ (ignore)  │(ignore) │ (ignore)
Loaded(data)  │(ignore) │Loading/UI │(ignore) │ Loaded/ACT(nav)
Error(msg)    │(ignore) │ (ignore)  │Loading/─│ (ignore)
Empty         │(ignore) │Loading/UI │(ignore) │ (ignore)
```

**Per row (state):** Which events make sense here? Which are impossible → `(ignore)`? Which are illegal → `(!)`?

**Per column (event):** From which states can it legitimately arrive? What guard blocks invalid arrival states?

### Step 6 — Annotate outputs (λ)

```
State           λ(state) — UI                        ACT side effect
──────────────────────────────────────────────────────────────────────
Initial         Empty scaffold or spinner             —
Loading         Full-screen CircularProgressIndicator —
Loaded(data)    ListView of products                  ItemSelected → navigate
Error(message)  Error widget + retry button           —
Empty           "No products found" + refresh         —
```

### Step 7 — Verify reachability

Trace every path from q₀. Every defined state must be reachable.

```
q₀ = Initial
  + Started → Loading
    → Loaded (success)        ✅
    → Empty  (empty list)     ✅
    → Error  (failure)        ✅
      + Retried → Loading     ✅ (cycle)

All states reachable ✅
```

| Category | Reachable | Terminal | Action |
|----------|-----------|----------|--------|
| Active | ✅ | ❌ | Has outgoing transitions — normal |
| Intended terminal | ✅ | ✅ | Feature ends here by design |
| Error recovery | ✅ | ❌ | Must have ≥ 1 retry/back transition |
| Unreachable defined | ❌ | any | **Delete or add missing transition** |
| Implicit (flag-based) | ⚠️ | n/a | **Replace with explicit named states** |

---

## Implementation

### Directory structure

```
lib/features/<feature>/
├── bloc/
│   ├── <feature>_bloc.dart
│   ├── <feature>_event.dart
│   └── <feature>_state.dart
├── domain/
│   ├── models/
│   └── usecases/
│       └── <action>_usecase.dart   ← BLoC calls these, never repos directly
├── data/
│   └── <feature>_repository.dart
└── ui/
    └── <feature>_screen.dart
```

### States (Q)

```dart
// <feature>_state.dart
@freezed
sealed class ProductListState with _$ProductListState {
  const factory ProductListState.initial()                        = ProductListInitial;
  const factory ProductListState.loading()                        = ProductListLoading;
  const factory ProductListState.loaded({required List<Product> products}) = ProductListLoaded;
  const factory ProductListState.empty()                          = ProductListEmpty;
  const factory ProductListState.error({required String message}) = ProductListError;
}
```

### Events (Σ)

```dart
// <feature>_event.dart
@freezed
sealed class ProductListEvent with _$ProductListEvent {
  const factory ProductListEvent.started()                          = ProductListStarted;
  const factory ProductListEvent.refreshed()                        = ProductListRefreshed;
  const factory ProductListEvent.retried()                          = ProductListRetried;
  const factory ProductListEvent.itemSelected({required String productId}) = ProductListItemSelected;
}
```

### Use cases (domain layer)

```dart
// domain/usecases/get_products_usecase.dart
class GetProductsUseCase {
  final ProductRepository _repository;
  GetProductsUseCase(this._repository);
  Future<Either<Failure, List<Product>>> call() => _repository.getProducts();
}

// domain/usecases/select_product_usecase.dart
class SelectProductUseCase {
  final ProductRepository _repository;
  SelectProductUseCase(this._repository);
  Future<Either<Failure, Unit>> call(String productId) =>
      _repository.recordSelection(productId);
}
```

### BLoC (δ — handlers + FSM guards)

```dart
// <feature>_bloc.dart
class ProductListBloc extends Bloc<ProductListEvent, ProductListState> {
  final GetProductsUseCase _getProducts;
  final SelectProductUseCase _selectProduct;

  ProductListBloc({
    required GetProductsUseCase getProducts,
    required SelectProductUseCase selectProduct,
  })  : _getProducts = getProducts,
        _selectProduct = selectProduct,
        super(const ProductListState.initial()) {
    on<ProductListStarted>(_onStarted);
    on<ProductListRefreshed>(_onRefreshed);
    on<ProductListRetried>(_onRetried);
    on<ProductListItemSelected>(_onItemSelected);
  }

  /// δ(Initial, Started) → Loading → (Loaded | Empty | Error)
  /// δ(Loading, Started) → (ignore)
  Future<void> _onStarted(ProductListStarted event, Emitter<ProductListState> emit) async {
    if (state is ProductListLoading) return;
    await _fetchProducts(emit);
  }

  /// δ(Loaded | Empty, Refreshed) → Loading → (Loaded | Empty | Error)
  /// δ(*,              Refreshed) → (ignore)
  Future<void> _onRefreshed(ProductListRefreshed event, Emitter<ProductListState> emit) async {
    if (state is! ProductListLoaded && state is! ProductListEmpty) return;
    await _fetchProducts(emit);
  }

  /// δ(Error, Retried) → Loading → (Loaded | Empty | Error)
  /// δ(*,     Retried) → (ignore)
  Future<void> _onRetried(ProductListRetried event, Emitter<ProductListState> emit) async {
    if (state is! ProductListError) return;
    await _fetchProducts(emit);
  }

  /// δ(Loaded, ItemSelected) → Loaded / ACT(navigate)
  /// δ(*,      ItemSelected) → (ignore)
  Future<void> _onItemSelected(ProductListItemSelected event, Emitter<ProductListState> emit) async {
    if (state is! ProductListLoaded) return;
    final result = await _selectProduct(event.productId);
    result.fold(
      (failure) => emit(ProductListState.error(message: failure.message)),
      (_)       => emit(ProductListState.loaded(   // ACT fired by BlocListener
          products: (state as ProductListLoaded).products)),
    );
  }

  Future<void> _fetchProducts(Emitter<ProductListState> emit) async {
    emit(const ProductListState.loading());
    final result = await _getProducts();
    result.fold(
      (failure) => emit(ProductListState.error(message: failure.message)),
      (products) => products.isEmpty
          ? emit(const ProductListState.empty())
          : emit(ProductListState.loaded(products: products)),
    );
  }
}
```

### UI consumption (λ)

```dart
// BlocBuilder — Moore output, pure function of state
BlocBuilder<ProductListBloc, ProductListState>(
  builder: (context, state) => switch (state) {
    ProductListInitial()                    => const SizedBox.shrink(),
    ProductListLoading()                    => const Center(child: CircularProgressIndicator()),
    ProductListLoaded(:final products)      => ProductListView(products: products),
    ProductListEmpty()                      => const EmptyView(message: 'No products found'),
    ProductListError(:final message)        => ErrorView(
        message: message,
        onRetry: () => context.read<ProductListBloc>().add(const ProductListEvent.retried()),
      ),
  },
),

// BlocListener — ACT side effects only
BlocListener<ProductListBloc, ProductListState>(
  listenWhen: (prev, curr) => curr is ProductListLoaded && prev is! ProductListLoaded,
  listener: (context, state) {
    // e.g. navigate to detail if a selectedId is present on the state
  },
),
```

### BlocObserver (transition tracing)

```dart
class AppBlocObserver extends BlocObserver {
  @override
  void onTransition(Bloc bloc, Transition transition) {
    super.onTransition(bloc, transition);
    debugPrint('[${bloc.runtimeType}] '
        '${transition.currentState.runtimeType} '
        '+ ${transition.event.runtimeType} '
        '→ ${transition.nextState.runtimeType}');
  }

  @override
  void onError(BlocBase bloc, Object error, StackTrace stackTrace) {
    debugPrint('[${bloc.runtimeType}] ERROR: $error');
    super.onError(bloc, error, stackTrace);
  }
}

void main() {
  Bloc.observer = AppBlocObserver();
  runApp(const MyApp());
}
```

---

## Testing

One `blocTest` per non-trivial Δ cell. Name: `δ(State, Event) → NextState`.

```dart
group('ProductListBloc FSM', () {
  late MockGetProductsUseCase mockGetProducts;
  late MockSelectProductUseCase mockSelectProduct;

  setUp(() {
    mockGetProducts  = MockGetProductsUseCase();
    mockSelectProduct = MockSelectProductUseCase();
  });

  ProductListBloc buildBloc() => ProductListBloc(
        getProducts: mockGetProducts,
        selectProduct: mockSelectProduct,
      );

  // ── Row: Initial ──────────────────────────────────────────────────
  group('from Initial', () {
    blocTest<ProductListBloc, ProductListState>(
      'δ(Initial, Started) → Loading → Loaded',
      build: buildBloc,
      setUp: () => when(() => mockGetProducts())
          .thenAnswer((_) async => Right(mockProducts)),
      act: (bloc) => bloc.add(const ProductListEvent.started()),
      expect: () => [
        const ProductListState.loading(),
        ProductListState.loaded(products: mockProducts),
      ],
    );

    blocTest<ProductListBloc, ProductListState>(
      'δ(Initial, Retried) → (ignore)',
      build: buildBloc,
      act: (bloc) => bloc.add(const ProductListEvent.retried()),
      expect: () => [],
    );
  });

  // ── Row: Error ────────────────────────────────────────────────────
  group('from Error', () {
    blocTest<ProductListBloc, ProductListState>(
      'δ(Error, Retried) → Loading → Loaded',
      build: buildBloc,
      seed: () => const ProductListState.error(message: 'Network error'),
      setUp: () => when(() => mockGetProducts())
          .thenAnswer((_) async => Right(mockProducts)),
      act: (bloc) => bloc.add(const ProductListEvent.retried()),
      expect: () => [
        const ProductListState.loading(),
        ProductListState.loaded(products: mockProducts),
      ],
    );

    blocTest<ProductListBloc, ProductListState>(
      'δ(Error, Refreshed) → (ignore)',
      build: buildBloc,
      seed: () => const ProductListState.error(message: 'Network error'),
      act: (bloc) => bloc.add(const ProductListEvent.refreshed()),
      expect: () => [],
    );
  });
});
```

---

## Anti-Patterns

### ❌ Boolean flag explosion
```dart
// BAD — 2³ = 8 implicit states
class ProductState {
  final bool isLoading;
  final bool hasError;
  final bool isEmpty;
  final List<Product> products;
}
```
✅ **Fix:** One sealed/freezed variant per distinct UI condition.

---

### ❌ Unnamed `copyWith` transition
```dart
emit(state.copyWith(isLoading: true)); // BAD — implicit, untraceable
```
✅ **Fix:** `emit(ProductListState.loading())`

---

### ❌ Events named after desired state
```dart
class SetLoadingEvent extends ProductListEvent {} // BAD
class ShowErrorEvent  extends ProductListEvent {} // BAD
```
✅ **Fix:** Name after the trigger — `ProductListStarted`, `ProductListFetchFailed`.

---

### ❌ Missing FSM guard (duplicate calls)
```dart
on<LoadRequested>((event, emit) async {
  emit(Loading());
  final data = await useCase.fetch(); // duplicate if already Loading
  emit(Loaded(data));
});
```
✅ **Fix:**
```dart
on<LoadRequested>((event, emit) async {
  if (state is Loading) return; // FSM guard
  ...
});
```

---

### ❌ Repository injected into BLoC directly
```dart
// BAD — skips domain layer
class AuthBloc extends Bloc<AuthEvent, AuthState> {
  final AuthRepository _repo;
  Future<void> _onLogin(...) async {
    final user = await _repo.login(email: e.email, password: e.password);
    emit(AuthState.authenticated(user: user));
  }
}
```
✅ **Fix:** Inject a use case:
```dart
class AuthBloc extends Bloc<AuthEvent, AuthState> {
  final LoginUseCase _login;
  Future<void> _onLogin(...) async {
    final result = await _login(email: e.email, password: e.password);
    result.fold(
      (f) => emit(AuthState.authError(message: f.message)),
      (u) => emit(AuthState.authenticated(user: u)),
    );
  }
}
```

---

### ❌ Side effects inside BlocBuilder
```dart
BlocBuilder(builder: (ctx, state) {
  if (state is Authenticated) Navigator.push(...); // fires on EVERY rebuild
  return SomeWidget();
})
```
✅ **Fix:** Use `BlocListener` for all ACT outputs.
