# 🎭 Polimorfizm (Polymorphism): Ko'p Shakllilik San'ati

## Kirish

Polimorfizm (Polymorphism) - bu ob'ektga yo'naltirilgan dasturlashning eng kuchli prinsiplaridan biri. "Poly" - ko'p, "morph" - shakl degan ma'noni anglatadi. Ya'ni bitta interfeys orqali turli xil ob'ektlar bilan ishlash imkoniyati.

**Real hayotdan misol:** "Ovoz chiqar" buyrug'i:
- 🐕 It: "Vov-vov!"
- 🐱 Mushuk: "Myau!"
- 🐦 Qush: "Chiyillaydi!"

Bir xil buyruq, lekin har bir hayvon o'z usulida bajaradi!

---

## 📚 Polimorfizm Nima?

```python
class Animal:
    def speak(self):
        pass

class Dog(Animal):
    def speak(self):
        return "Vov-vov! 🐕"

class Cat(Animal):
    def speak(self):
        return "Myau! 🐱"

class Cow(Animal):
    def speak(self):
        return "Moo! 🐄"

# Polimorfizm amalda
def make_animal_speak(animal):
    print(animal.speak())

# Turli ob'ektlar, bir xil interfeys
animals = [Dog(), Cat(), Cow()]
for animal in animals:
    make_animal_speak(animal)

# Natija:
# Vov-vov! 🐕
# Myau! 🐱
# Moo! 🐄
```

---

## 🎯 Polimorfizmning Turlari

### 1. **Method Overriding (Metodlarni Qayta Aniqlash)**

Child class parent classning metodini qayta yozadi:

```python
class Shape:
    def __init__(self, color):
        self.color = color
    
    def area(self):
        return 0
    
    def describe(self):
        return f"{self.color} rangdagi shakl"

class Rectangle(Shape):
    def __init__(self, color, width, height):
        super().__init__(color)
        self.width = width
        self.height = height
    
    def area(self):  # Override
        return self.width * self.height
    
    def describe(self):  # Override
        return f"{self.color} to'rtburchak: {self.width}x{self.height}"

class Circle(Shape):
    def __init__(self, color, radius):
        super().__init__(color)
        self.radius = radius
    
    def area(self):  # Override
        return 3.14159 * self.radius ** 2
    
    def describe(self):  # Override
        return f"{self.color} doira: radius {self.radius}"

# Polimorfik funksiya
def print_shape_info(shape):
    print(f"{shape.describe()}")
    print(f"Yuza: {shape.area():.2f}")
    print("-" * 30)

# Har xil shakllar, bir xil interfeys
shapes = [
    Rectangle("Qizil", 10, 5),
    Circle("Ko'k", 7),
    Rectangle("Yashil", 8, 8)
]

for shape in shapes:
    print_shape_info(shape)
```

### 2. **Duck Typing**

Python'da polimorfizm uchun inheritancega hojat yo'q!

> "Agar u o'rdakdek yursa va o'rdakdek ovoz chiqarsa, demak u o'rdak!"

```python
class Dog:
    def speak(self):
        return "Vov-vov!"

class Cat:
    def speak(self):
        return "Myau!"

class Robot:
    def speak(self):
        return "Beep-boop!"

# Umumiy parent class yo'q, lekin hammasi speak() metodiga ega!
def make_it_speak(obj):
    print(obj.speak())

make_it_speak(Dog())    # Vov-vov!
make_it_speak(Cat())    # Myau!
make_it_speak(Robot())  # Beep-boop!
```

### 3. **Operator Overloading**

Operatorlarni qayta aniqlash:

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __add__(self, other):
        """+ operatori"""
        return Vector(self.x + other.x, self.y + other.y)
    
    def __sub__(self, other):
        """- operatori"""
        return Vector(self.x - other.x, self.y - other.y)
    
    def __mul__(self, scalar):
        """* operatori"""
        return Vector(self.x * scalar, self.y * scalar)
    
    def __str__(self):
        """str() va print() uchun"""
        return f"Vector({self.x}, {self.y})"
    
    def __repr__(self):
        """repr() uchun"""
        return f"Vector({self.x}, {self.y})"
    
    def __eq__(self, other):
        """== operatori"""
        return self.x == other.x and self.y == other.y
    
    def __len__(self):
        """len() uchun"""
        return int((self.x**2 + self.y**2)**0.5)

# Foydalanish
v1 = Vector(3, 4)
v2 = Vector(1, 2)

print(v1 + v2)    # Vector(4, 6)
print(v1 - v2)    # Vector(2, 2)
print(v1 * 2)     # Vector(6, 8)
print(v1 == v2)   # False
print(len(v1))    # 5
```

### 4. **Method Overloading (Simulation)**

Python'da to'g'ridan-to'g'ri overloading yo'q, lekin simulyatsiya qilish mumkin:

```python
class Calculator:
    def add(self, *args):
        """Istalgan sonlar yig'indisi"""
        return sum(args)
    
    def multiply(self, *args):
        """Istalgan sonlar ko'paytmasi"""
        result = 1
        for num in args:
            result *= num
        return result

calc = Calculator()
print(calc.add(2, 3))           # 5
print(calc.add(1, 2, 3, 4))     # 10
print(calc.multiply(2, 3))      # 6
print(calc.multiply(2, 3, 4))   # 24
```

---

## 💡 Real Hayotdan Amaliy Misollar

### Misol 1: To'lov Tizimi

```python
from abc import ABC, abstractmethod
from datetime import datetime

class PaymentMethod(ABC):
    """Barcha to'lov usullari uchun abstract class"""
    
    @abstractmethod
    def process_payment(self, amount):
        """To'lovni qayta ishlash"""
        pass
    
    @abstractmethod
    def get_transaction_fee(self, amount):
        """Tranzaksiya komissiyasi"""
        pass
    
    def validate_amount(self, amount):
        """Summani tekshirish"""
        return amount > 0


class CreditCard(PaymentMethod):
    def __init__(self, card_number, cvv, expiry):
        self.card_number = card_number
        self.cvv = cvv
        self.expiry = expiry
    
    def process_payment(self, amount):
        if not self.validate_amount(amount):
            return "❌ Noto'g'ri summa!"
        
        fee = self.get_transaction_fee(amount)
        total = amount + fee
        return f"""
✅ Karta orqali to'lov
Summa: {amount:,} so'm
Komissiya: {fee:,} so'm
Jami: {total:,} so'm
Karta: **** **** **** {self.card_number[-4:]}
"""
    
    def get_transaction_fee(self, amount):
        return amount * 0.02  # 2% komissiya


class PayPal(PaymentMethod):
    def __init__(self, email):
        self.email = email
    
    def process_payment(self, amount):
        if not self.validate_amount(amount):
            return "❌ Noto'g'ri summa!"
        
        fee = self.get_transaction_fee(amount)
        total = amount + fee
        return f"""
✅ PayPal orqali to'lov
Summa: {amount:,} so'm
Komissiya: {fee:,} so'm
Jami: {total:,} so'm
Email: {self.email}
"""
    
    def get_transaction_fee(self, amount):
        return amount * 0.03  # 3% komissiya


class BankTransfer(PaymentMethod):
    def __init__(self, account_number, bank_name):
        self.account_number = account_number
        self.bank_name = bank_name
    
    def process_payment(self, amount):
        if not self.validate_amount(amount):
            return "❌ Noto'g'ri summa!"
        
        fee = self.get_transaction_fee(amount)
        total = amount + fee
        return f"""
✅ Bank o'tkazmasi
Summa: {amount:,} so'm
Komissiya: {fee:,} so'm
Jami: {total:,} so'm
Bank: {self.bank_name}
Hisob: {self.account_number}
"""
    
    def get_transaction_fee(self, amount):
        return 5000  # Fikslangan komissiya


class CryptoCurrency(PaymentMethod):
    def __init__(self, wallet_address, crypto_type="Bitcoin"):
        self.wallet_address = wallet_address
        self.crypto_type = crypto_type
    
    def process_payment(self, amount):
        if not self.validate_amount(amount):
            return "❌ Noto'g'ri summa!"
        
        fee = self.get_transaction_fee(amount)
        total = amount + fee
        return f"""
✅ Kripto to'lov ({self.crypto_type})
Summa: {amount:,} so'm
Tarmoq to'lovi: {fee:,} so'm
Jami: {total:,} so'm
Hamyon: {self.wallet_address[:10]}...
"""
    
    def get_transaction_fee(self, amount):
        return amount * 0.01  # 1% tarmoq to'lovi


# Polimorfik funksiya
def checkout(payment_method, amount):
    """Har qanday to'lov usuli bilan ishlaydi!"""
    print("=" * 40)
    print(payment_method.process_payment(amount))
    print("=" * 40)


# Foydalanish
card = CreditCard("1234567890123456", "123", "12/25")
paypal = PayPal("user@example.com")
bank = BankTransfer("1234567890", "Xalq Banki")
crypto = CryptoCurrency("0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb")

# Bir xil funksiya, turli to'lov usullari!
checkout(card, 100000)
checkout(paypal, 100000)
checkout(bank, 100000)
checkout(crypto, 100000)
```

### Misol 2: Fayl Boshqarish Tizimi

```python
from abc import ABC, abstractmethod
import json

class FileHandler(ABC):
    """Fayl ishlash uchun abstract class"""
    
    def __init__(self, filename):
        self.filename = filename
    
    @abstractmethod
    def read(self):
        """Faylni o'qish"""
        pass
    
    @abstractmethod
    def write(self, data):
        """Faylga yozish"""
        pass
    
    @abstractmethod
    def get_file_info(self):
        """Fayl ma'lumotlari"""
        pass


class TextFileHandler(FileHandler):
    """Text fayllar uchun"""
    
    def read(self):
        try:
            with open(self.filename, 'r', encoding='utf-8') as f:
                return f.read()
        except FileNotFoundError:
            return "❌ Fayl topilmadi!"
    
    def write(self, data):
        with open(self.filename, 'w', encoding='utf-8') as f:
            f.write(data)
        return f"✅ {self.filename} ga yozildi"
    
    def get_file_info(self):
        return f"Text fayl: {self.filename}"


class JSONFileHandler(FileHandler):
    """JSON fayllar uchun"""
    
    def read(self):
        try:
            with open(self.filename, 'r', encoding='utf-8') as f:
                return json.load(f)
        except FileNotFoundError:
            return {}
        except json.JSONDecodeError:
            return "❌ Noto'g'ri JSON format!"
    
    def write(self, data):
        with open(self.filename, 'w', encoding='utf-8') as f:
            json.dump(data, f, ensure_ascii=False, indent=2)
        return f"✅ {self.filename} ga JSON yozildi"
    
    def get_file_info(self):
        return f"JSON fayl: {self.filename}"


class CSVFileHandler(FileHandler):
    """CSV fayllar uchun"""
    
    def read(self):
        try:
            with open(self.filename, 'r', encoding='utf-8') as f:
                lines = f.readlines()
                if not lines:
                    return []
                
                header = lines[0].strip().split(',')
                data = []
                for line in lines[1:]:
                    values = line.strip().split(',')
                    data.append(dict(zip(header, values)))
                return data
        except FileNotFoundError:
            return []
    
    def write(self, data):
        if not data:
            return "❌ Ma'lumot yo'q!"
        
        with open(self.filename, 'w', encoding='utf-8') as f:
            # Header
            header = ','.join(data[0].keys())
            f.write(header + '\n')
            
            # Rows
            for row in data:
                values = ','.join(str(v) for v in row.values())
                f.write(values + '\n')
        
        return f"✅ {self.filename} ga CSV yozildi"
    
    def get_file_info(self):
        data = self.read()
        return f"CSV fayl: {self.filename} ({len(data)} qator)"


# Polimorfik funksiyalar
def save_data(handler, data):
    """Har qanday FileHandler bilan ishlaydi"""
    print(handler.get_file_info())
    print(handler.write(data))
    print()

def load_data(handler):
    """Har qanday FileHandler bilan ishlaydi"""
    print(handler.get_file_info())
    data = handler.read()
    print(f"O'qildi: {len(str(data))} belgi")
    print()
    return data


# Foydalanish
text_handler = TextFileHandler("notes.txt")
json_handler = JSONFileHandler("config.json")
csv_handler = CSVFileHandler("users.csv")

# Text
save_data(text_handler, "Bu test matni!")

# JSON
save_data(json_handler, {
    "name": "Ali",
    "age": 25,
    "city": "Toshkent"
})

# CSV
save_data(csv_handler, [
    {"name": "Ali", "age": "25", "city": "Toshkent"},
    {"name": "Vali", "age": "30", "city": "Samarqand"}
])
```

### Misol 3: Xabarlar Yuborish Tizimi

```python
from abc import ABC, abstractmethod
from datetime import datetime

class Notification(ABC):
    """Xabarlar uchun abstract class"""
    
    def __init__(self, recipient, message):
        self.recipient = recipient
        self.message = message
        self.timestamp = datetime.now()
    
    @abstractmethod
    def send(self):
        """Xabar yuborish"""
        pass
    
    @abstractmethod
    def get_status(self):
        """Status olish"""
        pass
    
    def format_message(self):
        """Xabarni formatlash"""
        return f"""
Kimga: {self.recipient}
Xabar: {self.message}
Vaqt: {self.timestamp.strftime('%Y-%m-%d %H:%M:%S')}
"""


class EmailNotification(Notification):
    def __init__(self, recipient, message, subject):
        super().__init__(recipient, message)
        self.subject = subject
    
    def send(self):
        return f"""
📧 EMAIL YUBORILDI
To: {self.recipient}
Subject: {self.subject}
{self.format_message()}
Status: ✅ Yuborildi
"""
    
    def get_status(self):
        return "Email muvaffaqiyatli yuborildi"


class SMSNotification(Notification):
    def __init__(self, recipient, message):
        super().__init__(recipient, message)
        self.char_limit = 160
    
    def send(self):
        if len(self.message) > self.char_limit:
            return f"❌ Xabar juda uzun! (max {self.char_limit} belgi)"
        
        return f"""
📱 SMS YUBORILDI
To: {self.recipient}
{self.format_message()}
Belgilar: {len(self.message)}/{self.char_limit}
Status: ✅ Yuborildi
"""
    
    def get_status(self):
        return f"SMS yuborildi ({len(self.message)} belgi)"


class PushNotification(Notification):
    def __init__(self, recipient, message, title, icon="🔔"):
        super().__init__(recipient, message)
        self.title = title
        self.icon = icon
    
    def send(self):
        return f"""
{self.icon} PUSH NOTIFICATION
User: {self.recipient}
Title: {self.title}
{self.format_message()}
Status: ✅ Qurilmaga yuborildi
"""
    
    def get_status(self):
        return "Push notification yuborildi"


class TelegramNotification(Notification):
    def __init__(self, recipient, message, parse_mode="HTML"):
        super().__init__(recipient, message)
        self.parse_mode = parse_mode
    
    def send(self):
        return f"""
✈️ TELEGRAM XABAR
Chat ID: {self.recipient}
{self.format_message()}
Format: {self.parse_mode}
Status: ✅ Yuborildi
"""
    
    def get_status(self):
        return "Telegram xabar yuborildi"


# Notification Manager
class NotificationManager:
    """Barcha xabarlarni boshqarish"""
    
    def __init__(self):
        self.notifications = []
    
    def add_notification(self, notification):
        """Xabar qo'shish"""
        self.notifications.append(notification)
    
    def send_all(self):
        """Barcha xabarlarni yuborish - Polimorfizm!"""
        print("=" * 50)
        print("XABARLAR YUBORILMOQDA...")
        print("=" * 50)
        
        for notification in self.notifications:
            print(notification.send())
            print("-" * 50)
    
    def get_summary(self):
        """Umumiy ma'lumot"""
        print(f"\nJami xabarlar: {len(self.notifications)}")
        for i, notif in enumerate(self.notifications, 1):
            print(f"{i}. {notif.get_status()}")


# Foydalanish
manager = NotificationManager()

# Turli xabarlar qo'shish
manager.add_notification(
    EmailNotification("ali@example.com", "Hisobingiz yangilandi", "Account Update")
)

manager.add_notification(
    SMSNotification("+998901234567", "Tasdiqlash kodi: 123456")
)

manager.add_notification(
    PushNotification("user_123", "Yangi xabar keldi!", "Inbox", "💌")
)

manager.add_notification(
    TelegramNotification("@alidev", "<b>Muhim</b>: Yangilanish mavjud!")
)

# Barcha xabarlarni yuborish - bir funksiya!
manager.send_all()
manager.get_summary()
```

---

## 🎨 Magic Methods (Maxsus Metodlar)

Python'dagi maxsus metodlar polimorfizmni amalga oshirish uchun ishlatiladi:

```python
class Money:
    def __init__(self, amount, currency="UZS"):
        self.amount = amount
        self.currency = currency
    
    def __str__(self):
        """print() uchun"""
        return f"{self.amount:,} {self.currency}"
    
    def __repr__(self):
        """repr() uchun"""
        return f"Money({self.amount}, '{self.currency}')"
    
    def __add__(self, other):
        """+ operatori"""
        if self.currency != other.currency:
            raise ValueError("Turli valyutalarni qo'shib bo'lmaydi!")
        return Money(self.amount + other.amount, self.currency)
    
    def __sub__(self, other):
        """- operatori"""
        if self.currency != other.currency:
            raise ValueError("Turli valyutalarni ayirib bo'lmaydi!")
        return Money(self.amount - other.amount, self.currency)
    
    def __mul__(self, multiplier):
        """* operatori"""
        return Money(self.amount * multiplier, self.currency)
    
    def __truediv__(self, divisor):
        """/ operatori"""
        return Money(self.amount / divisor, self.currency)
    
    def __eq__(self, other):
        """== operatori"""
        return self.amount == other.amount and self.currency == other.currency
    
    def __lt__(self, other):
        """< operatori"""
        if self.currency != other.currency:
            raise ValueError("Turli valyutalarni solishtirib bo'lmaydi!")
        return self.amount < other.amount
    
    def __gt__(self, other):
        """> operatori"""
        if self.currency != other.currency:
            raise ValueError("Turli valyutalarni solishtirib bo'lmaydi!")
        return self.amount > other.amount
    
    def __bool__(self):
        """bool() uchun"""
        return self.amount > 0
    
    def __len__(self):
        """len() uchun - raqamlar soni"""
        return len(str(int(self.amount)))

# Foydalanish
m1 = Money(100000)
m2 = Money(50000)

print(m1 + m2)      # 150,000 UZS
print(m1 - m2)      # 50,000 UZS
print(m1 * 2)       # 200,000 UZS
print(m1 / 2)       # 50,000.0 UZS
print(m1 > m2)      # True
print(len(m1))      # 6 (100000 ning raqamlar soni)
```

---

## ⚡ Polimorfizmning Afzalliklari

### ✅ Afzalliklari:

1. **Moslashuvchanlik**: Yangi classlar qo'shish oson
2. **Qayta foydalanish**: Bir funksiya ko'p turlar bilan ishlaydi
3. **Extensibility**: Kodni kengaytirish oson
4. **Maintainability**: Kodni saqlash va yangilash qulayroq
5. **Loose Coupling**: Classlar mustaqilroq

```python
# Yangi to'lov usuli qo'shish juda oson!
class ApplePay(PaymentMethod):
    def process_payment(self, amount):
        return "✅ Apple Pay orqali to'landi"
    
    def get_transaction_fee(self, amount):
        return 0  # Komissiya yo'q

# Mavjud kod o'zgarmaydi!
checkout(ApplePay(), 100000)
```

---

## 🎓 Best Practices

### 1. Abstract Base Classes dan foydalaning

```python
from abc import ABC, abstractmethod

class Vehicle(ABC):
    @abstractmethod
    def start(self):
        pass
    
    @abstractmethod
    def stop(self):
        pass

# Bu class yaratib bo'lmaydi
# vehicle = Vehicle()  # TypeError!
```

### 2. Interface yarating

```python
class Drawable(ABC):
    @abstractmethod
    def draw(self):
        pass

class Movable(ABC):
    @abstractmethod
    def move(self, x, y):
        pass

class GameObject(Drawable, Movable):
    def draw(self):
        print("Chizilmoqda...")
    
    def move(self, x, y):
        print(f"({x}, {y}) ga harakatlanmoqda")
```

### 3. Duck Typing'dan to'g'ri foydalaning

```python
def process_items(items):
    """Har qanday iterable ob'ekt bilan ishlaydi"""
    for item in items:
        print(item)

process_items([1, 2, 3])           # List
process_items((1, 2, 3))           # Tuple
process_items({1, 2, 3})           # Set
process_items("abc")               # String
process_items(range(3))            # Range
```

---

## 🎯 Xulosa

Polimorfizm - bu OOP ning eng kuchli jihatlarldan biri:

- 🎭 **Bir interfeys, ko'p realizatsiya**
- 🔄 **Moslashuvchan va kengaytiriladigan kod**
- 🧩 **Loose coupling va modullilik**
- 🚀 **Kodni qayta ishlatish**
- 💪 **Kuchli abstraksiya**

Polimorfizmdan to'g'ri foydalanish kodingizni professional va maintainableroq qiladi!

---

## 📖 Qo'shimcha O'rganish

- Design Patterns: Strategy, Factory, Observer
- SOLID Principles: Liskov Substitution Principle
- Type Hints va Protocol
- Multiple Dispatch

**Esda tuting**: Polimorfizm - bu kodingizni moslashuvchan va kengaytiriladigan qilishning kaliti! 🎨
