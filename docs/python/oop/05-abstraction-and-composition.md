---
lesson: true
category: OOP & Advanced Python
short: Abstraction
description: "Abstraction in Python with abstract base classes (ABC and abstractmethod), composition versus inheritance, and the four pillars of OOP side by side."
---

# Abstraction & Composition

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Explain abstraction as "show what, hide how"
    - Enforce a contract with an abstract base class
    - Tell abstraction and encapsulation apart
    - Choose between inheritance ("is-a") and composition ("has-a")
    - Explain the four pillars of OOP with your own examples

**Prerequisites:** [Inheritance](03-inheritance.md) and [Polymorphism](04-polymorphism.md)

!!! info "How this lesson is organised"
    **Part A** (sections 1 and 2) covers **abstraction**, the fourth pillar of OOP. **Part B** (sections 3 and 4) covers composition, and ends with all four pillars side by side.

## What is Abstraction?

Start with a small checkout. Two payment classes, and one function that uses them:

```python
class UPIPayment:
    def pay(self, amount: float) -> str:
        return f"Paid ₹{amount} via UPI"

class CardPayment:
    def pay(self, amount: float) -> str:
        fee = amount * 0.02
        return f"Paid ₹{amount} via card (2% fee: ₹{fee:.2f})"

def checkout(method, amount: float) -> None:
    print(method.pay(amount))

checkout(UPIPayment(), 1500)
checkout(CardPayment(), 1500)
```

```{ .text .output }
Paid ₹1500 via UPI
Paid ₹1500 via card (2% fee: ₹30.00)
```

Read `checkout()` again. It knows exactly one thing about a payment object: it has `pay(amount)`. It doesn't know that a card charges a fee, and it doesn't need to. If the fee changes tomorrow, `checkout()` stays the same.

That is **abstraction**: showing **what** an object can do and hiding **how** it does it.

!!! example "Real-life analogy: driving a car"
    To drive, you use a steering wheel, an accelerator and a brake. You don't need to know how fuel injection or the gearbox works. And when you switch from a petrol car to an electric one, the controls are the same, even though everything under the bonnet has changed.

    The controls are the **interface** (the *what*). The engine is the **implementation** (the *how*).

You already rely on abstraction every day in Python. `sorted(marks)` gives you a sorted list, and you've never needed to know which sorting algorithm runs inside.

In your own code, abstraction means agreeing on **which methods a kind of object must offer**, separately from how each class implements them. In the checkout, the agreement is: "every payment method has `pay(amount)`". `checkout()` depends only on that agreement.

## Abstract Base Classes

So far the agreement "every payment method has `pay()`" is only a promise. Nothing enforces it:

```python
class GiftCard:
    def redeem(self, amount: float) -> str:      # named redeem, not pay
        return f"Redeemed ₹{amount}"

def checkout(method, amount: float) -> None:
    print(method.pay(amount))

checkout(GiftCard(), 500)
```

```{ .text .output }
AttributeError: 'GiftCard' object has no attribute 'pay'
```

The mistake was made when `GiftCard` was written, but it shows up only when `checkout()` reaches that line, possibly in front of a customer.

Python's `abc` module turns the promise into a **contract**:

```python
from abc import ABC, abstractmethod

class PaymentMethod(ABC):                 # ABC = Abstract Base Class
    @abstractmethod
    def pay(self, amount: float) -> str:
        """Every payment method must implement this."""

    def receipt(self, amount: float) -> str:      # a normal method: children inherit it
        return f"Receipt: {self.pay(amount)}"

class UPIPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ₹{amount} via UPI"

class BrokenPayment(PaymentMethod):
    pass                                  # forgot to implement pay()

print(UPIPayment().receipt(500))
BrokenPayment()
```

```{ .text .output }
Receipt: Paid ₹500 via UPI
TypeError: Can't instantiate abstract class BrokenPayment without an implementation for abstract method 'pay'
```

!!! info "Seeing a slightly different error?"
    The wording above is from Python 3.12 and newer. On Python 3.11 and older the same error ends with `with abstract method pay`. The meaning is identical.

- A class that inherits from `ABC` and has at least one `@abstractmethod` is an **abstract class**. You cannot create objects from it: `PaymentMethod()` raises the same `TypeError`.
- A child must implement **every** abstract method before it can be instantiated.
- An abstract class can still contain normal methods, like `receipt()`, which children inherit.
- The mistake is caught the moment the object is **created**, not later when `pay()` happens to be called.

This is how the two halves of abstraction fit together. `checkout()` only needs to know that `pay()` exists: that is "hide the how". The abstract class **guarantees** that it exists: that is the contract.

| | Normal parent class | Abstract base class |
|---|---|---|
| Can create objects from it | Yes | No |
| Child forgets a method | Parent's version runs silently | `TypeError` on creation |
| Purpose | Share working code | Define a contract, and optionally share code |

!!! tip "Abstraction vs encapsulation"
    These two are easy to mix up, and interviewers know it.

    | | Encapsulation | Abstraction |
    |---|---|---|
    | Question it answers | How do I **protect** the data? | What should the outside world **see**? |
    | Focus | Hiding **data** behind methods | Hiding **complexity** behind a simple interface |
    | Python tools | `_name`, `@property` | Abstract base classes, well-named methods |
    | Example | `_balance` changes only through `deposit()` | `checkout()` only knows `pay()` exists |

!!! realworld "In Real Projects"
    Payment gateways, notification channels, file storage (local disk, Amazon S3) and report exporters (PDF, Excel, CSV) are almost always written as one abstract base class with several implementations. The rest of the application depends only on the base class, so a new gateway or storage provider can be added without touching existing code.

!!! info "End of Part A"
    You can now define a contract and have Python enforce it. This is a good place to pause in class.

## Composition: "has-a" Instead of "is-a"

Not everything should be inheritance. A `Car` **has an** `Engine`; it **isn't an** engine. Model "has-a" relationships by storing objects as attributes. This is called **composition**.

```python
class Address:
    def __init__(self, city: str, pincode: str) -> None:
        self.city = city
        self.pincode = pincode

    def __str__(self) -> str:
        return f"{self.city} - {self.pincode}"

class Customer:
    def __init__(self, name: str, address: Address) -> None:
        self.name = name
        self.address = address            # Customer HAS an Address

c = Customer("Asha", Address("Hyderabad", "500081"))
print(f"{c.name} lives in {c.address}")
print(c.address.city)
```

```{ .text .output }
Asha lives in Hyderabad - 500081
Hyderabad
```

Composition and polymorphism work well together. An order **has a** payment method, and it doesn't care which one:

```python
from abc import ABC, abstractmethod

class PaymentMethod(ABC):
    @abstractmethod
    def pay(self, amount: float) -> str:
        """Every payment method must implement this."""

class UPIPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ₹{amount} via UPI"

class WalletPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ₹{amount} from wallet"

class Order:
    def __init__(self, amount: float, payment: PaymentMethod) -> None:
        self.amount = amount
        self.payment = payment            # Order HAS a payment method

    def complete(self) -> str:
        return "Order complete. " + self.payment.pay(self.amount)

print(Order(1500, UPIPayment()).complete())
print(Order(800, WalletPayment()).complete())
```

```{ .text .output }
Order complete. Paid ₹1500 via UPI
Order complete. Paid ₹800 from wallet
```

| Use | When | Example |
|-----|------|---------|
| **Inheritance** | "is-a" | `Student` is a `User` |
| **Composition** | "has-a" | `Order` has `OrderItem`s, `Customer` has an `Address` |

!!! tip "Prefer composition when in doubt"
    Deep inheritance chains are hard to change: a small edit in a grandparent can break every class below it. Many experienced developers follow the rule **"favour composition over inheritance"**. Use inheritance when "is-a" is clearly true and the child really is a specialised version of the parent.

## The Four Pillars of OOP

You've now learned all four. This table is the one to remember for interviews.

| Pillar | Meaning | One-line example | Lesson |
|--------|---------|------------------|--------|
| **Encapsulation** | Bundle data with methods and protect it | `_balance` changes only through `deposit()` | [Class Members & Encapsulation](02-class-members-and-encapsulation.md) |
| **Inheritance** | Reuse and extend an existing class | `class Student(User)` | [Inheritance](03-inheritance.md) |
| **Polymorphism** | Same call, different behaviour | `method.pay(amount)` works for UPI, card and wallet | [Polymorphism](04-polymorphism.md) |
| **Abstraction** | Show what, hide how | `PaymentMethod(ABC)` with an abstract `pay()` | This lesson |

All four in one small example:

```python
from abc import ABC, abstractmethod

class Account(ABC):                                   # abstraction: a contract
    def __init__(self, owner: str, balance: float) -> None:
        self.owner = owner
        self._balance = balance                       # encapsulation: protected data

    @property
    def balance(self) -> float:
        return self._balance

    @abstractmethod
    def monthly_interest(self) -> float:
        """Each account type calculates interest its own way."""

class SavingsAccount(Account):                        # inheritance
    def monthly_interest(self) -> float:
        return self._balance * 0.04 / 12

class CurrentAccount(Account):                        # inheritance
    def monthly_interest(self) -> float:
        return 0.0

accounts = [SavingsAccount("Asha", 60000), CurrentAccount("Ravi", 60000)]
for account in accounts:                              # polymorphism
    print(f"{account.owner}: ₹{account.monthly_interest():.2f}")
```

```{ .text .output }
Asha: ₹200.00
Ravi: ₹0.00
```

??? question "Checkpoint: predict the output before you expand this"
    ```python
    from abc import ABC, abstractmethod

    class Notifier(ABC):
        @abstractmethod
        def send(self, message: str) -> str:
            ...

    class EmailNotifier(Notifier):
        def send(self, message: str) -> str:
            return f"EMAIL: {message}"

    class SMSNotifier(Notifier):
        def send_sms(self, message: str) -> str:
            return f"SMS: {message}"

    print(EmailNotifier().send("Class at 7 PM"))
    print(SMSNotifier().send_sms("Class at 7 PM"))
    ```

    **Answer:**

    ```{ .text .output }
    EMAIL: Class at 7 PM
    TypeError: Can't instantiate abstract class SMSNotifier without an implementation for abstract method 'send'
    ```

    `SMSNotifier` wrote `send_sms()` instead of `send()`, so the abstract method is still missing. The error appears at `SMSNotifier()`, before `send_sms` is ever called. That early failure is the whole point of an abstract class.

## Common Mistakes

| Mistake | Error / Result | Fix |
|---------|----------------|-----|
| Instantiating an abstract class | `TypeError: Can't instantiate abstract class ...` | Create objects from a concrete child |
| Child forgets one abstract method | Same `TypeError` when the child is instantiated | Implement **every** `@abstractmethod` |
| Child misspells the abstract method (`send_sms` for `send`) | Same `TypeError`; the abstract method is still missing | Use the exact name from the base class |
| `@abstractmethod` without inheriting from `ABC` | No enforcement; objects are created anyway | `class Base(ABC):` |
| Using inheritance for "has-a" (`class Car(Engine)`) | Awkward, fragile design | Store the object as an attribute |
| Creating the inner object but never storing it on `self` | `AttributeError` when a method tries to use it | `self.engine = engine` in `__init__` |

## Practice Exercises

**Easy**

1. Create an `Engine` class with a `start()` method and a `Car` class that **has an** engine. `car.start()` should call the engine's `start()` and add the car's name.
2. Create an abstract class `Shape` with an abstract method `area()`, and children `Circle`, `Rectangle` and `Triangle`. Loop over a list of shapes and print each class name and area. Then write a `Hexagon(Shape)` that forgets `area()` and show what happens.

**Medium**

3. Create an abstract class `Exporter` with an abstract method `format_row(name, marks)` and a normal method `export(students)` that takes a dict of names and marks and returns one formatted row per line. Write `CsvExporter` (rows like `Asha,82`) and `TextExporter` (rows like `Asha scored 82`).

**Challenge**

4. Model a notification system: an abstract `Notifier` with `send(user, message)`, and `EmailNotifier`, `SMSNotifier` and `WhatsAppNotifier` implementations (each prints its own format). Create a `User` class that **has a** list of preferred notifiers (composition) and a method `notify(message)` that sends through all of them.

??? success "Solution 1: Car has an Engine"

    ```python
    class Engine:
        def __init__(self, kind: str) -> None:
            self.kind = kind

        def start(self) -> str:
            return f"{self.kind} engine started"

    class Car:
        def __init__(self, name: str, engine: Engine) -> None:
            self.name = name
            self.engine = engine              # composition

        def start(self) -> str:
            return f"{self.name}: {self.engine.start()}"

    print(Car("Nexon", Engine("Electric")).start())     # Nexon: Electric engine started
    ```

??? success "Solution 2: abstract Shape"

    ```python
    import math
    from abc import ABC, abstractmethod

    class Shape(ABC):
        @abstractmethod
        def area(self) -> float:
            ...

    class Circle(Shape):
        def __init__(self, r: float) -> None:
            self.r = r

        def area(self) -> float:
            return round(math.pi * self.r ** 2, 2)

    class Rectangle(Shape):
        def __init__(self, length: float, width: float) -> None:
            self.length = length
            self.width = width

        def area(self) -> float:
            return self.length * self.width

    class Triangle(Shape):
        def __init__(self, base: float, height: float) -> None:
            self.base = base
            self.height = height

        def area(self) -> float:
            return 0.5 * self.base * self.height

    for shape in [Circle(3), Rectangle(4, 5), Triangle(6, 2)]:
        print(type(shape).__name__, shape.area())
    # Circle 28.27 / Rectangle 20 / Triangle 6.0

    class Hexagon(Shape):
        pass                                  # forgot area()

    Hexagon()
    # TypeError: Can't instantiate abstract class Hexagon without an implementation for abstract method 'area'
    ```

??? success "Solution 3: Exporter"

    ```python
    from abc import ABC, abstractmethod

    class Exporter(ABC):
        @abstractmethod
        def format_row(self, name: str, marks: int) -> str:
            ...

        def export(self, students: dict[str, int]) -> str:      # normal method, written once
            rows = [self.format_row(name, marks) for name, marks in students.items()]
            return "\n".join(rows)

    class CsvExporter(Exporter):
        def format_row(self, name: str, marks: int) -> str:
            return f"{name},{marks}"

    class TextExporter(Exporter):
        def format_row(self, name: str, marks: int) -> str:
            return f"{name} scored {marks}"

    students = {"Asha": 82, "Ravi": 67}
    print(CsvExporter().export(students))
    print(TextExporter().export(students))
    # Asha,82
    # Ravi,67
    # Asha scored 82
    # Ravi scored 67
    ```

    `export()` lives in the abstract class and calls `self.format_row()`. Each child supplies only the part that differs.

??? success "Solution 4: notification system"

    ```python
    from abc import ABC, abstractmethod

    class Notifier(ABC):
        @abstractmethod
        def send(self, user: "User", message: str) -> None:
            ...

    class EmailNotifier(Notifier):
        def send(self, user: "User", message: str) -> None:
            print(f"[EMAIL to {user.email}] {message}")

    class SMSNotifier(Notifier):
        def send(self, user: "User", message: str) -> None:
            print(f"[SMS to {user.phone}] {message[:40]}")

    class WhatsAppNotifier(Notifier):
        def send(self, user: "User", message: str) -> None:
            print(f"[WhatsApp to {user.phone}] {message}")

    class User:
        def __init__(self, name: str, email: str, phone: str, notifiers: list[Notifier]) -> None:
            self.name = name
            self.email = email
            self.phone = phone
            self.notifiers = notifiers        # composition

        def notify(self, message: str) -> None:
            for notifier in self.notifiers:   # polymorphism
                notifier.send(self, message)

    asha = User("Asha", "asha@ksr.com", "98765 43210", [EmailNotifier(), WhatsAppNotifier()])
    asha.notify("Your class starts at 7 PM today")
    # [EMAIL to asha@ksr.com] Your class starts at 7 PM today
    # [WhatsApp to 98765 43210] Your class starts at 7 PM today
    ```

!!! note "Mini Assignment"
    Finish the OOP version of `student_manager`. Make `Person` an abstract class with an abstract `describe()` method, implemented by `Student` and `Trainer`. Add a `Batch` class that **has** one trainer and many students (composition), with `__len__` returning the number of students. `Batch.report()` should print the trainer, each student's grade and the batch average, and use polymorphism by calling `describe()` on every person.

## Interview Questions

!!! interview "1. What is abstraction? How is it different from encapsulation?"
    Abstraction exposes what an object does and hides how it does it, usually through an interface or abstract class. Encapsulation hides an object's data and allows changes only through controlled methods. Abstraction is about design (what to show); encapsulation is about protection (what to restrict).

!!! interview "2. What is an abstract class? Can you instantiate one?"
    A class that inherits from `ABC` and has one or more `@abstractmethod` methods. It defines a contract for its children and cannot be instantiated. A child can be instantiated only after it implements every abstract method.

!!! interview "3. What is the difference between inheritance and composition?"
    Inheritance models "is-a": the child is a specialised version of the parent and inherits its members. Composition models "has-a": an object holds other objects as attributes and delegates work to them. Composition is more flexible and is preferred when "is-a" is not clearly true.

!!! interview "4. What are the four pillars of OOP?"
    Encapsulation (bundle and protect data), inheritance (reuse and extend classes), polymorphism (same interface, different behaviour) and abstraction (expose what, hide how).

!!! interview "Scenario: a teammate adds a new payment class but names the method `make_payment()` instead of `pay()`. Nobody notices until a customer's checkout crashes. How do you stop this happening again?"
    Make `PaymentMethod` an abstract base class with an abstract `pay()` method, and have every payment class inherit from it. A class without `pay()` then raises `TypeError` the moment an object is created, so the mistake is found during development or testing, not at checkout.

## Summary

| Concept | Remember |
|---------|----------|
| Abstraction | Show what an object does, hide how |
| Abstract class | `ABC` + `@abstractmethod`: a contract children must implement |
| When it fails | At object creation, not later when the method is called |
| Abstraction vs encapsulation | Abstraction hides complexity; encapsulation protects data |
| Composition | "has-a": store objects as attributes; often better than deep inheritance |
| 4 pillars | Encapsulation, inheritance, polymorphism, abstraction |

**Next lesson:** [Exception Handling](06-exception-handling.md), dealing with errors gracefully.
