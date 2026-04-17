# Python Complete Guide — Beginner to Advanced

> Python is the language behind AI systems, web backends, automation scripts, and data science.
> This guide starts from zero and builds up step by step — no prior experience needed.

---

## Table of Contents

### 🟢 Beginner
1. [What is Python?](#1-what-is-python)
2. [Your First Program](#2-your-first-program)
3. [Variables & Data Types](#3-variables--data-types)
4. [Getting Input from User](#4-getting-input-from-user)
5. [Operators](#5-operators)
6. [Making Decisions (if/elif/else)](#6-making-decisions-ifelifelse)
7. [Loops](#7-loops)
8. [Functions](#8-functions)
9. [Lists](#9-lists)
10. [Strings](#10-strings)

### 🟡 Intermediate
11. [Dictionaries, Sets & Tuples](#11-dictionaries-sets--tuples)
12. [Object-Oriented Programming](#12-object-oriented-programming-oop)
13. [Inheritance & Polymorphism](#13-inheritance--polymorphism)
14. [Modules & Packages](#14-modules--packages)
15. [Exception Handling](#15-exception-handling)
16. [File Input & Output](#16-file-input--output)

### 🔴 Advanced
17. [List Comprehensions & Generators](#17-list-comprehensions--generators)
18. [Decorators & Closures](#18-decorators--closures)
19. [Multithreading & Async](#19-multithreading--async)
20. [Virtual Environments & pip](#20-virtual-environments--pip)
21. [Modern Python (3.10+)](#21-modern-python-310)
22. [Best Practices & Common Mistakes](#22-best-practices--common-mistakes)
23. [Quick Reference Cheat Sheet](#23-quick-reference-cheat-sheet)

### 🟣 Bonus Projects
24. [Terminal-Based Games with Python](#24-terminal-based-games-with-python)
25. [UI with Python](#25-ui-with-python)
26. [Animations with Python](#26-animations-with-python)

---

# 🟢 BEGINNER

---

## 1. What is Python?

**In simple words:** Python is a programming language designed to be readable and simple. You write less code to do more. It runs on Windows, Mac, Linux, Android (Termux), Raspberry Pi — everywhere.

**Famous things built with Python:**
- ChatGPT / GPT models (training pipeline)
- Instagram backend
- YouTube (original backend)
- NASA scripts & automation
- Discord bots
- AI/ML research (TensorFlow, PyTorch)

**Python vs other languages:**

| Language | Speed | Where it runs | Famous for |
|----------|-------|---------------|------------|
| Python | Slow (but fast to write) | Everywhere | AI, scripting, automation, data |
| Java | Medium-Fast | Everywhere (JVM) | Android, enterprise, Minecraft |
| C++ | Fastest | Native OS | Games, OS, performance |
| JavaScript | Medium | Browser + Node.js | Web |
| Rust | Fastest | Native OS | Systems, safety |

**How Python works:**
```
You write code       Interpreter runs it directly
  (main.py)    →     line by line at runtime
                          (python3)
No compile step needed — just run it directly.
```

**Python versions timeline:**

| Version | Year | Key Features |
|---------|------|--------------|
| Python 3.6 | 2016 | f-strings, type hints |
| Python 3.8 | 2019 | Walrus operator `:=`, positional-only params |
| Python 3.10 | 2021 | Match/case (switch), better error messages |
| Python 3.12 | 2023 | LTS-like stability, faster, f-string improvements |

**Install Python:**
```bash
# Download from https://python.org (free, official)

# On Termux (Android):
pkg install python

# Check if installed:
python3 --version
pip3 --version
```

---

## 2. Your First Program

**In Python, there are no classes required — just write and run.**

```python
# File: hello.py

print("Hello, World!")          # print with newline
print("No newline here", end="") # print without newline
print()                          # blank line
```

**Run it:**
```bash
python3 hello.py
```

**Printing different things:**
```python
print("Text")
print(42)
print(3.14)
print(True)
print("Sum:", 3 + 4)       # Sum: 7
print(f"3 + 4 = {3 + 4}")  # f-string: 3 + 4 = 7
```

**Formatted printing (f-strings — most modern way):**
```python
name = "Alice"
age = 25
print(f"Name: {name}, Age: {age}")
# Name: Alice, Age: 25

pi = 3.14159
print(f"Pi is {pi:.2f}")   # Pi is 3.14  (2 decimal places)
print(f"{'center':^20}")   # center-aligned in 20 chars
print(f"{42:05d}")         # 00042 (zero-padded)
```

**Comments:**
```python
# Single line comment

"""
Multi-line string
often used as a comment block
or docstring
"""

def my_function():
    """This is a docstring — explains what the function does."""
    pass
```

---

## 3. Variables & Data Types

**Python figures out the type automatically — no need to declare it.**

### Core Types

```python
# Integer
x = 42
big = 999_999_999   # underscores for readability (Python 3.6+)

# Float
pi = 3.14159
price = 9.99

# String
name = "Alice"
path = 'C:\\Users\\Alice'
multiline = """Line 1
Line 2"""

# Boolean
is_active = True
has_error = False

# None (like null in other languages)
result = None
```

### Type checking & conversion
```python
x = 42
print(type(x))       # <class 'int'>
print(type("hello")) # <class 'str'>

# Convert types
int("42")            # → 42
float("3.14")        # → 3.14
str(100)             # → "100"
bool(0)              # → False
bool(1)              # → True
list("abc")          # → ['a', 'b', 'c']
```

### Variable naming conventions
```python
# Python convention: snake_case for variables and functions
player_score = 0
first_name = "Alice"
is_game_over = False

# Constants: ALL_CAPS (Python won't stop you changing it — just convention)
MAX_LIVES = 3
PI = 3.14159

# Private (single underscore = convention only)
_internal = "don't use this from outside"

# Name mangling (double underscore)
__private = "truly internal"
```

### Multiple assignment
```python
a = b = c = 0        # all three = 0
x, y, z = 1, 2, 3   # unpack
a, b = b, a          # swap — no temp variable needed!
first, *rest = [1, 2, 3, 4, 5]  # first=1, rest=[2,3,4,5]
```

### Dynamic typing
```python
x = 42        # int
x = "hello"   # now it's a str — Python allows this
x = [1, 2]    # now it's a list

# Type hints (Python 3.5+) — optional but good practice
def greet(name: str) -> str:
    return f"Hello, {name}"

age: int = 25
```

---

## 4. Getting Input from User

```python
# input() always returns a string
name = input("Enter your name: ")
print(f"Hello, {name}!")

# Convert input to number
age_str = input("Enter your age: ")
age = int(age_str)           # or: age = int(input("Enter your age: "))

# Float input
price = float(input("Enter price: "))

# Safe input with validation
while True:
    try:
        age = int(input("Enter your age: "))
        break   # exit loop if conversion succeeded
    except ValueError:
        print("Please enter a valid number.")

# Multiple values on one line
x, y = input("Enter x y: ").split()
x, y = int(x), int(y)

# Or using map
x, y = map(int, input("Enter x y: ").split())
```

---

## 5. Operators

### Arithmetic
```python
10 + 3   # 13  (addition)
10 - 3   # 7   (subtraction)
10 * 3   # 30  (multiplication)
10 / 3   # 3.333...  (true division — always float)
10 // 3  # 3   (floor division — integer result)
10 % 3   # 1   (modulus / remainder)
10 ** 3  # 1000 (exponent / power)
```

### Comparison
```python
x == y   # equal
x != y   # not equal
x > y    # greater than
x < y    # less than
x >= y   # greater than or equal
x <= y   # less than or equal

# Python allows chaining!
1 < x < 10     # True if x is between 1 and 10
0 <= score <= 100
```

### Logical
```python
True and False  # False
True or False   # True
not True        # False

# Short-circuit evaluation
x = None
name = x or "default"   # name = "default" (x is falsy)
```

### Assignment shorthand
```python
x = 10
x += 5   # x = 15
x -= 3   # x = 12
x *= 2   # x = 24
x /= 4   # x = 6.0
x //= 2  # x = 3.0
x **= 3  # x = 27.0
x %= 5   # x = 2.0
```

### Identity & Membership
```python
x is None      # True if x is the None object
x is not None  # True if x is not None

"a" in "abc"      # True
5 in [1, 2, 5]    # True
"key" in my_dict  # True if key exists in dictionary
```

---

## 6. Making Decisions (if/elif/else)

```python
score = 85

if score >= 90:
    print("A grade")
elif score >= 80:
    print("B grade")
elif score >= 70:
    print("C grade")
else:
    print("Below C")
```

**Ternary (one-liner if):**
```python
# value_if_true if condition else value_if_false
grade = "Pass" if score >= 50 else "Fail"
status = "Adult" if age >= 18 else "Minor"
```

**Truthy and Falsy values:**
```python
# These are all Falsy in Python:
False, 0, 0.0, "", [], {}, set(), None

# Everything else is Truthy
if name:           # True if name is not empty string
    print(name)

if items:          # True if list is not empty
    print(items[0])
```

**Match/Case (Python 3.10+ — like switch):**
```python
command = "quit"

match command:
    case "quit":
        print("Quitting...")
    case "help":
        print("Showing help...")
    case "go north" | "go south":
        print("Moving...")
    case _:            # default
        print(f"Unknown command: {command}")
```

---

## 7. Loops

### for loop
```python
# Loop over a range of numbers
for i in range(5):          # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 6):       # 1, 2, 3, 4, 5
    print(i)

for i in range(0, 10, 2):   # 0, 2, 4, 6, 8
    print(i)

for i in range(10, 0, -1):  # 10, 9, 8, ... 1 (countdown)
    print(i)

# Loop over a list
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)

# Loop with index using enumerate
for i, fruit in enumerate(fruits):
    print(f"{i}: {fruit}")

# Loop over string
for char in "hello":
    print(char)
```

### while loop
```python
count = 0
while count < 5:
    print(count)
    count += 1

# Infinite loop with break
while True:
    command = input("Enter command: ")
    if command == "quit":
        break
    print(f"You entered: {command}")
```

### Loop control
```python
for i in range(10):
    if i == 3:
        continue   # skip this iteration
    if i == 7:
        break      # exit the loop
    print(i)

# for/else — else runs only if loop completed without break
for item in items:
    if item == target:
        print("Found!")
        break
else:
    print("Not found.")   # runs if no break occurred
```

### Nested loops
```python
for row in range(3):
    for col in range(3):
        print(f"({row},{col})", end=" ")
    print()  # newline after each row
```

---

## 8. Functions

```python
# Define a function
def greet(name):
    print(f"Hello, {name}!")

greet("Alice")   # Hello, Alice!

# Return a value
def add(a, b):
    return a + b

result = add(3, 4)   # 7

# Default parameters
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

greet("Alice")              # Hello, Alice!
greet("Bob", "Hi")          # Hi, Bob!
greet("Eve", greeting="Hey") # Hey, Eve!

# Multiple return values (returns a tuple)
def min_max(numbers):
    return min(numbers), max(numbers)

low, high = min_max([3, 1, 9, 2])  # low=1, high=9
```

### *args and **kwargs
```python
# *args — variable number of positional arguments
def sum_all(*args):
    return sum(args)

sum_all(1, 2, 3)       # 6
sum_all(10, 20, 30, 40) # 100

# **kwargs — variable number of keyword arguments
def describe(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

describe(name="Alice", age=25, city="Dhaka")
```

### Lambda (anonymous function)
```python
# lambda arguments: expression
square = lambda x: x ** 2
add = lambda a, b: a + b

square(5)   # 25
add(3, 4)   # 7

# Common use with sorted, filter, map
numbers = [5, 1, 8, 2, 9]
numbers.sort(key=lambda x: -x)  # sort descending
```

### Type hints
```python
def multiply(a: int, b: int) -> int:
    return a * b

def process(items: list[str]) -> dict[str, int]:
    return {item: len(item) for item in items}
```

---

## 9. Lists

```python
# Create a list
fruits = ["apple", "banana", "cherry"]
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", True, 3.14]
empty = []

# Access elements (0-indexed)
fruits[0]    # "apple"
fruits[-1]   # "cherry" (last element)
fruits[-2]   # "banana"

# Slicing [start:end:step]
numbers[1:4]    # [2, 3, 4]  (end is exclusive)
numbers[:3]     # [1, 2, 3]
numbers[2:]     # [3, 4, 5]
numbers[::2]    # [1, 3, 5]  (every 2nd)
numbers[::-1]   # [5, 4, 3, 2, 1]  (reversed)
```

### Modifying lists
```python
fruits.append("mango")           # add to end
fruits.insert(1, "grape")        # insert at index 1
fruits.extend(["kiwi", "pear"])  # add multiple

fruits.remove("banana")          # remove by value (first occurrence)
popped = fruits.pop()            # remove & return last
popped = fruits.pop(0)           # remove & return at index

fruits.sort()                    # sort in place
fruits.sort(reverse=True)        # sort descending
sorted_copy = sorted(fruits)     # returns new sorted list, original unchanged

fruits.reverse()                 # reverse in place
fruits.clear()                   # remove all elements
```

### List operations
```python
len(fruits)              # length
"apple" in fruits        # True/False
fruits.index("banana")   # find position
fruits.count("apple")    # count occurrences
fruits + ["mango"]       # concatenate (new list)
fruits * 3               # repeat: ["a","b","a","b","a","b"]
```

### Useful list functions
```python
sum([1, 2, 3, 4])   # 10
min([3, 1, 9])      # 1
max([3, 1, 9])      # 9
sorted([3,1,9])     # [1, 3, 9]
list(reversed([1,2,3]))  # [3, 2, 1]
list(enumerate(["a","b"]))  # [(0,"a"), (1,"b")]
list(zip([1,2], ["a","b"])) # [(1,"a"), (2,"b")]
```

---

## 10. Strings

```python
s = "Hello, World!"

# Length
len(s)               # 13

# Access & slice
s[0]                 # 'H'
s[-1]                # '!'
s[0:5]               # 'Hello'
s[::-1]              # '!dlroW ,olleH'

# Case
s.upper()            # 'HELLO, WORLD!'
s.lower()            # 'hello, world!'
s.title()            # 'Hello, World!'
s.swapcase()         # 'hELLO, wORLD!'

# Search
s.find("World")      # 7  (-1 if not found)
s.index("World")     # 7  (raises error if not found)
s.count("l")         # 3
"World" in s         # True
s.startswith("Hello") # True
s.endswith("!")       # True

# Clean
s.strip()            # remove leading/trailing whitespace
s.lstrip()           # left only
s.rstrip()           # right only
s.replace("World", "Python")   # 'Hello, Python!'

# Split & Join
words = s.split(", ")         # ['Hello', 'World!']
",".join(["a", "b", "c"])    # 'a,b,c'
lines = "a\nb\nc".splitlines() # ['a', 'b', 'c']

# Check content
"123".isdigit()   # True
"abc".isalpha()   # True
"  ".isspace()    # True
"abc123".isalnum() # True
```

### String formatting methods
```python
name, score = "Alice", 95

# f-string (best — Python 3.6+)
f"Player {name} scored {score}"

# .format()
"Player {} scored {}".format(name, score)
"Player {name} scored {score}".format(name=name, score=score)

# % formatting (old style)
"Player %s scored %d" % (name, score)
```

---

# 🟡 INTERMEDIATE

---

## 11. Dictionaries, Sets & Tuples

### Dictionary (key-value pairs)
```python
# Create
player = {"name": "Alice", "score": 100, "level": 5}
empty = {}
also_empty = dict()

# Access
player["name"]           # "Alice"
player.get("name")       # "Alice"
player.get("hp", 100)    # 100 (default if key not found — safe!)

# Modify
player["score"] = 200    # update
player["hp"] = 100       # add new key
del player["level"]      # delete key
player.pop("hp")         # remove and return value

# Check key
"name" in player         # True
"age" in player          # False

# Iterate
for key in player:
    print(key)

for key, value in player.items():
    print(f"{key}: {value}")

for value in player.values():
    print(value)

# Merge (Python 3.9+)
defaults = {"hp": 100, "mp": 50}
config = {"hp": 200} | defaults    # {hp: 200, mp: 50}
```

### Set (unique elements, no order)
```python
unique = {1, 2, 3, 3, 2}   # {1, 2, 3}
empty_set = set()           # NOT {} — that's a dict!

unique.add(4)
unique.remove(2)
unique.discard(99)   # safe remove — no error if not found

# Set operations
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
a | b     # union:        {1,2,3,4,5,6}
a & b     # intersection: {3,4}
a - b     # difference:   {1,2}
a ^ b     # symmetric diff: {1,2,5,6}

3 in a    # True
```

### Tuple (immutable list)
```python
coords = (10, 20)
rgb = (255, 128, 0)
single = (42,)       # need trailing comma for single-element tuple!

# Access like a list
coords[0]    # 10
x, y = coords   # unpack

# Tuples are hashable — can be dict keys
locations = {(0, 0): "origin", (1, 0): "right"}

# Named tuples
from collections import namedtuple
Point = namedtuple("Point", ["x", "y"])
p = Point(3, 4)
p.x   # 3
p.y   # 4
```

---

## 12. Object-Oriented Programming (OOP)

```python
class Player:
    # Class variable — shared by all instances
    game_name = "DungeonQuest"

    def __init__(self, name, hp=100):   # constructor
        # Instance variables — unique per object
        self.name = name
        self.hp = hp
        self.inventory = []

    def attack(self, damage):
        print(f"{self.name} attacks for {damage} damage!")

    def take_damage(self, amount):
        self.hp -= amount
        if self.hp <= 0:
            self.hp = 0
            print(f"{self.name} has been defeated!")

    def pick_up(self, item):
        self.inventory.append(item)
        print(f"{self.name} picked up {item}")

    def __str__(self):    # called by print() and str()
        return f"Player({self.name}, HP={self.hp})"

    def __repr__(self):   # developer-friendly string
        return f"Player(name={self.name!r}, hp={self.hp})"


# Create instances
alice = Player("Alice")
bob = Player("Bob", hp=150)

alice.attack(25)
bob.take_damage(80)
alice.pick_up("Sword")
print(alice)   # Player(Alice, HP=100)
```

### Properties (getters & setters)
```python
class Character:
    def __init__(self, hp):
        self._hp = hp   # convention: _ means "private"

    @property
    def hp(self):
        return self._hp

    @hp.setter
    def hp(self, value):
        if value < 0:
            self._hp = 0
        elif value > 100:
            self._hp = 100
        else:
            self._hp = value

c = Character(50)
c.hp = 120     # triggers setter — capped at 100
print(c.hp)    # 100
```

### Class methods & static methods
```python
class Counter:
    count = 0

    def __init__(self):
        Counter.count += 1

    @classmethod
    def get_count(cls):      # gets the class, not the instance
        return cls.count

    @staticmethod
    def is_positive(n):      # no access to class or instance
        return n > 0

Counter()
Counter()
print(Counter.get_count())   # 2
print(Counter.is_positive(-3)) # False
```

---

## 13. Inheritance & Polymorphism

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        raise NotImplementedError("Subclass must implement speak()")

    def __str__(self):
        return f"{self.__class__.__name__}({self.name})"


class Dog(Animal):
    def speak(self):
        return f"{self.name} says: Woof!"

    def fetch(self):
        return f"{self.name} fetches the ball!"


class Cat(Animal):
    def speak(self):
        return f"{self.name} says: Meow!"


# Polymorphism — same method name, different behavior
animals = [Dog("Rex"), Cat("Whiskers"), Dog("Buddy")]
for animal in animals:
    print(animal.speak())   # each calls its own version

# isinstance check
print(isinstance(Dog("Rex"), Animal))   # True
print(isinstance(Dog("Rex"), Cat))      # False
```

### super()
```python
class Vehicle:
    def __init__(self, brand, speed):
        self.brand = brand
        self.speed = speed

    def info(self):
        return f"{self.brand}, {self.speed} km/h"


class Car(Vehicle):
    def __init__(self, brand, speed, doors):
        super().__init__(brand, speed)   # call parent __init__
        self.doors = doors

    def info(self):
        base = super().info()   # call parent method
        return f"{base}, {self.doors} doors"


car = Car("Toyota", 180, 4)
print(car.info())   # Toyota, 180 km/h, 4 doors
```

### Multiple inheritance
```python
class Flyable:
    def fly(self):
        return "I can fly!"

class Swimmable:
    def swim(self):
        return "I can swim!"

class Duck(Animal, Flyable, Swimmable):
    def speak(self):
        return "Quack!"

d = Duck("Donald")
print(d.fly())    # I can fly!
print(d.swim())   # I can swim!
```

---

## 14. Modules & Packages

### Importing
```python
import math                        # import full module
from math import sqrt, pi          # import specific names
from math import sqrt as sq        # rename on import
import os, sys                     # multiple modules (not ideal)
from typing import Optional, List  # type hints
```

### Useful standard library modules
```python
import math
math.sqrt(16)       # 4.0
math.floor(3.7)     # 3
math.ceil(3.2)      # 4
math.pi             # 3.14159...

import random
random.random()              # 0.0 to 1.0
random.randint(1, 10)        # random int 1–10 inclusive
random.choice(["a","b","c"]) # random item from list
random.shuffle(my_list)      # shuffle in place

import os
os.getcwd()                  # current directory
os.listdir(".")              # list files
os.makedirs("folder", exist_ok=True)
os.path.join("folder", "file.txt")
os.path.exists("file.txt")

import sys
sys.argv          # command-line arguments
sys.exit(0)       # exit program

import datetime
from datetime import datetime, date
now = datetime.now()
print(now.strftime("%Y-%m-%d %H:%M:%S"))
today = date.today()

import json
json.dumps({"name": "Alice"})   # dict → JSON string
json.loads('{"name":"Alice"}')  # JSON string → dict
```

### Creating your own module
```python
# utils.py
def add(a, b):
    return a + b

PI = 3.14159

# main.py
import utils
print(utils.add(3, 4))   # 7
print(utils.PI)           # 3.14159

# Or:
from utils import add
print(add(3, 4))
```

### __name__ guard
```python
# utils.py
def greet():
    print("Hello!")

if __name__ == "__main__":
    # This only runs when executing utils.py directly
    # NOT when it's imported by another file
    greet()
```

---

## 15. Exception Handling

```python
# Basic try/except
try:
    x = int(input("Enter a number: "))
    result = 10 / x
    print(f"Result: {result}")
except ValueError:
    print("That's not a valid integer!")
except ZeroDivisionError:
    print("Can't divide by zero!")
except Exception as e:
    print(f"Unexpected error: {e}")
else:
    print("No errors occurred!")    # runs if no exception
finally:
    print("This always runs")       # cleanup code
```

### Raising exceptions
```python
def set_age(age):
    if not isinstance(age, int):
        raise TypeError("Age must be an integer")
    if age < 0:
        raise ValueError("Age cannot be negative")
    return age

# Custom exception
class InsufficientFundsError(Exception):
    def __init__(self, balance, amount):
        self.balance = balance
        self.amount = amount
        super().__init__(f"Need {amount}, only have {balance}")

def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientFundsError(balance, amount)
    return balance - amount
```

### Common exceptions

| Exception | When it occurs |
|-----------|---------------|
| `ValueError` | Wrong value (e.g. `int("abc")`) |
| `TypeError` | Wrong type |
| `KeyError` | Dict key not found |
| `IndexError` | List index out of range |
| `AttributeError` | Object has no such attribute |
| `FileNotFoundError` | File doesn't exist |
| `ZeroDivisionError` | Divide by zero |
| `ImportError` | Module not found |
| `StopIteration` | Iterator exhausted |

---

## 16. File Input & Output

```python
# Write a file
with open("data.txt", "w") as f:
    f.write("Hello, file!\n")
    f.write("Second line\n")

# Append to a file
with open("data.txt", "a") as f:
    f.write("Third line\n")

# Read entire file
with open("data.txt", "r") as f:
    content = f.read()     # whole file as one string
    print(content)

# Read line by line
with open("data.txt", "r") as f:
    for line in f:
        print(line.strip())

# Read all lines as list
with open("data.txt", "r") as f:
    lines = f.readlines()   # ["Hello, file!\n", "Second line\n", ...]
```

### JSON files (very common)
```python
import json

# Write JSON
data = {"name": "Alice", "scores": [95, 87, 92]}
with open("data.json", "w") as f:
    json.dump(data, f, indent=4)

# Read JSON
with open("data.json", "r") as f:
    loaded = json.load(f)
print(loaded["name"])    # Alice
```

### Path handling (modern way)
```python
from pathlib import Path

# Create path objects
p = Path("folder/subfolder/file.txt")
p.parent      # Path("folder/subfolder")
p.name        # "file.txt"
p.stem        # "file"
p.suffix      # ".txt"

Path("new_folder").mkdir(parents=True, exist_ok=True)
Path("file.txt").exists()
list(Path(".").glob("*.py"))   # all .py files in current dir
```

---

# 🔴 ADVANCED

---

## 17. List Comprehensions & Generators

### List comprehension
```python
# [expression for item in iterable if condition]

squares = [x**2 for x in range(10)]
# [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

evens = [x for x in range(20) if x % 2 == 0]
# [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

words = ["hello", "world", "python"]
upper = [w.upper() for w in words]
# ['HELLO', 'WORLD', 'PYTHON']

# Nested comprehension
matrix = [[i * j for j in range(1, 4)] for i in range(1, 4)]
# [[1,2,3], [2,4,6], [3,6,9]]
```

### Dict & set comprehensions
```python
# Dict comprehension
squares_dict = {x: x**2 for x in range(5)}
# {0:0, 1:1, 2:4, 3:9, 4:16}

# Set comprehension
unique_lengths = {len(word) for word in ["hello", "hi", "hey", "world"]}
# {2, 3, 5}
```

### Generators (lazy — memory efficient)
```python
# Generator expression — like list comp but with ()
# Doesn't build the whole list in memory
gen = (x**2 for x in range(1_000_000))
next(gen)   # 0
next(gen)   # 1

# Generator function
def count_up(limit):
    n = 0
    while n < limit:
        yield n    # pause here and return value
        n += 1

for num in count_up(5):
    print(num)   # 0, 1, 2, 3, 4

# Infinite generator
def integers():
    n = 0
    while True:
        yield n
        n += 1
```

### map, filter, reduce
```python
numbers = [1, 2, 3, 4, 5]

# map — apply function to each item
doubled = list(map(lambda x: x * 2, numbers))   # [2,4,6,8,10]

# filter — keep items where function returns True
evens = list(filter(lambda x: x % 2 == 0, numbers))   # [2,4]

# reduce — fold into single value
from functools import reduce
product = reduce(lambda a, b: a * b, numbers)   # 120

# Modern Python prefers comprehensions:
doubled = [x * 2 for x in numbers]
evens   = [x for x in numbers if x % 2 == 0]
```

---

## 18. Decorators & Closures

### Closures
```python
def make_multiplier(n):
    def multiply(x):
        return x * n    # n is "closed over" from outer scope
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)

double(5)   # 10
triple(5)   # 15
```

### Decorators
```python
# A decorator wraps a function to add behavior
def log_calls(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        result = func(*args, **kwargs)
        print(f"{func.__name__} returned {result}")
        return result
    return wrapper

@log_calls
def add(a, b):
    return a + b

add(3, 4)
# Calling add
# add returned 7

# Decorator with arguments
def repeat(times):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(times):
                func(*args, **kwargs)
        return wrapper
    return decorator

@repeat(3)
def say_hello():
    print("Hello!")

say_hello()   # prints Hello! three times
```

### functools.wraps (preserve metadata)
```python
from functools import wraps

def my_decorator(func):
    @wraps(func)    # preserves func.__name__, __doc__, etc.
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper
```

---

## 19. Multithreading & Async

### Threading
```python
import threading
import time

def worker(name, delay):
    print(f"{name} started")
    time.sleep(delay)
    print(f"{name} done")

# Create threads
t1 = threading.Thread(target=worker, args=("Task1", 2))
t2 = threading.Thread(target=worker, args=("Task2", 1))

t1.start()
t2.start()

t1.join()   # wait for t1 to finish
t2.join()   # wait for t2 to finish
print("All done")
```

### Async/Await (asyncio)
```python
import asyncio

async def fetch_data(name, delay):
    print(f"Fetching {name}...")
    await asyncio.sleep(delay)    # non-blocking wait
    print(f"{name} fetched!")
    return f"Data from {name}"

async def main():
    # Run concurrently
    results = await asyncio.gather(
        fetch_data("API1", 2),
        fetch_data("API2", 1),
        fetch_data("API3", 3),
    )
    print(results)

asyncio.run(main())
# All three start immediately, finish in order of delay
```

### ThreadPoolExecutor (modern, recommended)
```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def process(n):
    return n ** 2

with ThreadPoolExecutor(max_workers=4) as executor:
    futures = [executor.submit(process, i) for i in range(10)]
    for future in as_completed(futures):
        print(future.result())
```

---

## 20. Virtual Environments & pip

```bash
# Create virtual environment
python3 -m venv venv

# Activate it
source venv/bin/activate        # Linux/Mac/Termux
venv\Scripts\activate           # Windows

# Now install packages (isolated from system Python)
pip install requests
pip install fastapi uvicorn
pip install numpy pandas

# Save dependencies to file
pip freeze > requirements.txt

# Install from requirements
pip install -r requirements.txt

# Deactivate
deactivate
```

### Useful pip commands
```bash
pip list                    # show installed packages
pip show requests           # info about a package
pip install requests==2.28  # specific version
pip install --upgrade pip   # upgrade pip itself
pip uninstall requests      # uninstall
```

### Termux-specific
```bash
pkg install python          # install Python on Termux
pip install <package>       # most packages work on ARM
# Some packages need: pkg install clang libffi openssl
```

---

## 21. Modern Python (3.10+)

### Structural Pattern Matching (3.10)
```python
def handle(command):
    match command.split():
        case ["quit"]:
            return "Quitting"
        case ["go", direction]:
            return f"Going {direction}"
        case ["pick", "up", item]:
            return f"Picked up {item}"
        case ["drop", *items]:
            return f"Dropped {items}"
        case _:
            return "Unknown command"

handle("go north")      # "Going north"
handle("pick up sword") # "Picked up sword"
```

### Walrus operator := (3.8)
```python
# Assign and use in same expression
while chunk := f.read(8192):
    process(chunk)

# In comprehensions
results = [y for x in data if (y := process(x)) is not None]
```

### TypedDict & dataclasses
```python
from dataclasses import dataclass, field

@dataclass
class Player:
    name: str
    hp: int = 100
    inventory: list = field(default_factory=list)

    def take_damage(self, amount: int) -> None:
        self.hp = max(0, self.hp - amount)

p = Player("Alice")
p.take_damage(30)
print(p)   # Player(name='Alice', hp=70, inventory=[])
```

### Union types with | (3.10)
```python
# Before 3.10:
from typing import Union, Optional
def f(x: Union[int, str]) -> Optional[str]: ...

# Python 3.10+:
def f(x: int | str) -> str | None: ...
```

---

## 22. Best Practices & Common Mistakes

### ✅ Good habits

```python
# 1. Use 'is' for None comparison, not ==
if x is None: ...
if x is not None: ...

# 2. Use .get() for dict access to avoid KeyError
score = player.get("score", 0)   # default if missing

# 3. Use f-strings, not + for string building
# Bad:
msg = "Hello " + name + ", you are " + str(age) + " years old"
# Good:
msg = f"Hello {name}, you are {age} years old"

# 4. Use with for file/resource handling (auto-closes)
with open("file.txt") as f:
    data = f.read()

# 5. Avoid mutable default arguments!
# BAD:
def add_item(item, items=[]):  # list is shared across all calls!
    items.append(item)
    return items
# GOOD:
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items

# 6. Use enumerate, not range(len(...))
# Bad:
for i in range(len(items)):
    print(i, items[i])
# Good:
for i, item in enumerate(items):
    print(i, item)

# 7. Use zip for parallel iteration
for name, score in zip(names, scores):
    print(f"{name}: {score}")

# 8. Use list comprehension, not map/filter for clarity
# Acceptable but less readable:
result = list(map(lambda x: x*2, items))
# Clearer:
result = [x * 2 for x in items]
```

### ❌ Common mistakes

```python
# 1. Mutable default argument (the #1 Python gotcha)
def append_to(el, to=[]):   # DON'T DO THIS
    to.append(el)
    return to
append_to(1)  # [1]
append_to(2)  # [1, 2]  — BUG! shared list!

# 2. Not copying a list when you should
a = [1, 2, 3]
b = a           # b is just another name for the same list!
b.append(4)     # a is now [1, 2, 3, 4] too!
# Fix:
b = a.copy()    # or: b = a[:]  or: b = list(a)

# 3. String comparison with is
a = "hello"
b = "hello"
a is b   # might be True (interning) but DON'T rely on it
a == b   # always correct

# 4. Catching too broad exceptions
try:
    risky()
except:       # catches EVERYTHING including KeyboardInterrupt!
    pass      # silently swallows all errors — very bad
# Fix:
except Exception as e:
    print(f"Error: {e}")

# 5. Forgetting that range() end is exclusive
for i in range(1, 5):  # 1, 2, 3, 4 — NOT 5!
    ...

# 6. Late binding in closures
funcs = [lambda: i for i in range(3)]
funcs[0]()   # 2 — NOT 0! i is evaluated at call time
# Fix:
funcs = [lambda i=i: i for i in range(3)]

# 7. Integer division vs float division
5 / 2     # 2.5  (float division)
5 // 2    # 2    (floor division)
# In Python 2, 5/2 was 2 — not in Python 3!

# 8. Circular imports
# file_a.py imports file_b.py, file_b.py imports file_a.py
# Fix: restructure or use local imports inside functions
```

---

## 23. Quick Reference Cheat Sheet

### Built-in types

| Type | Example | Mutable |
|------|---------|---------|
| `int` | `42` | No |
| `float` | `3.14` | No |
| `str` | `"hello"` | No |
| `bool` | `True` | No |
| `list` | `[1, 2, 3]` | Yes |
| `dict` | `{"a": 1}` | Yes |
| `set` | `{1, 2, 3}` | Yes |
| `tuple` | `(1, 2)` | No |
| `NoneType` | `None` | No |

### Which collection to use?

| Situation | Use |
|-----------|-----|
| Ordered, allows duplicates | `list` |
| Ordered, immutable | `tuple` |
| Key-value lookup | `dict` |
| Unique values, fast lookup | `set` |
| Ordered key-value (Python 3.7+) | `dict` (already ordered) |
| Fast append/pop from both ends | `collections.deque` |
| Default values | `collections.defaultdict` |
| Count occurrences | `collections.Counter` |

### String methods
```python
s.upper() / s.lower() / s.title()
s.strip() / s.lstrip() / s.rstrip()
s.split(sep) / sep.join(list)
s.replace(old, new)
s.find(sub) / s.index(sub)
s.startswith(pre) / s.endswith(suf)
s.isdigit() / s.isalpha() / s.isalnum()
s.count(sub)
s.format(**kwargs)
f"{value:.2f}"
```

### Common imports
```python
import os, sys, json, math, random
import time, datetime, re
from pathlib import Path
from collections import defaultdict, Counter, deque
from typing import Optional, List, Dict, Tuple, Any
from dataclasses import dataclass
from functools import wraps, reduce
import threading, asyncio
from concurrent.futures import ThreadPoolExecutor
```

---

# 🟣 BONUS PROJECTS

---

## 24. Terminal-Based Games with Python

> No libraries needed — just `input()`, `print()`, `random`, and logic. Great for Termux.

### Building blocks you need
```python
import os
import time
import random

def clear():
    """Clear the terminal screen"""
    os.system("cls" if os.name == "nt" else "clear")

def slow_print(text, delay=0.03):
    """Print text character by character for dramatic effect"""
    import sys
    for char in text:
        sys.stdout.write(char)
        sys.stdout.flush()
        time.sleep(delay)
    print()
```

### Example 1 — Number Guessing Game
```python
import random

def number_guessing_game():
    secret = random.randint(1, 100)
    attempts = 0
    max_attempts = 7

    print("=== NUMBER GUESSING GAME ===")
    print(f"Guess a number between 1-100. You have {max_attempts} tries.\n")

    while attempts < max_attempts:
        try:
            guess = int(input(f"Attempt {attempts+1}/{max_attempts}: "))
        except ValueError:
            print("Enter a valid number!")
            continue

        attempts += 1

        if guess < secret:
            print("Too low! ⬆")
        elif guess > secret:
            print("Too high! ⬇")
        else:
            print(f"\n🎉 Correct! You won in {attempts} attempts!")
            return

    print(f"\n💀 Game over! The number was {secret}.")

number_guessing_game()
```

### Example 2 — Text RPG Combat
```python
import random

class Fighter:
    def __init__(self, name, hp, attack, defense):
        self.name = name
        self.hp = hp
        self.max_hp = hp
        self.attack = attack
        self.defense = defense

    def is_alive(self):
        return self.hp > 0

    def take_hit(self, raw_damage):
        damage = max(1, raw_damage - self.defense)
        self.hp = max(0, self.hp - damage)
        return damage

    def attack_roll(self):
        return random.randint(self.attack // 2, self.attack)

    def status_bar(self):
        filled = int((self.hp / self.max_hp) * 20)
        bar = "█" * filled + "░" * (20 - filled)
        return f"{self.name:10} [{bar}] {self.hp}/{self.max_hp} HP"


def combat(player, enemy):
    print(f"\n⚔ {player.name} vs {enemy.name}\n")

    while player.is_alive() and enemy.is_alive():
        print(player.status_bar())
        print(enemy.status_bar())
        print()

        action = input("Action: [a]ttack / [s]kill / [r]un > ").lower()

        if action == "a":
            dmg = enemy.take_hit(player.attack_roll())
            print(f"You deal {dmg} damage!")
        elif action == "s":
            dmg = enemy.take_hit(player.attack_roll() * 2)
            player.take_hit(5)   # costs HP
            print(f"Power skill! {dmg} damage! You took 5 recoil.")
        elif action == "r":
            if random.random() < 0.5:
                print("You escaped!")
                return
            print("Couldn't escape!")
        else:
            print("Invalid action — turn wasted.")

        if enemy.is_alive():
            dmg = player.take_hit(enemy.attack_roll())
            print(f"{enemy.name} hits you for {dmg}!")
        print()

    if player.is_alive():
        print("🏆 Victory!")
    else:
        print("💀 Defeated...")


player = Fighter("Hero", 80, 20, 5)
goblin = Fighter("Goblin", 40, 12, 2)
combat(player, goblin)
```

### Example 3 — Dungeon Map (ASCII)
```python
import os, random

MAP_WIDTH = 20
MAP_HEIGHT = 10

def generate_map():
    grid = [["." for _ in range(MAP_WIDTH)] for _ in range(MAP_HEIGHT)]
    # Add walls
    for _ in range(30):
        r = random.randint(0, MAP_HEIGHT-1)
        c = random.randint(0, MAP_WIDTH-1)
        grid[r][c] = "#"
    # Add items
    for _ in range(5):
        r = random.randint(0, MAP_HEIGHT-1)
        c = random.randint(0, MAP_WIDTH-1)
        grid[r][c] = "★"
    return grid

def render_map(grid, px, py):
    os.system("cls" if os.name == "nt" else "clear")
    for r, row in enumerate(grid):
        line = ""
        for c, cell in enumerate(row):
            if r == py and c == px:
                line += "@"
            else:
                line += cell
        print(line)
    print("\n[W/A/S/D] Move  [Q] Quit")

def dungeon_game():
    grid = generate_map()
    px, py = 0, 0
    grid[py][px] = "."
    score = 0

    while True:
        render_map(grid, px, py)
        print(f"Score: {score}")

        move = input("> ").lower()
        nx, ny = px, py
        if move == "w": ny -= 1
        elif move == "s": ny += 1
        elif move == "a": nx -= 1
        elif move == "d": nx += 1
        elif move == "q": break
        else: continue

        if 0 <= nx < MAP_WIDTH and 0 <= ny < MAP_HEIGHT:
            cell = grid[ny][nx]
            if cell != "#":
                if cell == "★":
                    score += 10
                    grid[ny][nx] = "."
                px, py = nx, ny

dungeon_game()
```

### Tips for terminal games on Termux
```python
# Read single keypress without pressing Enter (works on Termux):
import sys, tty, termios

def getch():
    fd = sys.stdin.fileno()
    old = termios.tcgetattr(fd)
    try:
        tty.setraw(fd)
        return sys.stdin.read(1)
    finally:
        termios.tcsetattr(fd, termios.TCSADRAIN, old)

# Colored text in terminal (ANSI codes)
RED   = "\033[31m"
GREEN = "\033[32m"
YELLOW = "\033[33m"
BLUE  = "\033[34m"
BOLD  = "\033[1m"
RESET = "\033[0m"

print(f"{RED}You take damage!{RESET}")
print(f"{GREEN}{BOLD}Victory!{RESET}")
```

---

## 25. UI with Python

> Python has several GUI options. Pick based on your use case.

### Library comparison

| Library | Best for | Difficulty | Termux |
|---------|----------|------------|--------|
| `tkinter` | Simple desktop apps, built-in | Easy | Partial |
| `PyQt6 / PySide6` | Professional desktop apps | Medium | Hard |
| `Dear PyGui` | Game-like GUIs, fast | Medium | No |
| `Kivy` | Mobile + touch UI | Medium | Yes ✅ |
| `customtkinter` | Modern-looking tkinter | Easy | Partial |

### Tkinter — built-in, no install needed
```python
import tkinter as tk
from tkinter import messagebox, ttk

class App:
    def __init__(self, root):
        self.root = root
        root.title("My App")
        root.geometry("400x300")

        # Label
        self.label = tk.Label(root, text="Hello, Python UI!", font=("Arial", 16))
        self.label.pack(pady=20)

        # Entry (text input)
        self.entry = tk.Entry(root, width=30)
        self.entry.pack(pady=5)

        # Button
        btn = tk.Button(root, text="Click Me", command=self.on_click,
                        bg="#4CAF50", fg="white", padx=10, pady=5)
        btn.pack(pady=10)

        # Text display area
        self.output = tk.Text(root, height=5, width=40)
        self.output.pack(pady=10)

    def on_click(self):
        text = self.entry.get()
        if not text:
            messagebox.showwarning("Warning", "Please enter something!")
            return
        self.output.insert(tk.END, f"You typed: {text}\n")
        self.entry.delete(0, tk.END)


root = tk.Tk()
app = App(root)
root.mainloop()
```

### Tkinter — Calculator example
```python
import tkinter as tk

class Calculator:
    def __init__(self, root):
        root.title("Calculator")
        root.resizable(False, False)

        self.expression = ""

        # Display
        self.display = tk.Entry(root, width=20, font=("Arial", 20),
                                 justify="right", bd=5)
        self.display.grid(row=0, column=0, columnspan=4, padx=5, pady=5)

        # Buttons
        buttons = [
            "7","8","9","/",
            "4","5","6","*",
            "1","2","3","-",
            "0",".","=","+",
        ]

        r, c = 1, 0
        for btn_text in buttons:
            btn = tk.Button(root, text=btn_text, width=5, height=2,
                            font=("Arial", 14),
                            command=lambda t=btn_text: self.on_btn(t))
            btn.grid(row=r, column=c, padx=2, pady=2)
            c += 1
            if c == 4:
                c = 0
                r += 1

        # Clear button
        tk.Button(root, text="C", width=21, height=2, font=("Arial", 14),
                  bg="#f44336", fg="white",
                  command=self.clear).grid(row=r, column=0, columnspan=4)

    def on_btn(self, val):
        if val == "=":
            try:
                result = eval(self.expression)
                self.expression = str(result)
            except:
                self.expression = "Error"
        else:
            self.expression += val

        self.display.delete(0, tk.END)
        self.display.insert(0, self.expression)

    def clear(self):
        self.expression = ""
        self.display.delete(0, tk.END)


root = tk.Tk()
Calculator(root)
root.mainloop()
```

### Kivy — works on Android/Termux
```bash
# Install on Termux
pip install kivy
```

```python
from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.button import Button
from kivy.uix.label import Label
from kivy.uix.textinput import TextInput

class MainLayout(BoxLayout):
    def __init__(self, **kwargs):
        super().__init__(orientation="vertical", padding=20, spacing=10, **kwargs)

        self.label = Label(text="Enter your name:", font_size=24)
        self.add_widget(self.label)

        self.input = TextInput(hint_text="Name...", multiline=False, font_size=20)
        self.add_widget(self.input)

        btn = Button(text="Greet!", font_size=22,
                     background_color=(0.2, 0.7, 0.3, 1))
        btn.bind(on_press=self.greet)
        self.add_widget(btn)

        self.output = Label(text="", font_size=20)
        self.add_widget(self.output)

    def greet(self, *args):
        name = self.input.text.strip()
        if name:
            self.output.text = f"Hello, {name}! 👋"


class MyApp(App):
    def build(self):
        return MainLayout()

MyApp().run()
```

### Layout managers in Tkinter

| Manager | Use |
|---------|-----|
| `.pack()` | Stack elements top-to-bottom or side-by-side |
| `.grid(row, col)` | Precise row/column positioning |
| `.place(x, y)` | Exact pixel positioning |

---

## 26. Animations with Python

> Python has multiple options for animation — from simple ASCII to full 2D graphics.

### 1 — ASCII Animation in Terminal
```python
import sys, time

def loading_bar(total=100):
    """Animated loading bar"""
    for i in range(total + 1):
        filled = i * 40 // total
        bar = "█" * filled + "░" * (40 - filled)
        pct = i / total * 100
        sys.stdout.write(f"\r[{bar}] {pct:.0f}%")
        sys.stdout.flush()
        time.sleep(0.03)
    print("\nDone!")

def spinner(message="Loading", duration=3):
    """Spinning animation"""
    frames = ["⠋","⠙","⠹","⠸","⠼","⠴","⠦","⠧","⠇","⠏"]
    end_time = time.time() + duration
    i = 0
    while time.time() < end_time:
        sys.stdout.write(f"\r{frames[i % len(frames)]} {message}...")
        sys.stdout.flush()
        time.sleep(0.1)
        i += 1
    print(f"\r✓ {message} complete!")

loading_bar()
spinner("Processing", 2)
```

### 2 — Turtle (simple 2D drawing & animation)
```python
import turtle
import math

# Setup
screen = turtle.Screen()
screen.title("Turtle Animation")
screen.bgcolor("black")
screen.tracer(0)  # turn off auto-update for speed

t = turtle.Turtle()
t.speed(0)
t.width(2)

# Draw animated spiral
colors = ["red", "orange", "yellow", "green", "cyan", "blue", "purple"]
for i in range(300):
    t.pencolor(colors[i % len(colors)])
    t.forward(i * 0.5)
    t.left(59)
    screen.update()

# Bouncing ball
ball = turtle.Turtle()
ball.shape("circle")
ball.color("white")
ball.penup()

vx, vy = 5, 5
x, y = 0, 0

for _ in range(500):
    x += vx
    y += vy
    if abs(x) > 280: vx *= -1
    if abs(y) > 240: vy *= -1
    ball.goto(x, y)
    screen.update()
    time.sleep(0.01)

turtle.done()
```

### 3 — Matplotlib animation
```python
import matplotlib.pyplot as plt
import matplotlib.animation as animation
import numpy as np

fig, ax = plt.subplots()
ax.set_xlim(0, 4 * np.pi)
ax.set_ylim(-2, 2)
ax.set_facecolor("#1a1a2e")
fig.patch.set_facecolor("#1a1a2e")

line, = ax.plot([], [], lw=2, color="#00d4ff")

x = np.linspace(0, 4 * np.pi, 500)

def animate(frame):
    y = np.sin(x - frame * 0.1) + 0.5 * np.sin(2 * x - frame * 0.15)
    line.set_data(x, y)
    return line,

ani = animation.FuncAnimation(fig, animate, frames=200,
                               interval=30, blit=True)
plt.tight_layout()
plt.show()
```

### 4 — Pygame (full 2D game animation)
```bash
pip install pygame
```

```python
import pygame
import math
import random

pygame.init()

WIDTH, HEIGHT = 800, 600
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Particle Animation")
clock = pygame.time.Clock()

class Particle:
    def __init__(self):
        self.x = WIDTH // 2
        self.y = HEIGHT // 2
        angle = random.uniform(0, 2 * math.pi)
        speed = random.uniform(1, 5)
        self.vx = math.cos(angle) * speed
        self.vy = math.sin(angle) * speed
        self.life = random.randint(60, 120)
        self.max_life = self.life
        self.r = random.randint(100, 255)
        self.g = random.randint(50, 200)
        self.b = random.randint(150, 255)

    def update(self):
        self.x += self.vx
        self.y += self.vy
        self.vy += 0.05   # gravity
        self.life -= 1

    def draw(self, surface):
        alpha = int(255 * self.life / self.max_life)
        size = int(4 * self.life / self.max_life)
        color = (self.r, self.g, self.b)
        if size > 0:
            pygame.draw.circle(surface, color, (int(self.x), int(self.y)), size)

particles = []
running = True

while running:
    clock.tick(60)
    screen.fill((10, 10, 20))   # dark background

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # Spawn particles on mouse click or hold
    if pygame.mouse.get_pressed()[0]:
        mx, my = pygame.mouse.get_pos()
        for _ in range(5):
            p = Particle()
            p.x, p.y = mx, my
            particles.append(p)

    # Spawn from center continuously
    for _ in range(3):
        particles.append(Particle())

    # Update and draw
    particles = [p for p in particles if p.life > 0]
    for p in particles:
        p.update()
        p.draw(screen)

    # FPS display
    fps = clock.get_fps()
    font = pygame.font.SysFont("monospace", 18)
    screen.blit(font.render(f"FPS: {fps:.0f}  Particles: {len(particles)}", True, (180,180,180)), (10, 10))

    pygame.display.flip()

pygame.quit()
```

### 5 — Pygame spritesheet animation
```python
import pygame

pygame.init()
screen = pygame.display.set_mode((400, 300))
clock = pygame.time.Clock()

# Load and slice a spritesheet
# (Replace with your actual sprite file)
# sheet = pygame.image.load("spritesheet.png")
# frames = [sheet.subsurface(i*64, 0, 64, 64) for i in range(8)]

# Simple colored rect "animation" as placeholder
FRAME_COUNT = 8
colors = [(i * 32, 100, 200) for i in range(FRAME_COUNT)]
frames = []
for color in colors:
    surf = pygame.Surface((64, 64))
    surf.fill(color)
    pygame.draw.circle(surf, (255,255,255), (32,32), 20)
    frames.append(surf)

frame_index = 0
animation_speed = 0.15  # frames per game tick
frame_timer = 0

running = True
while running:
    dt = clock.tick(60) / 1000  # seconds

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    frame_timer += animation_speed
    if frame_timer >= 1:
        frame_timer = 0
        frame_index = (frame_index + 1) % FRAME_COUNT

    screen.fill((20, 20, 30))
    screen.blit(frames[frame_index], (168, 118))
    pygame.display.flip()

pygame.quit()
```

### Animation library comparison

| Library | What it animates | Install | Termux |
|---------|-----------------|---------|--------|
| `turtle` | 2D drawings, shapes | Built-in | No (needs display) |
| `matplotlib` | Data, plots, graphs | `pip install matplotlib` | Partial |
| `pygame` | 2D games, sprites, particles | `pip install pygame` | Partial |
| `arcade` | Modern 2D games | `pip install arcade` | Hard |
| `pyglet` | 2D/3D, OpenGL | `pip install pyglet` | Hard |
| ASCII in terminal | Text art, UI | None | ✅ Yes |

> **On Termux without a display:** Use ASCII animations. For full graphics, connect to a VNC server or use Termux:X11.

---

*Python rewards curiosity. Start with section 2, build the terminal games in section 24, and section 26 (animations) will turn your ideas into something visual. Every expert started with `print("Hello, World!")`.*
