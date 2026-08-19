# Flutter Layer Test Patterns

Apply the TDD inner loop (Red → Green → Refactor) at each layer.
Model first (see mdtd.md), then write one test at a time.

---

## Repository — Input Domain + Syntactical

Never hit a real API. Mock the data source; test every ISP partition.

```dart
group('UserRepository', () {
  late MockApiClient mockClient;
  late UserRepository repo;

  setUp(() {
    mockClient = MockApiClient();
    repo = UserRepository(mockClient);
  });

  test('returns User on 200 OK', () async {
    when(() => mockClient.getUser()).thenAnswer((_) async => validJson);
    expect(await repo.getUser(), isA<User>());
  });

  test('throws NetworkException on timeout', () async {
    when(() => mockClient.getUser()).thenThrow(SocketException(''));
    expect(() => repo.getUser(), throwsA(isA<NetworkException>()));
  });

  test('throws FormatException on malformed JSON', () async {
    when(() => mockClient.getUser()).thenAnswer((_) async => '{"bad":"schema"}');
    expect(() => repo.getUser(), throwsA(isA<FormatException>()));
  });
});
```

**Tools:** `mocktail` + `flutter_test`
**Mock at system boundary only** (the HTTP client, not the repository itself).
SDK-style interface: one function per endpoint, each independently mockable.

---

## UseCase — Logical Expression + MC/DC

Extract boolean rules; satisfy the MC/DC truth table from mdtd.md.

```dart
// canView = (isLoggedIn && !isBanned) || isAdmin
test('true: loggedIn, not banned, not admin', () =>
    expect(usecase.canView(loggedIn: true, banned: false, admin: false), true));

test('false: loggedIn but banned', () =>
    expect(usecase.canView(loggedIn: true, banned: true, admin: false), false));

test('false: not loggedIn, not admin', () =>
    expect(usecase.canView(loggedIn: false, banned: false, admin: false), false));

test('true: admin overrides all', () =>
    expect(usecase.canView(loggedIn: false, banned: true, admin: true), true));
```

**Tool:** standard `test` package — no mocks needed for pure logic.

---

## BLoC — Graph / FSM

Draw the FSM first (see mdtd.md). One `blocTest` per FSM edge.

```dart
blocTest<PostBloc, PostState>(
  'emits [Fetching, Success] when FetchEvent succeeds',
  build: () => PostBloc(mockRepo),
  act: (bloc) => bloc.add(FetchEvent()),
  expect: () => [Fetching(), Success(posts: mockPosts)],
);

blocTest<PostBloc, PostState>(
  'emits [Fetching, Failure] when repo throws',
  build: () {
    when(() => mockRepo.getPosts()).thenThrow(NetworkException());
    return PostBloc(mockRepo);
  },
  act: (bloc) => bloc.add(FetchEvent()),
  expect: () => [Fetching(), Failure(message: 'Network error')],
);
```

**Tool:** `bloc_test`
**Coverage goal:** 100% state + transition coverage (every FSM edge exercised).

---

## Widget — State-Rendering Matrix

Test UI rendering independently of business logic.
Inject mock BLoC states via `whenListen`; assert rendered widgets.

```dart
testWidgets('shows progress indicator in Fetching state', (tester) async {
  whenListen(mockBloc, Stream.value(Fetching()), initialState: Initial());
  await tester.pumpWidget(BlocProvider.value(value: mockBloc, child: PostPage()));
  await tester.pump();
  expect(find.byType(CircularProgressIndicator), findsOneWidget);
});

testWidgets('shows error text in Failure state', (tester) async {
  whenListen(mockBloc, Stream.value(Failure(message: 'Error')), initialState: Initial());
  await tester.pumpWidget(BlocProvider.value(value: mockBloc, child: PostPage()));
  await tester.pumpAndSettle();
  expect(find.text('Error'), findsOneWidget);
});
```

**Tools:** `flutter_test` + `bloc_test` (`whenListen`, `MockBloc`)
Do not test BLoC logic here — only what the widget renders given a state.

---

## E2E — High-Level Graph (User Journeys)

Map pages as FSM nodes; navigate every critical path edge.

```
LoginPage ──► HomePage ──► ProfilePage
                      └──► SettingsPage
```

```dart
// integration_test/checkout_test.dart
testWidgets('Login → Checkout journey', (tester) async {
  app.main();
  await tester.pumpAndSettle();

  await tester.enterText(find.byKey(Key('email')), 'user@test.com');
  await tester.enterText(find.byKey(Key('password')), 'secret');
  await tester.tap(find.byKey(Key('login_btn')));
  await tester.pumpAndSettle();

  expect(find.byType(HomePage), findsOneWidget);
});
```

**Tool:** `Patrol` (handles native OS dialogs — prefer over raw `integration_test`)

---

## Tooling Summary

| Layer | Tool | Purpose |
|-------|------|---------|
| Repository / UseCase | `mocktail` + `flutter_test` | Mock system boundaries, parameterized partition tests |
| BLoC / Cubit | `bloc_test` | `blocTest()` verifies exact emitted state sequences |
| Widget | `flutter_test` + `bloc_test` | `whenListen()` injects mock states into widget tree |
| E2E | `Patrol` | Native OS dialogs, real device/emulator journeys |
| BDD | `flutter_gherkin` | Plain-English acceptance step definitions |
| BDD (type-safe) | `bdd_widget_test` + `build_runner` | Auto-generates step skeletons from `.feature` files |
