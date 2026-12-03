---
lesson: true
category: OOP & Advanced Python
short: Polymorphism
description: "Polymorphism in Python: one method name with many behaviours, replacing if/elif chains, duck typing and operator overloading with dunder methods."
---

# Polymorphism

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Use polymorphism to treat different objects the same way
    - Replace an `if/elif` chain on type with one method call
    - Explain duck typing and say when it can go wrong
    - Make your own classes work with `len()`, `+` and `in`

**Prerequisites:** [Inheritance](03-inheritance.md)

!!! info "How this lesson is organised"
    This lesson has one idea: **one method name, many behaviours**. Section 1 shows it with inheritance, section 2 shows it without a shared parent, and section 3 shows that Python's own `len()` and `+` work the same way. Polymorphism is the third of the four pillars of OOP.

## What is Polymorphism?

**Polymorphism** ("many forms") means the **same method call** behaves differently depending on the object it's called on.

You've already written polymorphic code. In the last lesson, `User`, `Student` and `Admin` each had their own `dashboard()`:

```python
class User:
    def __init__(self, name: str) -> None:
        self.name = name

    def dashboard(self) -> str:
        return f"Welcome {self.name}"

class Student(User):
    def dashboard(self) -> str:
        return f"Welcome {self.name}: your courses and assignments"

class Admin(User):
    def dashboard(self) -> str:
        return f"Welcome {self.name}: users, payments, reports"

people = [User("Guest"), Student("Asha"), Admin("Ravi")]

for person in people:
    print(person.dashboard())        # same call, three behaviours
```

```{ .text .output }
Welcome Guest
Welcome Asha: your courses and assignments
Welcome Ravi: users, payments, reports
```

The loop never asks "is this a student or an admin?". It calls `dashboard()` and each object answers in its own way. That is polymorphism.

!!! example "Real-life analogy: a universal remote"
    You press the same **Power** button on a TV, an AC and a music system. Each device responds in its own way. The button (method name) is the same; the behaviour depends on the device (object).

### Why it matters

Here is the same idea in a checkout. First, the version **without** polymorphism:

```python
def checkout(method: str, amount: float) -> None:
    if method == "upi":
        print(f"Paid ₹{amount} via UPI")
    elif method == "card":
        print(f"Paid ₹{amount} via card (2% fee: ₹{amount * 0.02:.2f})")
    elif method == "wallet":
        print(f"Paid ₹{amount} from wallet")

checkout("card", 1500)
```

```{ .text .output }
Paid ₹1500 via card (2% fee: ₹30.00)
```

Every new payment type means editing `checkout()` and adding another `elif`. Now the polymorphic version:

```python
class PaymentMethod:
    def pay(self, amount: float) -> str:
        return f"Paid ₹{amount}"

class UPIPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ₹{amount} via UPI"

class CardPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ₹{amount} via card (2% fee: ₹{amount * 0.02:.2f})"

class WalletPayment(PaymentMethod):
    def pay(self, amount: float) -> str:
        return f"Paid ₹{amount} from wallet"

def checkout(method: PaymentMethod, amount: float) -> None:
    print(method.pay(amount))            # no if / elif

for method in [UPIPayment(), CardPayment(), WalletPayment()]:
    checkout(method, 1500)
```

```{ .text .output }
Paid ₹1500 via UPI
Paid ₹1500 via card (2% fee: ₹30.00)
Paid ₹1500 from wallet
```

`checkout()` has no `if` for each payment type. Adding `NetBankingPayment` tomorrow needs a new class and **no change** to `checkout()`. Code that already works stays untouched.

## Duck Typing

In the example above, every payment class inherits from `PaymentMethod`. Look at what `checkout()` actually uses, though: only the method name `pay`. Inheritance was one way to make sure every class has that name. Python itself doesn't ask for a shared parent:

```python
class UPIPayment:
    def pay(self, amount: float) -> str:
        return f"Paid ₹{amount} via UPI"

class CashOnDelivery:                    # no shared parent
    def pay(self, amount: float) -> str:
        return f"Collect ₹{amount} at the door"

def checkout(method, amount: float) -> None:
    print(method.pay(amount))

checkout(UPIPayment(), 1500)
checkout(CashOnDelivery(), 1500)
```

```{ .text .output }
Paid ₹1500 via UPI
Collect ₹1500 at the door
```

Python doesn't check what class an object **is**. It only checks whether the object **has** the method being called. This is **duck typing**: "If it walks like a duck and quacks like a duck, it's a duck."

| | Polymorphism through inheritance | Duck typing |
|---|---|---|
| Classes share a parent | Yes | Not needed |
| What makes it work | Child overrides the parent's method | Object simply has the method |
| If the method is missing | The parent's version runs | `AttributeError` when the call is reached |
| Good for | Related classes with shared code | Unrelated classes that offer the same action |

!!! mistake "Common Mistake: an object without the method"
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

    Duck typing is flexible, but the mistake only shows up when that line runs, possibly in front of a customer. The next lesson, [Abstraction & Composition](05-abstraction-and-composition.md), shows how to catch it earlier.

## Polymorphism in Built-ins: Operator Overloading

Python's built-in functions and operators are polymorphic too:

```python
print(len("Python"), len([10, 20, 30]), len({"a": 1}))
print(5 + 3, "5" + "3", [5] + [3])
```

```{ .text .output }
6 3 1
8 53 [5, 3]
```

`len()` works on strings, lists and dicts. `+` adds numbers but joins strings and lists. How? Each type defines dunder methods: `len(x)` calls `x.__len__()`, and `a + b` calls `a.__add__(b)`.

Define them in your own class and your objects work with the same built-ins. Giving an operator a meaning for your class is called **operator overloading**.

```python
class Playlist:
    def __init__(self, songs: list[str]) -> None:
        self.songs = songs

    def __len__(self) -> int:                        # len(playlist)
        return len(self.songs)

    def __add__(self, other: "Playlist") -> "Playlist":     # playlist + playlist
        return Playlist(self.songs + other.songs)

    def __contains__(self, song: str) -> bool:       # "Song A" in playlist
        return song in self.songs

morning = Playlist(["Song A", "Song B"])
evening = Playlist(["Song C"])

combined = morning + evening
print(len(combined), combined.songs)
print("Song C" in combined, "Song Z" in combined)
```

```{ .text .output }
3 ['Song A', 'Song B', 'Song C']
True False
```

| You write | Python calls | You've seen it in |
|-----------|--------------|-------------------|
| `print(obj)` | `obj.__str__()` | Classes & Objects |
| `a == b` | `a.__eq__(b)` | Class Members & Encapsulation |
| `len(obj)` | `obj.__len__()` | This lesson |
| `a + b` | `a.__add__(b)` | This lesson |
| `x in obj` | `obj.__contains__(x)` | This lesson |

There are more of these, such as `__lt__` for `<`. You don't need them yet. The pattern is always the same: Python turns the operator into a method call on your object.

??? question "Checkpoint: predict the output before you expand this"
    ```python
    class Shape:
        def area(self) -> float:
            return 0

        def describe(self) -> str:
            return f"{type(self).__name__} with area {self.area()}"

    class Square(Shape):
        def __init__(self, side: float) -> None:
            self.side = side

        def area(self) -> float:
            return self.side ** 2

    class Dot(Shape):
        pass

    for shape in [Square(4), Dot()]:
        print(shape.describe())
    ```

    **Answer:**

    ```{ .text .output }
    Square with area 16
    Dot with area 0
    ```

    `describe()` is written once in `Shape`. `self.area()` runs `Square.area()` for the square, and falls back to `Shape.area()` for the dot, which doesn't override it.

    **Think about it:** is "area 0" a sensible answer for a shape whose author forgot to write `area()`? It hides a mistake. The next lesson fixes exactly this.

## Common Mistakes

| Mistake | Error / Result | Fix |
|---------|----------------|-----|
| `if isinstance(...)` / `elif` chains for each type | Every new type means editing old code | Give each class the same method and just call it |
| Method name differs between classes (`pay` vs `make_payment`) | `AttributeError` at the call | Agree on one name and use it in every class |
| Child misspells the method it meant to override (`dashbord`) | No error; the parent's version runs | Use the exact same name |
| `__add__` that changes `self` and returns nothing | `a + b` gives `None` and `a` is modified | Return a **new** object |
| `__len__` that returns a string or a float | `TypeError: 'str' object cannot be interpreted as an integer` | Return a whole number |

## Practice Exercises

**Easy**

1. Create classes `Dog`, `Cat` and `Cow`, each with a `speak()` method returning its sound. Loop over a list containing one of each and print what it says.
2. Create a class `Team` that holds a list of member names. Add `__len__` so `len(team)` returns the number of members.

**Medium**

3. Create `Shape` with a method `area()` returning 0, and children `Circle`, `Rectangle` and `Triangle` that override `area()`. Loop over a list of shapes and print each class name and area.
4. Create a class `Money` with `rupees`. Add `__add__` so two `Money` objects can be added, `__eq__` so they can be compared, and `__str__` so they print as `₹1,500`.

**Challenge**

5. This function has an `if/elif` chain on ticket type. Replace it with three classes, `RegularTicket`, `StudentTicket` and `VipTicket`, each with a `price(base)` method. The output must stay the same. Then add a `SeniorTicket` (30% off) **without editing** any existing class or the loop body.

    ```python
    def ticket_price(kind: str, base: float) -> float:
        if kind == "regular":
            return base
        elif kind == "student":
            return base * 0.5
        elif kind == "vip":
            return base * 2 + 100

    for kind in ["regular", "student", "vip"]:
        print(kind, ticket_price(kind, 200))
    ```

    ```{ .text .output }
    regular 200
    student 100.0
    vip 500
    ```

??? success "Solution 1: animals"

    ```python
    class Dog:
        def speak(self) -> str:
            return "Woof"

    class Cat:
        def speak(self) -> str:
            return "Meow"

    class Cow:
        def speak(self) -> str:
            return "Moo"

    for animal in [Dog(), Cat(), Cow()]:
        print(type(animal).__name__, "says", animal.speak())
    # Dog says Woof / Cat says Meow / Cow says Moo
    ```

??? success "Solution 2: Team"

    ```python
    class Team:
        def __init__(self, members: list[str]) -> None:
            self.members = members

        def __len__(self) -> int:
            return len(self.members)

    print(len(Team(["Asha", "Ravi", "Meena"])))     # 3
    ```

??? success "Solution 3: Shape"

    ```python
    import math

    class Shape:
        def area(self) -> float:
            return 0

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
    ```

??? success "Solution 4: Money"

    ```python
    class Money:
        def __init__(self, rupees: int) -> None:
            self.rupees = rupees

        def __add__(self, other: "Money") -> "Money":
            return Money(self.rupees + other.rupees)

        def __eq__(self, other: object) -> bool:
            if not isinstance(other, Money):
                return False
            return self.rupees == other.rupees

        def __str__(self) -> str:
            return f"₹{self.rupees:,}"

    total = Money(1000) + Money(500)
    print(total)                          # ₹1,500
    print(total == Money(1500))           # True
    ```

??? success "Solution 5: tickets"

    ```python
    class RegularTicket:
        name = "regular"

        def price(self, base: float) -> float:
            return base

    class StudentTicket:
        name = "student"

        def price(self, base: float) -> float:
            return base * 0.5

    class VipTicket:
        name = "vip"

        def price(self, base: float) -> float:
            return base * 2 + 100

    class SeniorTicket:                       # added later: nothing above changed
        name = "senior"

        def price(self, base: float) -> float:
            return base * 0.7

    for ticket in [RegularTicket(), StudentTicket(), VipTicket(), SeniorTicket()]:
        print(ticket.name, ticket.price(200))
    # regular 200 / student 100.0 / vip 500 / senior 140.0
    ```

    The four classes share no parent. The loop works because each one has `name` and `price()`. That is duck typing.

!!! note "Mini Assignment"
    Continue your `student_manager` from the last lesson. Put some `Student` and `Trainer` objects into one list called `people`. Write a function `print_directory(people)` that prints `describe()` for every person, with no `if` and no `isinstance()` inside it. Then add a class `Guest` that has **no parent**, only a `name` and its own `describe()`. Add a guest to the list and check that `print_directory()` still works without any change.

## Interview Questions

!!! interview "1. What is polymorphism? Give an example."
    The ability of different objects to respond to the same method call in their own way. Example: `UPIPayment`, `CardPayment` and `WalletPayment` all implement `pay()`, so `checkout(method, amount)` works with any of them. Built-ins like `len()` and `+` are polymorphic too.

!!! interview "2. What is duck typing?"
    Python decides whether an object is suitable by the methods it has, not by its class or parent. If an object has a `pay()` method, it can be used wherever `pay()` is called, with no shared base class required.

!!! interview "3. What is operator overloading?"
    Giving an operator or built-in function a meaning for your own class by defining dunder methods: `__add__` for `+`, `__eq__` for `==`, `__len__` for `len()`, `__lt__` for `<`.

!!! interview "Scenario: your `checkout()` function has a long `if/elif` chain on payment type, and every new gateway breaks something. How would you redesign it?"
    Write one class per gateway, each with a `pay()` method. `checkout()` receives a payment object and calls `pay()` on it. A new gateway becomes a new class, and the existing, tested code is not edited.

## Summary

| Concept | Remember |
|---------|----------|
| Polymorphism | Same call, different behaviour: `person.dashboard()` |
| Why it matters | Replaces `if/elif` chains; new types need no changes to old code |
| Through inheritance | Children override the parent's method |
| Duck typing | An object works if it has the method; no shared parent needed |
| The risk | A missing or misspelled method fails only when the call runs |
| Operator overloading | `__len__`, `__add__`, `__contains__`, `__eq__` hook into built-ins |

**Next lesson:** [Abstraction & Composition](05-abstraction-and-composition.md), turning "every class has this method" into a rule Python enforces.
