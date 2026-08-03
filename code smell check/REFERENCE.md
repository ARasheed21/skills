# Code Smell Reference — Full Before/After

Complete Dart/Flutter code for all 12 smells. Use this when the quick fix map
in SKILL.md isn't enough detail to generate a correct refactor.

---

## 1. Duplicated Code
**Pattern: Extract Widget / Pull Up Method**

```dart
// ❌ BAD — same header widget in two screens
// profile_screen.dart
Widget _buildHeader() {
  return Container(
    padding: EdgeInsets.all(16),
    child: Row(children: [
      CircleAvatar(radius: 30, backgroundImage: NetworkImage(user.avatar)),
      Text(user.name, style: TextStyle(fontSize: 20)),
    ]),
  );
}

// settings_screen.dart — identical copy!
Widget _buildHeader() { /* same code */ }

// ✅ FIXED — one shared widget
class UserHeader extends StatelessWidget {
  final User user;
  const UserHeader(this.user);

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: EdgeInsets.all(16),
      child: Row(children: [
        CircleAvatar(radius: 30, backgroundImage: NetworkImage(user.avatar)),
        Text(user.name, style: TextStyle(fontSize: 20)),
      ]),
    );
  }
}
// Both screens: UserHeader(user)
```

---

## 2. Long Method
**Pattern: Compose Method**

```dart
// ❌ BAD — one build() doing everything
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(title: Text('Product Details')),
    body: Column(children: [
      // 15 lines: image + zoom
      // 20 lines: name, rating, price
      // 15 lines: quantity picker + add-to-cart
      // 10 lines: related products list
    ]),
  );
}

// ✅ FIXED — each section is a named helper
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(title: Text('Product Details')),
    body: Column(children: [
      _buildProductImage(),
      _buildProductInfo(),
      _buildAddToCartControls(),
      _buildRelatedProducts(),
    ]),
  );
}

Widget _buildProductImage() => Container(/* zoom + image */);
Widget _buildProductInfo() => Padding(/* name, rating, price */);
Widget _buildAddToCartControls() => Row(/* qty picker + button */);
Widget _buildRelatedProducts() => SizedBox(/* horizontal list */);
```

---

## 3. Conditional Complexity
**Pattern: Early Return / Strategy / Map Lookup**

```dart
// ❌ BAD — deeply nested ifs
Widget build(BuildContext context) {
  if (user.isLoggedIn) {
    if (user.isPremium) {
      if (product.isOnSale) { return PremiumSaleWidget(); }
      else { return PremiumWidget(); }
    } else {
      if (product.isOnSale) { return BasicSaleWidget(); }
      else { return BasicWidget(); }
    }
  } else { return GuestWidget(); }
}

// ✅ FIXED — Option A: flatten with early returns
Widget _getWidgetForUserType() {
  if (!user.isLoggedIn) return GuestWidget();
  if (user.isPremium && product.isOnSale) return PremiumSaleWidget();
  if (user.isPremium) return PremiumWidget();
  if (product.isOnSale) return BasicSaleWidget();
  return BasicWidget();
}

// ✅ FIXED — Option B: map lookup for enum-driven UI
final Map<UserType, Widget Function(Product)> widgetMap = {
  UserType.guest:   (p) => GuestWidget(p),
  UserType.basic:   (p) => BasicWidget(p),
  UserType.premium: (p) => PremiumWidget(p),
};
Widget build(BuildContext context) => widgetMap[user.type]!(product);
```

---

## 4. Primitive Obsession
**Pattern: Value Objects**

```dart
// ❌ BAD — raw primitives with no validation
class User {
  String email;       // could be "notanemail"
  String phoneNumber; // "abc" is accepted
  String age;         // is this "twenty" or "20"?
}

// ✅ FIXED — self-validating value objects
class EmailAddress {
  final String value;
  EmailAddress(this.value) {
    if (!value.contains('@')) throw ArgumentError('Invalid email: $value');
  }
  String get domain => value.split('@').last;
}

class Age {
  final int value;
  Age(this.value) {
    if (value < 0 || value > 150) throw ArgumentError('Invalid age: $value');
  }
}

class PhoneNumber {
  final String value;
  PhoneNumber(this.value) {
    final clean = value.replaceAll(RegExp(r'[\s\-\(\)]'), '');
    if (!RegExp(r'^\+?\d{7,15}$').hasMatch(clean)) {
      throw ArgumentError('Invalid phone: $value');
    }
  }
}

class User {
  final EmailAddress email;
  final PhoneNumber phone;
  final Age age;
}
```

---

## 5. Indecent Exposure
**Pattern: Encapsulation — private fields + unmodifiable getters**

```dart
// ❌ BAD — public mutable list; anyone can bypass notifyListeners
class ShoppingCart extends ChangeNotifier {
  List<Item> items = [];
  double total = 0;
}
// Danger: cart.items.clear() — UI never updates!
// Danger: cart.total = 999 — inconsistent state!

// ✅ FIXED
class ShoppingCart extends ChangeNotifier {
  final List<Item> _items = [];
  double _total = 0;

  List<Item> get items => List.unmodifiable(_items);
  double get total => _total;

  void addItem(Item item) {
    _items.add(item);
    _total += item.price;
    notifyListeners();
  }

  void removeItem(Item item) {
    _items.remove(item);
    _total -= item.price;
    notifyListeners();
  }

  void clear() {
    _items.clear();
    _total = 0;
    notifyListeners();
  }
}
```

---

## 6. Solution Sprawl
**Pattern: Consolidate into a single Service**

```dart
// ❌ BAD — validation duplicated in 3 places
// login_screen.dart
if (emailController.text.isEmpty) showError('Email required');

// login_bloc.dart
if (!email.contains('@')) emit(LoginError('Invalid email'));

// user_model.dart
void validateEmail(String e) { if (!e.contains('@')) throw Exception(); }

// ✅ FIXED — one source of truth
class UserValidation {
  static String? validateEmail(String email) {
    if (email.isEmpty) return 'Email is required';
    if (!email.contains('@')) return 'Invalid email format';
    return null;
  }
  static String? validatePassword(String password) {
    if (password.length < 8) return 'Password must be 8+ characters';
    return null;
  }
}

// UI:   final error = UserValidation.validateEmail(emailController.text);
// BLoC: final error = UserValidation.validateEmail(email);
// Same call, same rules, one place to change.
```

---

## 7. Different Interfaces
**Pattern: Adapter**

```dart
// ❌ BAD — two payment classes, different signatures
class PaymentProcessor {
  void makePayment(double amount, String cardNumber) { }
}
class StripeService {
  void chargeCustomer(String token, double amount) { }
}

// ✅ FIXED — common interface + adapters
abstract class PaymentService {
  Future<void> pay(double amount, String paymentToken);
}

class PaymentProcessorAdapter implements PaymentService {
  final PaymentProcessor _processor;
  PaymentProcessorAdapter(this._processor);
  @override
  Future<void> pay(double amount, String token) async =>
      _processor.makePayment(amount, token);
}

class StripeAdapter implements PaymentService {
  final StripeService _stripe;
  StripeAdapter(this._stripe);
  @override
  Future<void> pay(double amount, String token) =>
      _stripe.chargeCustomer(token, amount);
}

// Client code never changes regardless of payment provider:
final PaymentService service = StripeAdapter(StripeService());
await service.pay(99.99, 'tok_abc123');
```

---

## 8. Lazy Class
**Pattern: Inline as Dart extension**

```dart
// ❌ BAD — class exists only to hold one simple method
class UserNameFormatter {
  String format(String firstName, String lastName) =>
      '$firstName $lastName';
}
final formatter = UserNameFormatter();
final name = formatter.format('John', 'Doe');

// ✅ FIXED — extension on the model that owns the data
extension UserDisplay on User {
  String get fullName => '$firstName $lastName';
  String get initials =>
      '${firstName[0]}${lastName[0]}'.toUpperCase();
}
// Usage: user.fullName  |  user.initials
```

---

## 9. Large Class
**Pattern: Extract Class — split by responsibility**

```dart
// ❌ BAD — BLoC with 10+ dependencies and 20+ methods
class UserProfileBloc extends Bloc<UserEvent, UserState> {
  final UserRepository userRepo;
  final AnalyticsService analytics;
  final CacheService cache;
  final Logger logger;
  // ...10 more dependencies

  void fetchProfile() { }
  void updateEmail() { }
  void uploadAvatar() { }
  void generateReport() { }
  void exportData() { }
  // ...20 more methods
}

// ✅ FIXED — BLoC orchestrates; separate classes do the work
class UserProfileBloc extends Bloc<UserEvent, UserState> {
  final ProfileActions _actions;
  final ProfileReporting _reporting;

  UserProfileBloc(this._actions, this._reporting) : super(UserInitial());
}

class ProfileActions {
  final UserRepository _repo;
  final CacheService _cache;
  ProfileActions(this._repo, this._cache);

  Future<User> fetchProfile(String id) async => _repo.getUser(id);
  Future<void> updateEmail(String email) async => _repo.updateEmail(email);
  Future<void> uploadAvatar(File file) async => _repo.uploadAvatar(file);
}

class ProfileReporting {
  final AnalyticsService _analytics;
  final Logger _logger;
  ProfileReporting(this._analytics, this._logger);

  void generateReport() { }
  void exportData() { }
}
```

---

## 10. Switch Statements
**Pattern: Enum extension / Polymorphism**

```dart
// ❌ BAD — same switch duplicated in multiple widgets
Widget getIcon(NotificationType type) {
  switch (type) {
    case NotificationType.email: return Icon(Icons.email);
    case NotificationType.sms:   return Icon(Icons.sms);
    case NotificationType.push:  return Icon(Icons.notifications);
  }
}
String getMessage(NotificationType type) {
  switch (type) {
    case NotificationType.email: return 'You have an email';
    case NotificationType.sms:   return 'You have a text';
    case NotificationType.push:  return 'You have a push notification';
  }
}

// ✅ FIXED — one switch, in one place, on the enum itself
extension NotificationUI on NotificationType {
  IconData get icon {
    switch (this) {
      case NotificationType.email: return Icons.email;
      case NotificationType.sms:   return Icons.sms;
      case NotificationType.push:  return Icons.notifications;
    }
  }

  String get message {
    switch (this) {
      case NotificationType.email: return 'You have an email';
      case NotificationType.sms:   return 'You have a text';
      case NotificationType.push:  return 'You have a push notification';
    }
  }
}

// Usage: Icon(notificationType.icon)  |  Text(notificationType.message)
```

---

## 11. Combinatorial Explosion
**Pattern: Decorator**

```dart
// ❌ BAD — one class per feature combination = N×M classes
class LoggingHttpClient { }
class CachingHttpClient { }
class LoggingCachingHttpClient { }       // combination!
class RetryHttpClient { }
class LoggingRetryHttpClient { }         // combination!
class CachingRetryHttpClient { }         // combination!
class LoggingCachingRetryHttpClient { }  // combination!
// 4 features = up to 16 classes

// ✅ FIXED — Decorator: each class adds exactly one feature
abstract class HttpClient {
  Future<String> get(String url);
}

class RealHttpClient implements HttpClient {
  @override Future<String> get(String url) async { /* real HTTP */ return ''; }
}

class HttpClientDecorator implements HttpClient {
  final HttpClient _inner;
  HttpClientDecorator(this._inner);
  @override Future<String> get(String url) => _inner.get(url);
}

class LoggingDecorator extends HttpClientDecorator {
  LoggingDecorator(super.inner);
  @override Future<String> get(String url) {
    print('[LOG] GET $url');
    return super.get(url);
  }
}

class CachingDecorator extends HttpClientDecorator {
  final Map<String, String> _cache = {};
  CachingDecorator(super.inner);
  @override Future<String> get(String url) async =>
      _cache[url] ??= await super.get(url);
}

class RetryDecorator extends HttpClientDecorator {
  final int maxAttempts;
  RetryDecorator(super.inner, {this.maxAttempts = 3});
  @override Future<String> get(String url) async {
    for (int i = 0; i < maxAttempts; i++) {
      try { return await super.get(url); } catch (_) { }
    }
    throw Exception('Failed after $maxAttempts attempts');
  }
}

// Compose only what you need at runtime:
final client = LoggingDecorator(
  CachingDecorator(
    RetryDecorator(RealHttpClient(), maxAttempts: 3),
  ),
);
```

---

## 12. Oddball Solution
**Pattern: Standardize to the team's chosen pattern**

```dart
// ❌ BAD — one screen uses setState while all others use Provider/BLoC
class UserListScreen extends StatefulWidget {
  final GlobalKey<ScaffoldState> _key = GlobalKey();
  // setState() calls scattered throughout...
}

// Every other screen:
class ProductListScreen extends StatelessWidget {
  @override Widget build(BuildContext context) {
    final bloc = Provider.of<ProductListBloc>(context);
    // ...
  }
}

// ✅ FIXED — match the team standard
class UserListScreen extends StatelessWidget {
  @override Widget build(BuildContext context) {
    final bloc = Provider.of<UserListBloc>(context);
    return Scaffold(/* use bloc.state */);
  }
}

// ✅ Date formatting — another common oddball
// ❌ BAD — two different approaches in two files
final a = DateFormat('yyyy-MM-dd').format(date);
final b = '${date.year}-${date.month}-${date.day}'; // manual, bug-prone

// ✅ FIXED — one extension, used everywhere
extension DateFormatting on DateTime {
  String get yyyyMMdd => DateFormat('yyyy-MM-dd').format(this);
}
```
