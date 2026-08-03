# Code Smell Examples — Real-World Review Sessions

Three complete end-to-end examples showing how to run a code smell review:
a single widget, a BLoC, and a full feature folder.

---

## Example 1 — Reviewing a Single Widget

### User Input

> "Can you review this screen for me?"

```dart
class CheckoutScreen extends StatefulWidget {
  @override
  _CheckoutScreenState createState() => _CheckoutScreenState();
}

class _CheckoutScreenState extends State<CheckoutScreen> {
  String email = '';
  String phone = '';
  double total = 0;
  List<Item> items = [];

  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Checkout')),
      body: Column(
        children: [
          Container(
            padding: EdgeInsets.all(16),
            child: Row(children: [
              CircleAvatar(radius: 30, backgroundImage: NetworkImage(user.avatar)),
              Text(user.name, style: TextStyle(fontSize: 20)),
            ]),
          ),
          TextField(onChanged: (v) => setState(() => email = v)),
          TextField(onChanged: (v) => setState(() => phone = v)),
          if (email.isEmpty)
            Text('Email required', style: TextStyle(color: Colors.red)),
          if (!email.contains('@'))
            Text('Invalid email', style: TextStyle(color: Colors.red)),
          if (phone.isEmpty)
            Text('Phone required', style: TextStyle(color: Colors.red)),
          ...items.map((item) {
            if (item.type == ItemType.physical) {
              if (item.inStock) {
                return PhysicalInStockTile(item);
              } else {
                return PhysicalOutOfStockTile(item);
              }
            } else {
              return DigitalItemTile(item);
            }
          }),
          ElevatedButton(onPressed: _submit, child: Text('Pay \$$total')),
        ],
      ),
    );
  }

  void _submit() {
    if (email.isEmpty) { showError('Email required'); return; }
    if (!email.contains('@')) { showError('Invalid email'); return; }
    if (phone.isEmpty) { showError('Phone required'); return; }
    // process payment...
  }
}
```

---

### Agent Response

**Triage:**
```
🔴 Indecent Exposure     — items and total are public mutable fields on state
🔴 Solution Sprawl       — email/phone validation repeated in build() AND _submit()
🔴 Conditional Complexity — nested ifs inside items.map()
🟡 Duplicated Code       — UserHeader widget copy-pasted (seen elsewhere in codebase)
🟡 Long Method           — build() is 45+ lines
🟡 Primitive Obsession   — email and phone stored as raw String with no type safety
```

---

**Fix 1 — Indecent Exposure + Primitive Obsession**

Move state into a `ChangeNotifier` with private fields and typed value objects:

```dart
class CheckoutNotifier extends ChangeNotifier {
  EmailAddress? _email;
  PhoneNumber? _phone;
  final List<Item> _items;
  final double _total;

  List<Item> get items => List.unmodifiable(_items);
  double get total => _total;

  void setEmail(String raw) {
    _email = EmailAddress(raw);   // throws if invalid — caught in UI
    notifyListeners();
  }

  void setPhone(String raw) {
    _phone = PhoneNumber(raw);
    notifyListeners();
  }
}
```

---

**Fix 2 — Solution Sprawl**

Single validation source:

```dart
class CheckoutValidation {
  static String? validateEmail(String v) {
    if (v.isEmpty) return 'Email is required';
    if (!v.contains('@')) return 'Invalid email format';
    return null;
  }
  static String? validatePhone(String v) {
    if (v.isEmpty) return 'Phone is required';
    return null;
  }
}
// Used by both TextFormField validators AND _submit().
```

---

**Fix 3 — Conditional Complexity**

Replace nested ifs with an enum extension:

```dart
extension ItemTileFactory on ItemType {
  Widget buildTile(Item item) {
    switch (this) {
      case ItemType.digital:  return DigitalItemTile(item);
      case ItemType.physical: return item.inStock
          ? PhysicalInStockTile(item)
          : PhysicalOutOfStockTile(item);
    }
  }
}

// In build():
...items.map((item) => item.type.buildTile(item)),
```

---

**Fix 4 — Long Method + Duplicated Code**

```dart
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(title: Text('Checkout')),
    body: Column(children: [
      UserHeader(user),            // extracted shared widget
      _buildEmailField(),
      _buildPhoneField(),
      _buildItemList(),
      _buildPayButton(),
    ]),
  );
}
```

---

**Priority Order:**
1. 🔴 Solution Sprawl — validation bugs affect correctness right now
2. 🔴 Indecent Exposure — state mutation bypasses UI updates
3. 🔴 Conditional Complexity — hard to add new ItemType without breaking things
4. 🟡 Long Method — readability
5. 🟡 Primitive Obsession — type safety
6. 🟡 Duplicated Code — share UserHeader across screens

---

## Example 2 — Reviewing a BLoC

### User Input

> "This BLoC is getting hard to work with, what's wrong?"

```dart
class OrderBloc extends Bloc<OrderEvent, OrderState> {
  final OrderRepository orderRepo;
  final UserRepository userRepo;
  final AnalyticsService analytics;
  final CacheService cache;
  final Logger logger;
  final EmailService emailService;
  final PushService pushService;
  final PdfService pdfService;

  OrderBloc({
    required this.orderRepo, required this.userRepo,
    required this.analytics, required this.cache,
    required this.logger, required this.emailService,
    required this.pushService, required this.pdfService,
  }) : super(OrderInitial());

  void fetchOrders() { }
  void placeOrder() { }
  void cancelOrder() { }
  void generateInvoicePdf() { }
  void sendOrderConfirmationEmail() { }
  void sendPushNotification() { }
  void exportOrderHistory() { }
  void trackAnalyticsEvent() { }
  // ...12 more methods
}
```

---

### Agent Response

**Triage:**
```
🔴 Large Class           — 8 dependencies, 20+ methods, violates Single Responsibility
🟡 Solution Sprawl       — notification logic (email + push) mixed into order logic
🟢 No switch smells, no duplicated code found
```

---

**Fix — Extract Class**

Split by responsibility axis: Orders vs Notifications vs Reporting:

```dart
// Thin BLoC — only orchestrates events and state
class OrderBloc extends Bloc<OrderEvent, OrderState> {
  final OrderActions _orders;
  final OrderNotifications _notifications;
  final OrderReporting _reporting;

  OrderBloc(this._orders, this._notifications, this._reporting)
      : super(OrderInitial()) {
    on<PlaceOrderEvent>(_onPlaceOrder);
    on<CancelOrderEvent>(_onCancelOrder);
  }

  Future<void> _onPlaceOrder(PlaceOrderEvent e, Emitter emit) async {
    emit(OrderLoading());
    final order = await _orders.placeOrder(e.items);
    await _notifications.sendConfirmation(order);
    emit(OrderSuccess(order));
  }
}

// Focused classes — each has one reason to change
class OrderActions {
  final OrderRepository _repo;
  final CacheService _cache;
  OrderActions(this._repo, this._cache);

  Future<Order> fetchOrders() async => _repo.getAll();
  Future<Order> placeOrder(List<Item> items) async => _repo.create(items);
  Future<void> cancelOrder(String id) async => _repo.cancel(id);
}

class OrderNotifications {
  final EmailService _email;
  final PushService _push;
  OrderNotifications(this._email, this._push);

  Future<void> sendConfirmation(Order order) async {
    await _email.send(order.userEmail, 'Order confirmed', '...');
    await _push.notify(order.userId, 'Your order is placed!');
  }
}

class OrderReporting {
  final PdfService _pdf;
  final AnalyticsService _analytics;
  final Logger _logger;
  OrderReporting(this._pdf, this._analytics, this._logger);

  Future<File> generateInvoice(Order order) => _pdf.create(order);
  void trackEvent(String name) => _analytics.log(name);
}
```

---

## Example 3 — Reviewing a Multi-File Feature Folder

### User Input

> "Review the whole notifications feature"

```
notifications/
├── notification_screen.dart   — renders notification list
├── notification_bloc.dart     — manages state
├── notification_service.dart  — sends notifications
└── sms_service.dart           — sends SMS differently
```

```dart
// notification_service.dart
class NotificationService {
  Future<void> sendAlert(String userId, String body) { }
}

// sms_service.dart
class SmsService {
  Future<void> dispatchText(String phoneNumber, String message) { }
}

// notification_screen.dart — switch repeated
Widget _buildIcon(NotificationType type) {
  switch (type) {
    case NotificationType.email: return Icon(Icons.email);
    case NotificationType.sms:   return Icon(Icons.sms);
    case NotificationType.push:  return Icon(Icons.notifications);
  }
}

// notification_bloc.dart — same switch again!
String _buildLabel(NotificationType type) {
  switch (type) {
    case NotificationType.email: return 'Email';
    case NotificationType.sms:   return 'SMS';
    case NotificationType.push:  return 'Push';
  }
}
```

---

### Agent Response

**Triage:**
```
🔴 Different Interfaces   — NotificationService.sendAlert vs SmsService.dispatchText
🔴 Switch Statements      — same switch on NotificationType in screen AND bloc
🟡 Solution Sprawl        — type-to-label mapping belongs in one place
```

---

**Fix 1 — Different Interfaces → Adapter**

```dart
abstract class NotificationChannel {
  Future<void> send(String recipient, String message);
}

class AlertAdapter implements NotificationChannel {
  final NotificationService _service;
  AlertAdapter(this._service);
  @override Future<void> send(String recipient, String message) =>
      _service.sendAlert(recipient, message);
}

class SmsAdapter implements NotificationChannel {
  final SmsService _sms;
  SmsAdapter(this._sms);
  @override Future<void> send(String recipient, String message) =>
      _sms.dispatchText(recipient, message);
}

// BLoC receives List<NotificationChannel> — never knows which is which.
```

---

**Fix 2 — Switch Statements → Enum Extension**

```dart
extension NotificationTypeUI on NotificationType {
  IconData get icon {
    switch (this) {
      case NotificationType.email: return Icons.email;
      case NotificationType.sms:   return Icons.sms;
      case NotificationType.push:  return Icons.notifications;
    }
  }

  String get label {
    switch (this) {
      case NotificationType.email: return 'Email';
      case NotificationType.sms:   return 'SMS';
      case NotificationType.push:  return 'Push';
    }
  }
}

// Screen:  Icon(type.icon)   Text(type.label)
// BLoC:    type.label        — no more switch in the BLoC
// Adding a new NotificationType? Update the extension in one file. Done.
```

---

**Priority Order:**
1. 🔴 Different Interfaces — inconsistency makes swapping channels error-prone
2. 🔴 Switch Statements — adding a new type currently requires touching 2 files
3. 🟡 Solution Sprawl — consolidate once switches are fixed
