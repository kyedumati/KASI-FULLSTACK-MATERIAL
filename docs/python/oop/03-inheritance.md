---
lesson: true
category: OOP & Advanced Python
short: Inheritance
description: "Inheritance in Python: parent and child classes, super(), method overriding, types of inheritance and the method resolution order (MRO)."
---

# Inheritance

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Create child classes that inherit from a parent class
    - Extend a parent's `__init__` with `super()`
    - Override methods to change or extend behaviour in a child class
    - Name the types of inheritance and recognise each from its shape
    - Explain how Python decides which method to run (the MRO)

**Prerequisites:** [Classes & Objects](01-classes-and-objects.md) and [Class Members & Encapsulation](02-class-members-and-encapsulation.md)

!!! info "How this lesson is organised"
    **Part A** (sections 1 to 3) covers reuse: parents, children, `super()` and overriding.
    **Part B** (sections 4 and 5) covers the shapes inheritance can take and how Python resolves method names.
    Inheritance is the second of the **four pillars of OOP**.

## What is Inheritance?

Two kinds of people use a training app: students and trainers. Both have a name and an email, and both log in. A first attempt writes each class separately:

```python
class Student:
    def __init__(self, name: str, email: str) -> None:
        self.name = name
        self.email = email

    def login(self) -> str:
        return f"{self.name} logged in"

class Trainer:
    def __init__(self, name: str, email: str) -> None:
        self.name = name                 # repeated
        self.email = email               # repeated

    def login(self) -> str:              # repeated
        return f"{self.name} logged in"
```

If the login rule changes, you must remember to change it in every class. Miss one, and you have a bug.

**Inheritance** fixes this. It lets a new class **reuse** everything from an existing class and add or change only what's different.

- The existing class is the **parent** (also called **base class** or **superclass**).
- The new class is the **child** (also called **derived class** or **subclass**).

!!! example "Real-life analogy: roles in an app"
    Think of any app you use. Every account is a user: it has a name and it can log in. A seller or an admin is still a user, and can do everything a user can, plus a few extra things. Nobody rebuilds login for the admin. The admin role starts from "user" and adds to it. That is what a child class does with its parent.

With inheritance, the shared parts live in **one** parent class:

```python
class User:
    def __init__(self, name: str, email: str) -> None:
        self.name = name
        self.email = email

    def login(self) -> str:
        return f"{self.name} logged in"

class Student(User):        # Student inherits from User
    pass

class Trainer(User):
    pass

s = Student("Asha", "asha@ksr.com")
t = Trainer("Kiran", "kiran@ksr.com")

print(s.login())
print(t.login())
print(isinstance(s, Student), isinstance(s, User), isinstance(s, Trainer))
print(issubclass(Trainer, User))
```

```{ .text .output }
Asha logged in
Kiran logged in
True True False
True
```

- `class Student(User):` means "**Student is a User**". The parent goes in the brackets.
- `Student` has no code of its own, yet `s.login()` works. It was inherited.
- `isinstance(s, User)` is `True`: a student object counts as a `User` too.

### Change it once, and every child changes

Now the login rule changes. Edit **only** `User.login()`:

```python
class User:
    def __init__(self, name: str, email: str) -> None:
        self.name = name
        self.email = email

    def login(self) -> str:
        return f"{self.name} logged in with {self.email}"     # the only line that changed

class Student(User):
    pass

class Trainer(User):
    pass

print(Student("Asha", "asha@ksr.com").login())
print(Trainer("Kiran", "kiran@ksr.com").login())
```

```{ .text .output }
Asha logged in with asha@ksr.com
Kiran logged in with kiran@ksr.com
```

One edit, and both children pick it up. This is the reason inheritance exists.

### A child can add its own methods

A child isn't limited to what it inherits. Give `Trainer` something only trainers can do:

```python
class User:
    def __init__(self, name: str, email: str) -> None:
        self.name = name
        self.email = email

    def login(self) -> str:
        return f"{self.name} logged in"

class Student(User):
    pass

class Trainer(User):
    def assign_homework(self, topic: str) -> str:
        return f"{self.name} assigned homework on {topic}"

t = Trainer("Kiran", "kiran@ksr.com")
print(t.login())                           # inherited
print(t.assign_homework("inheritance"))    # Trainer's own

s = Student("Asha", "asha@ksr.com")
print(s.assign_homework("inheritance"))
```

```{ .text .output }
Kiran logged in
Kiran assigned homework on inheritance
AttributeError: 'Student' object has no attribute 'assign_homework'
```

Inheritance flows **one way**, from parent to child. A `Trainer` gets everything from `User`, but `User` and `Student` get nothing from `Trainer`.

Inheritance models **"is-a"** relationships: a `Student` *is a* `User`, a `Car` *is a* `Vehicle`, a `SavingsAccount` *is a* `BankAccount`. If "is a" sounds wrong when you say it aloud, inheritance is probably the wrong tool.

```mermaid
flowchart TD
  U["User<br/>name, email<br/>login()"] --> S["Student<br/>+ course, marks"]
  U --> T["Trainer<br/>+ subjects"]
  U --> A["Admin<br/>+ delete_user()"]
```

!!! question "Your turn (2 minutes)"
    1. Add a third child, `Admin(User)`, with a method `delete_user(name)` that returns `"<admin name> deleted <name>"`.
    2. Create an admin and call `login()` and `delete_user("Asha")`.
    3. Predict, then check: what do `isinstance(admin, User)` and `isinstance(admin, Trainer)` print?

## Extending `__init__` with `super()`

Child classes usually need extra attributes. A student has a course; a plain user doesn't. The obvious first attempt is to give `Student` its own `__init__`. Type this and run it before you read on:

```python
class User:
    def __init__(self, name: str, email: str) -> None:
        self.name = name
        self.email = email

class Student(User):
    def __init__(self, name: str, email: str, course: str) -> None:
        self.course = course

s = Student("Asha", "asha@ksr.com", "Python")
print(s.course)
print(s.name)
```

```{ .text .output }
Python
AttributeError: 'Student' object has no attribute 'name'
```

The course is there, but the name is gone. When a child defines its own `__init__`, it **replaces** the parent's, so `User.__init__` never ran and nothing set `name` or `email`.

You could copy the two missing lines into `Student`, but that brings back the repetition you just removed. Instead, use `super()` to **call the parent's `__init__`**:

```python
class User:
    def __init__(self, name: str, email: str) -> None:
        self.name = name
        self.email = email

    def login(self) -> str:
        return f"{self.name} logged in"

class Student(User):
    def __init__(self, name: str, email: str, course: str) -> None:
        super().__init__(name, email)     # let the parent set name and email
        self.course = course              # then add the child's own data

    def enroll_message(self) -> str:
        return f"{self.name} is enrolled in {self.course}"

s = Student("Asha", "asha@ksr.com", "Full Stack Python")
print(s.login())              # inherited from User
print(s.enroll_message())     # Student's own
```

```{ .text .output }
Asha logged in
Asha is enrolled in Full Stack Python
```

What happens on `Student("Asha", "asha@ksr.com", "Full Stack Python")`:

```mermaid
flowchart LR
  A["Student(...) is called"] --> B["Student.__init__ runs"]
  B --> C["super().__init__(name, email)"]
  C --> D["User.__init__ sets<br/>self.name, self.email"]
  D --> E["back in Student.__init__:<br/>self.course is set"]
```

`self` is the **same object** the whole way through. The parent fills in its part, then the child adds its own.

!!! mistake "Common Mistake: forgetting `super().__init__()`"
    If a child object is missing an attribute that the parent sets, check the child's `__init__` first. The usual cause is a missing `super().__init__(...)` call. Make it the first line of the child's `__init__`.

!!! tip "Can a child use the parent's `_protected` and `__private` attributes?"
    In the last lesson you met `_name` (internal by convention) and `__name` (name-mangled). They behave differently in a child class:

    ```python
    class User:
        def __init__(self, name: str) -> None:
            self._name = name            # single underscore
            self.__pin = 1234            # double underscore

    class Student(User):
        def show(self) -> str:
            return f"{self._name} {self.__pin}"

    print(Student("Asha").show())
    ```

    ```{ .text .output }
    AttributeError: 'Student' object has no attribute '_Student__pin'
    ```

    `self._name` works in the child. `self.__pin` doesn't, because Python renamed it to `_User__pin` inside `User`, and inside `Student` it looks for `_Student__pin`. So use a **single underscore** for attributes that child classes are meant to use.

!!! question "Your turn (3 minutes)"
    1. Write `Trainer(User)` with one extra attribute, `subjects` (a list of strings), using `super().__init__()`.
    2. Add a method `subject_count()` that returns how many subjects the trainer teaches.
    3. Break it on purpose: change the call to `super().__init__(name)`. Read the error message. Which class's `__init__` is complaining?

## Method Overriding

A child can **override** a parent method by defining a method with the **same name**. The child's version is used for child objects.

```python
class User:
    def __init__(self, name: str) -> None:
        self.name = name

    def dashboard(self) -> str:
        return f"Welcome {self.name}"

class Student(User):
    def dashboard(self) -> str:           # replaces the parent's version
        return f"Welcome {self.name}: your courses and assignments"

class Admin(User):
    def dashboard(self) -> str:           # extends the parent's version
        base = super().dashboard()
        return base + " | Admin panel: users, payments, reports"

print(User("Guest").dashboard())
print(Student("Asha").dashboard())
print(Admin("Ravi").dashboard())
```

```{ .text .output }
Welcome Guest
Welcome Asha: your courses and assignments
Welcome Ravi | Admin panel: users, payments, reports
```

Overriding gives you two choices:

| Choice | How | Example above |
|--------|-----|---------------|
| **Replace** the parent's behaviour | Define the method and don't call `super()` | `Student.dashboard()` |
| **Extend** the parent's behaviour | Call `super().method()` and add to the result | `Admin.dashboard()` |

When you call `obj.dashboard()`, Python looks for `dashboard` on the object's own class first. If it isn't there, it looks in the parent, then the parent's parent, and so on.

### Class attributes can be overridden too

The same lookup applies to class attributes. A child can give a class attribute a different value:

```python
class User:
    role = "user"

    def __init__(self, name: str) -> None:
        self.name = name

    def badge(self) -> str:
        return f"{self.name} [{self.role}]"

class Admin(User):
    role = "admin"

print(User("Guest").badge())
print(Admin("Ravi").badge())
```

```{ .text .output }
Guest [user]
Ravi [admin]
```

`badge()` is written once, in `User`, but `self.role` finds `Admin.role` first for an admin object. Write `self.role`, not `User.role`. Naming the class directly would ignore the child's value.

!!! realworld "In Real Projects"
    Almost every app has this shape. A food-delivery app has one `User` class, and `Customer`, `DeliveryPartner` and `RestaurantOwner` extend it. Login and profile code is written once, in `User`. Each child overrides only what is different for that role, such as its home screen.

    You will meet the same idea again in the FastAPI and Django modules. Those frameworks give you ready-made parent classes, and you override one or two methods to make them your own.

!!! question "Your turn (2 minutes)"
    In the `dashboard` example, rename `Student`'s method to `dashbord` (a typo) and run the program again. There is no error. What does `Student("Asha").dashboard()` print now, and why? This is why a misspelled override is hard to spot.

??? question "Checkpoint A: predict the output before you expand this"
    ```python
    class Animal:
        def speak(self) -> str:
            return "..."

        def intro(self) -> str:
            return f"I say {self.speak()}"

    class Dog(Animal):
        def speak(self) -> str:
            return "Woof"

    print(Animal().intro())
    print(Dog().intro())
    ```

    **Answer:**

    ```{ .text .output }
    I say ...
    I say Woof
    ```

    `Dog` doesn't define `intro()`, so the parent's version runs. But inside it, `self` is a `Dog`, so `self.speak()` finds `Dog.speak()` first. A parent method can call a method that the child has overridden. Remember this: it's the heart of polymorphism in the next lesson.

!!! info "End of Part A"
    You can now build a child class, extend its `__init__` and override methods. This is a good place to pause in class.

## Types of Inheritance

Inheritance comes in a few shapes. You have already built two of them. Before you read the table, look back at Part A and decide which.

| Type | Shape | Example |
|------|-------|---------|
| **Single** | One parent → one child | `Student(User)` |
| **Hierarchical** | One parent → many children | `User → Student, Trainer, Admin` |
| **Multilevel** | Grandparent → parent → child | `User → Employee → Manager` |
| **Multiple** | Many parents → one child | `TeachingAssistant(Student, Trainer)` |
| **Hybrid** | A mix of the above | `User → Student, Trainer → TeachingAssistant` |

Single and hierarchical are the two from Part A. Here are the others.

### Multilevel

```python
class User:
    def __init__(self, name: str) -> None:
        self.name = name

    def describe(self) -> str:
        return self.name

class Employee(User):
    def __init__(self, name: str, salary: int) -> None:
        super().__init__(name)
        self.salary = salary

    def describe(self) -> str:
        return super().describe() + f", earns ₹{self.salary}"

class Manager(Employee):
    def __init__(self, name: str, salary: int, team: list[str]) -> None:
        super().__init__(name, salary)
        self.team = team

    def describe(self) -> str:
        return super().describe() + f", leads {len(self.team)} people"

m = Manager("Meena", 120000, ["Asha", "Ravi"])
print(m.describe())
print(isinstance(m, Employee), isinstance(m, User))
```

```{ .text .output }
Meena, earns ₹120000, leads 2 people
True True
```

- Each level calls `super().__init__()` with what **its own parent** needs. `Manager` passes `name` and `salary` to `Employee`, and `Employee` passes `name` to `User`.
- `describe()` works the same way. Each level asks the level above for its text and adds one piece.
- A `Manager` is an `Employee` and also a `User`. "Is-a" holds all the way up the chain.

### Multiple

A teaching assistant is a student who also helps to teach. A `TeachingAssistant` *is a* `Student` and *is a* `Trainer`, so it has two parents:

```python
class User:
    def __init__(self, name: str) -> None:
        self.name = name

class Student(User):
    def submit(self, task: str) -> str:
        return f"{self.name} submitted {task}"

class Trainer(User):
    def grade(self, task: str) -> str:
        return f"{self.name} graded {task}"

class TeachingAssistant(Student, Trainer):
    pass

ta = TeachingAssistant("Divya")
print(ta.submit("project 1"))     # from Student
print(ta.grade("quiz 2"))         # from Trainer
print(isinstance(ta, Student), isinstance(ta, Trainer), isinstance(ta, User))
```

```{ .text .output }
Divya submitted project 1
Divya graded quiz 2
True True True
```

A `TeachingAssistant` gets the methods of both parents. Draw the classes and you get a diamond:

```mermaid
flowchart TD
  U["User"] --> S["Student"]
  U --> T["Trainer"]
  S --> TA["TeachingAssistant"]
  T --> TA
```

This design is also **hybrid**: hierarchical at the top (one `User`, two children) and multiple at the bottom (two parents, one child).

!!! question "Your turn (2 minutes)"
    Without scrolling up, name the type of inheritance in each line: `Car(Vehicle)`; `Vehicle → Car → ElectricCar`; `Vehicle → Car, Bike, Truck`; `FlyingCar(Car, Plane)`. Then draw the class diagram for the last one.

Multiple inheritance is simple while the parents have different method names. The interesting question is what happens when they don't.

## The Method Resolution Order (MRO)

Suppose `User`, `Student` and `Trainer` all define `dashboard()`. Which one does a teaching assistant get? Predict before you run it.

```python
class User:
    def __init__(self, name: str) -> None:
        self.name = name

    def dashboard(self) -> str:
        return "User dashboard"

class Student(User):
    def dashboard(self) -> str:
        return "Student dashboard: courses and assignments"

class Trainer(User):
    def dashboard(self) -> str:
        return "Trainer dashboard: batches and grading"

class TeachingAssistant(Student, Trainer):
    pass

ta = TeachingAssistant("Divya")
print(ta.dashboard())
print([cls.__name__ for cls in TeachingAssistant.__mro__])
```

```{ .text .output }
Student dashboard: courses and assignments
['TeachingAssistant', 'Student', 'Trainer', 'User', 'object']
```

Python searches classes in a fixed order called the **Method Resolution Order (MRO)**. The first match wins. The order follows three rules:

1. The class itself comes first.
2. Then its parents, **from left to right** as written in the brackets.
3. A shared parent comes **after all of its children**.

- `TeachingAssistant(Student, Trainer)` lists `Student` first, so `Student.dashboard()` wins.
- `User` is the parent of both `Student` and `Trainer`, so it waits until both have been checked. It appears **once**, not twice.
- `ClassName.__mro__` shows the exact order. Every class ends at `object`, the parent of all classes in Python.

The diamond shape raises two questions: which path does a method call take, and does the shared parent run twice? This is called the **diamond problem**. The MRO is Python's answer: one fixed order, with every class in it exactly once.

!!! question "Your turn (2 minutes)"
    Change the class line to `class TeachingAssistant(Trainer, Student):`. Predict the new output of both `print` lines, then run it. Which of the three rules changed the result?

!!! tip "Class activity: act out the MRO"
    Four people stand as `TeachingAssistant`, `Student`, `Trainer` and `User`, in MRO order. A fifth person "calls" a method by handing a note to `TeachingAssistant`. Each class either answers ("I have it") or passes the note to the next person. Try it with `dashboard()`, then with `login()`, which only `User` has.

??? note "Going deeper: what `super()` really means (optional)"
    Let every class in the diamond extend `describe()` with `super()`:

    ```python
    class User:
        def describe(self) -> str:
            return "User"

    class Student(User):
        def describe(self) -> str:
            return "Student > " + super().describe()

    class Trainer(User):
        def describe(self) -> str:
            return "Trainer > " + super().describe()

    class TeachingAssistant(Student, Trainer):
        def describe(self) -> str:
            return "TeachingAssistant > " + super().describe()

    print(TeachingAssistant().describe())
    ```

    ```{ .text .output }
    TeachingAssistant > Student > Trainer > User
    ```

    Two things to notice. `User.describe()` runs only **once**, even though two parents inherit from it. And `super()` inside `Student` calls `Trainer`, which is not `Student`'s parent. `super()` really means "the **next class in the MRO**", not "my parent". For single inheritance the two are the same, which is why you could think of it as "the parent" until now.

!!! mistake "Common Mistake: expecting both parents' `__init__` to run"
    ```python
    class Student:
        def __init__(self) -> None:
            self.course = "Python"

    class Trainer:
        def __init__(self) -> None:
            self.subjects = ["SQL"]

    class TeachingAssistant(Student, Trainer):
        pass

    ta = TeachingAssistant()
    print(ta.course)
    print(ta.subjects)
    ```

    ```{ .text .output }
    Python
    AttributeError: 'TeachingAssistant' object has no attribute 'subjects'
    ```

    `__init__` is looked up like any other method: the first one in the MRO wins, so only `Student.__init__` runs. Making every parent's `__init__` run takes careful use of `super()` in each class. As a beginner, keep `__init__` in one parent only, as the examples above do with `User`.

!!! tip "Use multiple inheritance sparingly"
    It's powerful but can get confusing. In practice it's mostly used for small helper classes called **mixins**. A mixin adds **one ability**, has no `__init__`, and is not meant to be used on its own:

    ```python
    class User:
        def __init__(self, name: str) -> None:
            self.name = name

    class CanPrintBadge:                      # a mixin: one ability, no __init__
        def badge(self) -> str:
            return f"*** {self.name} ***"

    class Student(User, CanPrintBadge):
        pass

    print(Student("Asha").badge())
    ```

    ```{ .text .output }
    *** Asha ***
    ```

    `User` is the real parent: a `Student` **is a** `User`. The mixin reads as "can do": a `Student` **can** print a badge. Exercise 6 below (`Logger` and `Saver`) uses the same idea.

??? question "Checkpoint B: predict the output before you expand this"
    ```python
    class A:
        def hello(self) -> str:
            return "A"

    class B(A):
        pass

    class C(A):
        def hello(self) -> str:
            return "C"

    class D(B, C):
        pass

    print(D().hello())
    print([cls.__name__ for cls in D.__mro__])
    ```

    **Answer:**

    ```{ .text .output }
    C
    ['D', 'B', 'C', 'A', 'object']
    ```

    Many people expect `A`, reasoning "D → B → B's parent A". But rule 3 says a shared parent comes **after all of its children**: D, then B (no `hello`), then C (found). When in doubt, print `__mro__`.

## Common Mistakes

| Mistake | Error / Result | Fix |
|---------|----------------|-----|
| Child `__init__` without `super().__init__()` | `AttributeError` for parent attributes | Call `super().__init__(...)` |
| Wrong arguments to `super().__init__()` | `TypeError: ... missing 1 required positional argument` | Match the **parent's** parameters |
| Passing `self` to `super().__init__(self, name)` | `TypeError: ... takes 2 positional arguments but 3 were given` | Leave `self` out; Python passes it |
| Overriding with a typo (`dashbord`) | Parent method still runs | Use the exact same name |
| `super.__init__()` (missing `()` after `super`) | `TypeError: descriptor '__init__' of 'super' object needs an argument` | `super().__init__()` |
| Forgetting `return` when extending: `super().dashboard()` alone | Method returns `None` | `return super().dashboard() + ...` |
| Using `self.__attr` from the parent inside a child | `AttributeError: ... no attribute '_Child__attr'` | Use a single underscore for attributes children need |
| Naming the class for a class attribute (`Parent.LIMIT`) | A child's own `LIMIT` is ignored | Use `self.LIMIT` |
| Two parents that each have an `__init__` | Only the first parent's `__init__` runs | Keep `__init__` in one parent; use mixins without `__init__` |
| Inheriting only to reuse one method | Awkward "is-a" that isn't true | Use composition (see [Abstraction & Composition](05-abstraction-and-composition.md)) |

## Practice Exercises

**Easy**

1. Create a parent class `Vehicle` with `brand` and `wheels`, and a method `info()`. Create `Car` and `Bike` child classes and print their info.
2. Add a `fuel_type` attribute to `Car` using `super().__init__()`.
3. Override `info()` in `Bike` so it extends the parent's text with `" (Two-wheeler)"`.

**Medium**

4. Build a multilevel chain `Person → Employee → Developer`, where each level adds one attribute, and print all attributes of a `Developer`.
5. Using the `BankAccount` from the last lesson as the parent, create `SavingsAccount` with a `MIN_BALANCE = 1000` class attribute. Override `withdraw()` so it raises `ValueError` if the withdrawal would take the balance below the minimum, and otherwise lets the parent do the work.
6. Create two classes `Logger` (method `log(message)` that prints `[LOG] message`) and `Saver` (method `save()` that returns `"Saved"`). Create `Document(Logger, Saver)` with a method `publish()` that uses both. Print `Document.__mro__` as a list of names.

**Challenge**

7. Model salaries: `Employee` has `name` and `base_salary` and a method `annual_pay()` returning 12 × base. `Manager` adds `bonus` and extends `annual_pay()` with `super()`. `Director` inherits from `Manager`, adds `stock_value` and extends it again. Add `__str__` once, in `Employee`, that prints the class name, the person's name and the annual pay, and check that it works for all three without being overridden.

**Debug and refactor** (good in pairs)

8. This program has **three** bugs. Find and fix them without changing the last three lines. Expected output: `Ravi (ravi@ksr.com)`, then `Ravi (ravi@ksr.com) teaches Python`, then `Python`.

    ```python
    class Person:
        def __init__(self, name: str, email: str) -> None:
            self.name = name
            self.email = email

        def describe(self) -> str:
            return f"{self.name} ({self.email})"

    class Trainer(Person):
        def __init__(self, name: str, email: str, subject: str) -> None:
            self.subject = subject

        def descibe(self) -> str:
            super().describe() + f" teaches {self.subject}"

    t = Trainer("Ravi", "ravi@ksr.com", "Python")
    print(Person("Ravi", "ravi@ksr.com").describe())
    print(t.describe())
    print(t.subject)
    ```

9. These two classes repeat each other. Refactor them so the shared code lives in one parent class, `Notification`, and each child keeps only what is different. The output must stay the same.

    ```python
    class EmailNotification:
        def __init__(self, to: str, message: str) -> None:
            self.to = to
            self.message = message

        def preview(self) -> str:
            return f"To {self.to}: {self.message[:20]}"

        def send(self) -> str:
            return f"Emailing {self.to}: {self.message}"

    class SmsNotification:
        def __init__(self, to: str, message: str) -> None:
            self.to = to
            self.message = message

        def preview(self) -> str:
            return f"To {self.to}: {self.message[:20]}"

        def send(self) -> str:
            return f"Texting {self.to}: {self.message}"

    for n in [EmailNotification("asha@ksr.com", "Class starts at 9"),
              SmsNotification("98765 43210", "Class starts at 9")]:
        print(n.preview())
        print(n.send())
    ```

??? success "Solution 1, 2 and 3: Vehicle"

    ```python
    class Vehicle:
        def __init__(self, brand: str, wheels: int) -> None:
            self.brand = brand
            self.wheels = wheels

        def info(self) -> str:
            return f"{self.brand} with {self.wheels} wheels"

    class Car(Vehicle):
        def __init__(self, brand: str, fuel_type: str) -> None:
            super().__init__(brand, 4)
            self.fuel_type = fuel_type

    class Bike(Vehicle):
        def __init__(self, brand: str) -> None:
            super().__init__(brand, 2)

        def info(self) -> str:
            return super().info() + " (Two-wheeler)"

    car = Car("Tata", "EV")
    print(car.info(), "|", car.fuel_type)       # Tata with 4 wheels | EV
    print(Bike("Royal Enfield").info())         # Royal Enfield with 2 wheels (Two-wheeler)
    ```

??? success "Solution 4: Person → Employee → Developer"

    ```python
    class Person:
        def __init__(self, name: str) -> None:
            self.name = name

    class Employee(Person):
        def __init__(self, name: str, emp_id: str) -> None:
            super().__init__(name)
            self.emp_id = emp_id

    class Developer(Employee):
        def __init__(self, name: str, emp_id: str, language: str) -> None:
            super().__init__(name, emp_id)
            self.language = language

    d = Developer("Ravi", "E102", "Python")
    print(vars(d))      # {'name': 'Ravi', 'emp_id': 'E102', 'language': 'Python'}
    ```

    `vars(obj)` returns an object's instance attributes as a dictionary. It's handy for a quick look.

??? success "Solution 5: SavingsAccount"

    ```python
    class BankAccount:
        def __init__(self, owner: str, balance: float = 0) -> None:
            self.owner = owner
            self._balance = balance

        @property
        def balance(self) -> float:
            return self._balance

        def withdraw(self, amount: float) -> None:
            if amount <= 0:
                raise ValueError("Withdrawal must be positive")
            if amount > self._balance:
                raise ValueError("Insufficient balance")
            self._balance -= amount

    class SavingsAccount(BankAccount):
        MIN_BALANCE = 1000

        def withdraw(self, amount: float) -> None:
            if self.balance - amount < self.MIN_BALANCE:
                raise ValueError(f"Balance cannot go below ₹{self.MIN_BALANCE}")
            super().withdraw(amount)        # the parent does the rest

    acc = SavingsAccount("Asha", 5000)
    acc.withdraw(3000)
    print(acc.balance)                      # 2000
    acc.withdraw(1500)                      # ValueError: Balance cannot go below ₹1000
    ```

    `self.MIN_BALANCE`, not `SavingsAccount.MIN_BALANCE`: a child such as `StudentAccount(SavingsAccount)` can then set its own `MIN_BALANCE = 0` and reuse `withdraw()` unchanged.

??? success "Solution 6: Logger and Saver"

    ```python
    class Logger:
        def log(self, message: str) -> None:
            print(f"[LOG] {message}")

    class Saver:
        def save(self) -> str:
            return "Saved"

    class Document(Logger, Saver):
        def publish(self) -> None:
            self.log("Publishing document")
            print(self.save())

    Document().publish()
    # [LOG] Publishing document
    # Saved
    print([cls.__name__ for cls in Document.__mro__])
    # ['Document', 'Logger', 'Saver', 'object']
    ```

??? success "Solution 7: Employee → Manager → Director"

    ```python
    class Employee:
        def __init__(self, name: str, base_salary: int) -> None:
            self.name = name
            self.base_salary = base_salary

        def annual_pay(self) -> int:
            return self.base_salary * 12

        def __str__(self) -> str:
            return f"{type(self).__name__} {self.name}: ₹{self.annual_pay():,}"

    class Manager(Employee):
        def __init__(self, name: str, base_salary: int, bonus: int) -> None:
            super().__init__(name, base_salary)
            self.bonus = bonus

        def annual_pay(self) -> int:
            return super().annual_pay() + self.bonus

    class Director(Manager):
        def __init__(self, name: str, base_salary: int, bonus: int, stock_value: int) -> None:
            super().__init__(name, base_salary, bonus)
            self.stock_value = stock_value

        def annual_pay(self) -> int:
            return super().annual_pay() + self.stock_value

    for person in [Employee("Asha", 50000), Manager("Ravi", 90000, 150000),
                   Director("Meena", 200000, 500000, 1000000)]:
        print(person)
    # Employee Asha: ₹600,000
    # Manager Ravi: ₹1,230,000
    # Director Meena: ₹3,900,000
    ```

    `__str__` is written once in `Employee`, but `self.annual_pay()` runs the version that belongs to each object's own class. `type(self).__name__` gives the name of that class.

??? success "Solution 8: three bugs"

    ```python
    class Person:
        def __init__(self, name: str, email: str) -> None:
            self.name = name
            self.email = email

        def describe(self) -> str:
            return f"{self.name} ({self.email})"

    class Trainer(Person):
        def __init__(self, name: str, email: str, subject: str) -> None:
            super().__init__(name, email)       # bug 1: the parent's __init__ never ran
            self.subject = subject

        def describe(self) -> str:              # bug 2: the name was misspelled as descibe
            return super().describe() + f" teaches {self.subject}"   # bug 3: missing return

    t = Trainer("Ravi", "ravi@ksr.com", "Python")
    print(Person("Ravi", "ravi@ksr.com").describe())
    print(t.describe())
    print(t.subject)
    # Ravi (ravi@ksr.com)
    # Ravi (ravi@ksr.com) teaches Python
    # Python
    ```

    Only bug 1 gives an error message. Bugs 2 and 3 are silent: the program runs and prints the wrong thing. Fix them in the order Python shows them to you, and run the program after each fix.

??? success "Solution 9: Notification"

    ```python
    class Notification:
        def __init__(self, to: str, message: str) -> None:
            self.to = to
            self.message = message

        def preview(self) -> str:
            return f"To {self.to}: {self.message[:20]}"

    class EmailNotification(Notification):
        def send(self) -> str:
            return f"Emailing {self.to}: {self.message}"

    class SmsNotification(Notification):
        def send(self) -> str:
            return f"Texting {self.to}: {self.message}"

    for n in [EmailNotification("asha@ksr.com", "Class starts at 9"),
              SmsNotification("98765 43210", "Class starts at 9")]:
        print(n.preview())
        print(n.send())
    # To asha@ksr.com: Class starts at 9
    # Emailing asha@ksr.com: Class starts at 9
    # To 98765 43210: Class starts at 9
    # Texting 98765 43210: Class starts at 9
    ```

    The children need no `__init__` at all, because they add no attributes. Only `send()` differs, so only `send()` stays in each child.

!!! note "Mini Assignment"
    Extend your class-based `student_manager`: create a base `Person` class (name, email, a `describe()` method) and two children, `Student` (adds roll number and marks) and `Trainer` (adds subjects). Both children must call `super().__init__()` and override `describe()` by extending the parent's text. You'll use them in the next two lessons, and group them into a `Batch` in [Abstraction & Composition](05-abstraction-and-composition.md).

## Interview Questions

!!! interview "1. What is inheritance and why is it useful?"
    A mechanism by which a child class acquires the attributes and methods of a parent class. It promotes code reuse, models "is-a" relationships and lets you extend or customise behaviour without modifying the parent.

!!! interview "2. What does `super()` do?"
    It returns a proxy to the next class in the MRO (the parent, in single inheritance), so you can call parent methods: most commonly `super().__init__(...)` to reuse the parent's initialisation, or `super().method()` to extend an overridden method.

!!! interview "3. What is method overriding? Does Python support method overloading?"
    Overriding means a child redefines a parent method with the same name. Python doesn't support classic overloading (several methods with the same name but different parameters); the last definition wins. The same effect is achieved with default arguments, `*args` and `**kwargs`.

!!! interview "4. What types of inheritance does Python support?"
    Single (one parent, one child), multilevel (a chain), hierarchical (one parent, many children), multiple (many parents, one child) and hybrid (a combination).

!!! interview "5. What is MRO?"
    The Method Resolution Order: the order in which Python searches classes for a method or attribute when there is inheritance, especially multiple inheritance. The order is: the class itself, then its parents left to right, with a shared parent after all of its children. The algorithm that produces this order is called C3 linearisation (knowing the name is enough). It can be inspected with `ClassName.__mro__` or `ClassName.mro()`.

!!! interview "6. What is the diamond problem and how does Python handle it?"
    When a class inherits from two classes that share a common ancestor, it's unclear which path a method call should take and whether the ancestor runs twice. Python's MRO puts every class in one fixed order with each class appearing once, and `super()` follows that order, so the shared ancestor's method runs exactly once.

!!! interview "Scenario: a child class object raises `AttributeError: 'Manager' object has no attribute 'salary'`, but `salary` is set in the parent. Why?"
    The child defines its own `__init__` and doesn't call `super().__init__(...)`, so the parent's initialisation, which sets `salary`, never runs. Add the `super()` call with the correct arguments.

## Summary

| Concept | Remember |
|---------|----------|
| Inheritance | `class Child(Parent):` reuses and extends; models "is-a" |
| `isinstance()` / `issubclass()` | Check an object's / a class's family |
| `super().__init__(...)` | Run the parent's setup before adding your own |
| Overriding | Same method name in the child; replace, or extend with `super().method()` |
| Types | Single, multilevel, hierarchical, multiple, hybrid |
| Class attributes | Inherited and overridable; read them with `self.NAME` |
| `_name` / `__name` in a child | Single underscore is usable in children; double underscore is not |
| MRO | Class first, then parents left to right, a shared parent after all its children; inspect with `__mro__` |
| `super()` | Really "the next class in the MRO" |
| Mixins | The main sensible use of multiple inheritance |

**Next lesson:** [Polymorphism](04-polymorphism.md), one method name with many behaviours.
