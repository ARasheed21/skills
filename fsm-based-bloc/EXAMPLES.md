# Flutter BLoC FSM — Complete Example: Auth Feature

A full walkthrough from FSM specification to working Dart code.

---

## 1. FSM Specification

```
Feature: Authentication
BLoC:    AuthBloc

Q (States):
  q₀ = Unauthenticated
  q₁ = Authenticating
  q₂ = Authenticated(User user)
  q₃ = AuthError(String message)

  F = {}  ← no terminal; user can always log in/out

Σ (Events):
  e₁ = AppStarted
  e₂ = LoginSubmitted(email, password)
  e₃ = LogoutRequested
  e₄ = SessionRestored(user)
  e₅ = SessionExpired

λ (Moore output):
  Unauthenticated → LoginScreen
  Authenticating  → LoginScreen + spinner overlay
  Authenticated   → HomeScreen
  AuthError       → LoginScreen + error banner
```

---

## 2. Transition Matrix

```
                 │ AppStarted        │ LoginSubmitted  │ LogoutRequested    │ SessionRestored │ SessionExpired
─────────────────┼───────────────────┼─────────────────┼────────────────────┼─────────────────┼───────────────
Unauthenticated  │ Authenticating/─  │ Authenticating  │ (ignore)           │ Authenticated   │ (ignore)
                 │ (check session)   │ /UI             │                    │ /UI             │
─────────────────┼───────────────────┼─────────────────┼────────────────────┼─────────────────┼───────────────
Authenticating   │ (ignore)          │ (ignore)        │ (ignore)           │ Authenticated   │ (ignore)
                 │                   │                 │                    │ /UI             │
─────────────────┼───────────────────┼─────────────────┼────────────────────┼─────────────────┼───────────────
Authenticated    │ (ignore)          │ (ignore)        │ Unauthenticated    │ (ignore)        │ Unauthenticated
                 │                   │                 │ /UI+ACT(nav home)  │                 │ /UI+ACT(dialog)
─────────────────┼───────────────────┼─────────────────┼────────────────────┼─────────────────┼───────────────
AuthError        │ (ignore)          │ Authenticating  │ (ignore)           │ (ignore)        │ (ignore)
                 │                   │ /UI             │                    │                 │
```

---

## 3. Reachability Check

```
q₀ (Unauthenticated)
  ├─ AppStarted → Authenticating           ✅
  │     ├─ SessionRestored → Authenticated ✅
  │     └─ (failure) → AuthError           ✅
  ├─ LoginSubmitted → Authenticating       ✅
  │     ├─ (success) → Authenticated       ✅
  │     └─ (failure) → AuthError           ✅
  └─ SessionRestored → Authenticated       ✅

Authenticated
  ├─ LogoutRequested → Unauthenticated     ✅  (cycle back to q₀)
  └─ SessionExpired  → Unauthenticated     ✅

AuthError
  └─ LoginSubmitted → Authenticating       ✅  (user retries)

All 4 states are reachable ✅
```

---

## 4. Use Cases (Domain Layer)

```dart
// domain/usecases/check_session_usecase.dart
class CheckSessionUseCase {
  final AuthRepository _repository;
  CheckSessionUseCase(this._repository);

  Future<Either<Failure, User?>> call() => _repository.getPersistedUser();
}

// domain/usecases/login_usecase.dart
class LoginUseCase {
  final AuthRepository _repository;
  LoginUseCase(this._repository);

  Future<Either<Failure, User>> call({
    required String email,
    required String password,
  }) => _repository.login(email: email, password: password);
}

// domain/usecases/logout_usecase.dart
class LogoutUseCase {
  final AuthRepository _repository;
  LogoutUseCase(this._repository);

  Future<Either<Failure, Unit>> call() => _repository.logout();
}
```

---

## 5. States and Events

```dart
// auth_state.dart
@freezed
sealed class AuthState with _$AuthState {
  const factory AuthState.unauthenticated()                        = Unauthenticated;
  const factory AuthState.authenticating()                         = Authenticating;
  const factory AuthState.authenticated({required User user})      = Authenticated;
  const factory AuthState.authError({required String message})     = AuthError;
}

// auth_event.dart
@freezed
sealed class AuthEvent with _$AuthEvent {
  const factory AuthEvent.appStarted()                             = AppStarted;
  const factory AuthEvent.loginSubmitted({
    required String email,
    required String password,
  })                                                               = LoginSubmitted;
  const factory AuthEvent.logoutRequested()                        = LogoutRequested;
  const factory AuthEvent.sessionRestored({required User user})    = SessionRestored;
  const factory AuthEvent.sessionExpired()                         = SessionExpired;
}
```

---

## 6. BLoC Implementation

```dart
// auth_bloc.dart
class AuthBloc extends Bloc<AuthEvent, AuthState> {
  final CheckSessionUseCase _checkSession;
  final LoginUseCase _login;
  final LogoutUseCase _logout;

  AuthBloc({
    required CheckSessionUseCase checkSession,
    required LoginUseCase login,
    required LogoutUseCase logout,
  })  : _checkSession = checkSession,
        _login = login,
        _logout = logout,
        super(const AuthState.unauthenticated()) {
    on<AppStarted>(_onAppStarted);
    on<LoginSubmitted>(_onLoginSubmitted);
    on<LogoutRequested>(_onLogoutRequested);
    on<SessionRestored>(_onSessionRestored);
    on<SessionExpired>(_onSessionExpired);
  }

  /// δ(Unauthenticated, AppStarted) → Authenticating → (Authenticated | Unauthenticated)
  /// δ(Authenticating,  AppStarted) → (ignore)
  Future<void> _onAppStarted(AppStarted event, Emitter<AuthState> emit) async {
    if (state is Authenticating) return;
    emit(const AuthState.authenticating());
    final result = await _checkSession();
    result.fold(
      (_)     => emit(const AuthState.unauthenticated()),
      (user)  => user != null
          ? emit(AuthState.authenticated(user: user))
          : emit(const AuthState.unauthenticated()),
    );
  }

  /// δ(Unauthenticated | AuthError, LoginSubmitted) → Authenticating → (Authenticated | AuthError)
  /// δ(Authenticating,              LoginSubmitted) → (ignore)
  Future<void> _onLoginSubmitted(LoginSubmitted event, Emitter<AuthState> emit) async {
    if (state is Authenticating) return;
    emit(const AuthState.authenticating());
    final result = await _login(email: event.email, password: event.password);
    result.fold(
      (failure) => emit(AuthState.authError(message: failure.message)),
      (user)    => emit(AuthState.authenticated(user: user)),
    );
  }

  /// δ(Authenticated, LogoutRequested) → Unauthenticated / UI+ACT
  /// δ(*,             LogoutRequested) → (ignore)
  Future<void> _onLogoutRequested(LogoutRequested event, Emitter<AuthState> emit) async {
    if (state is! Authenticated) return;
    await _logout();
    emit(const AuthState.unauthenticated());
  }

  /// δ(*, SessionRestored) → Authenticated / UI
  void _onSessionRestored(SessionRestored event, Emitter<AuthState> emit) {
    emit(AuthState.authenticated(user: event.user));
  }

  /// δ(Authenticated, SessionExpired) → Unauthenticated / UI+ACT
  /// δ(*,             SessionExpired) → (ignore)
  void _onSessionExpired(SessionExpired event, Emitter<AuthState> emit) {
    if (state is! Authenticated) return;
    emit(const AuthState.unauthenticated());
  }
}
```

---

## 7. UI Consumption

```dart
// BlocBuilder — Moore output
BlocBuilder<AuthBloc, AuthState>(
  builder: (context, state) => switch (state) {
    Unauthenticated() => const LoginScreen(),
    Authenticating()  => const LoginScreen(isLoading: true),
    Authenticated()   => const HomeScreen(),
    AuthError(:final message) => LoginScreen(errorMessage: message),
  },
),

// BlocListener — ACT side effects
BlocListener<AuthBloc, AuthState>(
  listener: (context, state) {
    if (state is Unauthenticated) {
      Navigator.of(context).pushNamedAndRemoveUntil('/login', (_) => false);
    }
  },
),
```

---

## 8. Test Coverage

```dart
group('AuthBloc FSM', () {
  late MockCheckSessionUseCase mockCheckSession;
  late MockLoginUseCase mockLogin;
  late MockLogoutUseCase mockLogout;

  setUp(() {
    mockCheckSession = MockCheckSessionUseCase();
    mockLogin        = MockLoginUseCase();
    mockLogout       = MockLogoutUseCase();
  });

  AuthBloc buildBloc() => AuthBloc(
        checkSession: mockCheckSession,
        login: mockLogin,
        logout: mockLogout,
      );

  // ── Row: Unauthenticated ──────────────────────────────────────────
  group('from Unauthenticated', () {
    blocTest<AuthBloc, AuthState>(
      'δ(Unauthenticated, AppStarted) → Authenticating → Authenticated',
      build: buildBloc,
      setUp: () => when(() => mockCheckSession())
          .thenAnswer((_) async => Right(mockUser)),
      act: (bloc) => bloc.add(const AuthEvent.appStarted()),
      expect: () => [
        const AuthState.authenticating(),
        AuthState.authenticated(user: mockUser),
      ],
    );

    blocTest<AuthBloc, AuthState>(
      'δ(Unauthenticated, AppStarted) → Authenticating → Unauthenticated (no session)',
      build: buildBloc,
      setUp: () => when(() => mockCheckSession())
          .thenAnswer((_) async => const Right(null)),
      act: (bloc) => bloc.add(const AuthEvent.appStarted()),
      expect: () => [
        const AuthState.authenticating(),
        const AuthState.unauthenticated(),
      ],
    );

    blocTest<AuthBloc, AuthState>(
      'δ(Unauthenticated, LoginSubmitted) → Authenticating → Authenticated',
      build: buildBloc,
      setUp: () => when(() => mockLogin(email: any(named: 'email'), password: any(named: 'password')))
          .thenAnswer((_) async => Right(mockUser)),
      act: (bloc) => bloc.add(const AuthEvent.loginSubmitted(
          email: 'a@b.com', password: 'secret')),
      expect: () => [
        const AuthState.authenticating(),
        AuthState.authenticated(user: mockUser),
      ],
    );

    blocTest<AuthBloc, AuthState>(
      'δ(Unauthenticated, LoginSubmitted) → Authenticating → AuthError',
      build: buildBloc,
      setUp: () => when(() => mockLogin(email: any(named: 'email'), password: any(named: 'password')))
          .thenAnswer((_) async => Left(AuthFailure('Invalid credentials'))),
      act: (bloc) => bloc.add(const AuthEvent.loginSubmitted(
          email: 'a@b.com', password: 'wrong')),
      expect: () => [
        const AuthState.authenticating(),
        const AuthState.authError(message: 'Invalid credentials'),
      ],
    );

    blocTest<AuthBloc, AuthState>(
      'δ(Unauthenticated, LogoutRequested) → (ignore)',
      build: buildBloc,
      act: (bloc) => bloc.add(const AuthEvent.logoutRequested()),
      expect: () => [],
    );
  });

  // ── Row: Authenticated ────────────────────────────────────────────
  group('from Authenticated', () {
    blocTest<AuthBloc, AuthState>(
      'δ(Authenticated, LogoutRequested) → Unauthenticated',
      build: buildBloc,
      seed: () => AuthState.authenticated(user: mockUser),
      setUp: () => when(() => mockLogout())
          .thenAnswer((_) async => const Right(unit)),
      act: (bloc) => bloc.add(const AuthEvent.logoutRequested()),
      expect: () => [const AuthState.unauthenticated()],
    );

    blocTest<AuthBloc, AuthState>(
      'δ(Authenticated, SessionExpired) → Unauthenticated',
      build: buildBloc,
      seed: () => AuthState.authenticated(user: mockUser),
      act: (bloc) => bloc.add(const AuthEvent.sessionExpired()),
      expect: () => [const AuthState.unauthenticated()],
    );
  });

  // ── Row: AuthError ────────────────────────────────────────────────
  group('from AuthError', () {
    blocTest<AuthBloc, AuthState>(
      'δ(AuthError, LoginSubmitted) → Authenticating → Authenticated',
      build: buildBloc,
      seed: () => const AuthState.authError(message: 'Invalid credentials'),
      setUp: () => when(() => mockLogin(email: any(named: 'email'), password: any(named: 'password')))
          .thenAnswer((_) async => Right(mockUser)),
      act: (bloc) => bloc.add(const AuthEvent.loginSubmitted(
          email: 'a@b.com', password: 'correct')),
      expect: () => [
        const AuthState.authenticating(),
        AuthState.authenticated(user: mockUser),
      ],
    );
  });
});
```
