# Python for Backend Development

A complete course from zero to building production-ready APIs. No prior Python experience assumed.

## Table of Contents

1. [How to use this course](#how-to-use-this-course)
2. [Setting up your environment](#setting-up-your-environment)
3. [Module 1: Python fundamentals](#module-1-python-fundamentals)
4. [Module 2: Intermediate Python](#module-2-intermediate-python)
5. [Module 3: Working with data and databases](#module-3-working-with-data-and-databases)
6. [Module 4: Web frameworks and APIs](#module-4-web-frameworks-and-apis)
7. [Module 5: Production-ready backends](#module-5-production-ready-backends)
8. [Capstone project](#capstone-project)
9. [Tools and resources](#tools-and-resources)
10. [What comes next](#what-comes-next)

## How to use this course

Work through each module in order. Every concept builds on the previous one. Type out every code example yourself. Reading is not enough.

After each section, do the exercise before moving on. At the end of each module, build the project. The projects are where learning actually happens.

If you get stuck: reread the section, check the official Python docs (docs.python.org), and run the code with print statements to see what is happening. Stuck is normal.

## Setting up your environment

### Install Python

Go to python.org and download the latest Python 3.12+ release for your operating system.

During installation on Windows, check "Add Python to PATH." On macOS, the installer handles this automatically. Linux distributions usually ship with Python, but run `python3 --version` to check. If it is Python 3.8 or older, upgrade.

After installation, open a terminal and verify:

```bash
python --version
# or
python3 --version
# Should show: Python 3.12.x or newer
```

### Install a code editor

Download Visual Studio Code from code.visualstudio.com. Install these extensions:

- **Python** (Microsoft) - language support, debugging, IntelliSense
- **Pylance** - fast type checking and autocomplete
- **Black Formatter** - auto-formats your Python code
- **Ruff** - fast linter that catches errors before you run code

### Set up a project folder

Create a folder for this course:

```
python-backend-course/
  module-1-fundamentals/
  module-2-intermediate/
  module-3-data/
  module-4-web/
  module-5-production/
  capstone/
```

Open the root folder in VS Code (File → Open Folder).

### Virtual environments

Every Python project gets its own virtual environment. This keeps dependencies isolated:

```bash
# Create a virtual environment
python -m venv venv

# Activate it
# macOS / Linux:
source venv/bin/activate
# Windows:
venv\Scripts\activate

# Your terminal prompt now shows (venv)
# Install packages into this isolated environment
pip install requests

# Deactivate when done
deactivate
```

Create a virtual environment inside `module-1-fundamentals/` now and activate it. Keep it active while working through Module 1.

## Module 1: Python fundamentals

Python is a high-level, interpreted language. "High-level" means it abstracts away memory management and hardware details. "Interpreted" means code runs line by line through the Python interpreter rather than being compiled to machine code first.

### 1.1 Your first Python program

Create a file called `hello.py`:

```python
print("Hello, world")
```

Run it from the terminal:

```bash
python hello.py
```

`print()` outputs text to the terminal. You will use it constantly for debugging and checking values.

### 1.2 Variables and data types

```python
# Variables: no keyword needed, just assign
name = "Ada"
age = 28
height = 1.68
is_student = True

# Python infers the type
print(type(name))    # <class 'str'>
print(type(age))     # <class 'int'>
print(type(height))  # <class 'float'>
print(type(is_student))  # <class 'bool'>
```

Python is dynamically typed: variables can change type. This is flexible but means you must be careful:

```python
value = 42
value = "now a string"  # perfectly valid, often a bug
```

**Naming conventions:**

- Use `snake_case` for variables and functions: `user_name`, `calculate_total`
- Use `PascalCase` for classes: `UserAccount`, `OrderProcessor`
- Use `UPPER_SNAKE_CASE` for constants: `MAX_RETRIES`, `API_TIMEOUT`

### 1.3 Strings

```python
# Single or double quotes (no difference)
name = "Ada"
greeting = 'Hello'

# Multiline strings (triple quotes)
description = """This is a long
string that spans multiple
lines."""

# f-strings (preferred way to interpolate)
name = "Ada"
age = 28
message = f"My name is {name} and I am {age} years old."
calc = f"Next year I'll be {age + 1}."

# Older formatting methods (you'll see these in existing code)
message = "My name is {} and I am {} years old.".format(name, age)
message = "My name is %s and I am %d years old." % (name, age)

# String operations
"hello".upper()        # "HELLO"
"HELLO".lower()        # "hello"
" hello ".strip()      # "hello"
"hello,world".split(",")  # ["hello", "world"]
",".join(["a", "b", "c"])  # "a,b,c"
"hello" in "hello world"   # True
len("hello")            # 5

# Slicing
text = "Python"
text[0]      # "P" (first character, zero-indexed)
text[-1]     # "n" (last character)
text[0:3]    # "Pyt" (start:end, not including end)
text[2:]     # "thon" (from index 2 to end)
text[:4]     # "Pyth" (from start to index 4)
text[::-1]   # "nohtyP" (reverse)
```

### 1.4 Numbers

```python
# Integers
count = 42
big_number = 1_000_000  # underscores for readability

# Floats
price = 19.99
scientific = 1.5e6      # 1,500,000.0

# Arithmetic
10 + 5    # 15
10 - 5    # 5
10 * 5    # 50
10 / 5    # 2.0 (always returns float)
10 // 5   # 2 (integer division, floors)
10 % 3    # 1 (modulo / remainder)
2 ** 10   # 1024 (exponentiation)

# Type conversion
int("42")       # 42
float("3.14")   # 3.14
str(42)         # "42"
round(3.14159, 2)  # 3.14
```

### 1.5 Booleans and conditionals

```python
# Boolean values
is_active = True
is_deleted = False

# Comparison operators
5 == 5    # True (equal)
5 != 3    # True (not equal)
5 > 3     # True
5 >= 5    # True
5 < 10    # True

# Logical operators
True and False   # False (both must be True)
True or False    # True (at least one True)
not True         # False

# Truthiness: these evaluate to False in a boolean context
bool(0)       # False
bool("")      # False
bool([])      # False
bool(None)    # False
bool({})      # False

# Everything else is True
bool(42)        # True
bool("hello")   # True
bool([1, 2])    # True

# if / elif / else
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
elif score >= 60:
    grade = "D"
else:
    grade = "F"

print(f"Grade: {grade}")

# Ternary expression (one-line conditional)
status = "Pass" if score >= 70 else "Fail"

# Match statement (Python 3.10+, cleaner than long if/elif chains)
command = "start"

match command:
    case "start":
        print("Starting...")
    case "stop":
        print("Stopping...")
    case "restart":
        print("Restarting...")
    case _:  # default / wildcard
        print("Unknown command")
```

### 1.6 Lists

Lists are ordered, mutable sequences. This is the most common data structure you will use.

```python
# Creating lists
fruits = ["apple", "banana", "orange"]
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", True, 3.14]
empty = []

# Accessing elements (zero-indexed)
fruits[0]         # "apple"
fruits[1]         # "banana"
fruits[-1]        # "orange" (last element)
fruits[-2]        # "banana"

# Slicing (returns a new list)
fruits[0:2]       # ["apple", "banana"]
fruits[1:]        # ["banana", "orange"]
fruits[:2]        # ["apple", "banana"]

# Modifying
fruits[0] = "grape"                 # ["grape", "banana", "orange"]
fruits.append("mango")              # add to end
fruits.insert(1, "kiwi")           # insert at index
fruits.extend(["melon", "berry"])  # add multiple
fruits.remove("banana")            # remove by value (first match)
popped = fruits.pop()              # remove and return last item
popped = fruits.pop(0)             # remove and return item at index

# Checking membership
"apple" in fruits     # True
"grape" not in fruits # False

# Finding
fruits.index("orange")   # 2 (raises ValueError if not found)

# Sorting (modifies in place)
numbers.sort()                   # ascending
numbers.sort(reverse=True)       # descending
# Sorting without modifying
sorted_numbers = sorted(numbers)  # returns new list

# Length
len(fruits)  # number of elements
```

### 1.7 Loops

```python
# for loop (iterate over a sequence)
fruits = ["apple", "banana", "orange"]

for fruit in fruits:
    print(fruit)

# range() generates a sequence of numbers
for i in range(5):         # 0, 1, 2, 3, 4
    print(i)

for i in range(2, 6):      # 2, 3, 4, 5
    print(i)

for i in range(0, 10, 2):  # 0, 2, 4, 6, 8 (step)
    print(i)

# while loop (runs while condition is True)
count = 0
while count < 5:
    print(count)
    count += 1  # don't forget this, or infinite loop

# break and continue
for item in items:
    if item is None:
        continue    # skip this iteration
    if item == "stop":
        break       # exit loop entirely
    process(item)

# else on loops (runs if loop completed without break)
for item in items:
    if item == target:
        print("Found it")
        break
else:
    print("Target not found")  # only runs if break didn't happen
```

### 1.8 Dictionaries

Dictionaries store key-value pairs. They are Python's primary mapping type and the backbone of JSON handling.

```python
# Creating
user = {
    "name": "Ada",
    "age": 28,
    "email": "ada@example.com",
    "is_active": True,
}

# Accessing
user["name"]         # "Ada"
user.get("name")     # "Ada"
user.get("role")     # None (no error if key missing)
user.get("role", "user")  # "user" (default value)

# Modifying
user["role"] = "admin"      # add or update
user["age"] = 29            # update
user.update({"age": 29, "location": "SF"})  # update multiple

# Removing
del user["is_active"]
removed = user.pop("email")
last = user.popitem()       # removes and returns last item (Python 3.7+)

# Checking
"name" in user      # True
user.keys()         # dict_keys(["name", "age", ...])
user.values()       # dict_values(["Ada", 29, ...])
user.items()        # dict_items([("name", "Ada"), ("age", 29), ...])

# Iterating
for key in user:
    print(key, user[key])

for key, value in user.items():
    print(f"{key}: {value}")

# Dictionary comprehension
squares = {x: x**2 for x in range(5)}  # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}

# Merging dictionaries (Python 3.9+)
merged = user | extra_data
# Older way
merged = {**user, **extra_data}
```

### 1.9 Tuples and sets

```python
# Tuple: ordered, immutable sequence
point = (10, 20)
coordinates = 100, 200  # parentheses optional
single = (1,)           # comma needed for single-element tuple

x, y = point            # unpacking
print(x, y)             # 10 20

# Sets: unordered, unique elements
tags = {"python", "backend", "api"}
tags.add("database")
tags.add("python")      # duplicate, ignored
tags.remove("python")
"api" in tags           # True (fast lookup)

# Set operations
a = {1, 2, 3}
b = {3, 4, 5}
a | b    # {1, 2, 3, 4, 5} (union)
a & b    # {3} (intersection)
a - b    # {1, 2} (difference)
a ^ b    # {1, 2, 4, 5} (symmetric difference)

# Remove duplicates from a list
numbers = [1, 2, 2, 3, 3, 3, 4]
unique = list(set(numbers))  # [1, 2, 3, 4]
```

### 1.10 None

`None` is Python's null value. It represents the absence of a value.

```python
result = None

# Check for None (use 'is', not '==')
if result is None:
    print("No result")

if result is not None:
    print("Has result")

# Common pattern: return None for "not found"
def find_user(user_id):
    # ... search ...
    return None  # not found
```

Always use `is` when comparing to `None`, not `==`. `None` is a singleton.

### 1.11 Functions

```python
# Basic function
def greet(name):
    return f"Hello, {name}"

# Multiple parameters
def create_user(name, email, role="user", active=True):
    return {
        "name": name,
        "email": email,
        "role": role,
        "active": active,
    }

# Call with positional arguments
user = create_user("Ada", "ada@example.com")

# Call with keyword arguments (order doesn't matter)
user = create_user(email="ada@example.com", name="Ada", active=False)

# Variable-length arguments
def sum_all(*args):
    return sum(args)

sum_all(1, 2, 3, 4, 5)  # 15

def print_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_info(name="Ada", age=28, role="admin")

# Type hints (Python 3.5+)
def calculate_total(prices: list[float], tax_rate: float = 0.08) -> float:
    subtotal = sum(prices)
    return subtotal * (1 + tax_rate)

# Functions are first-class objects
def process_data(data, transform):
    return transform(data)

result = process_data("hello", str.upper)  # "HELLO"
result = process_data([1, 2, 3], sum)      # 6

# Lambda functions (small anonymous functions)
sorted_users = sorted(users, key=lambda u: u["name"])
multiply = lambda x, y: x * y
```

### 1.12 Scope and closures

```python
# LEGB rule: Local, Enclosing, Global, Built-in

# Global scope
API_URL = "https://api.example.com"

def outer():
    # Enclosing scope
    outer_var = "outer"

    def inner():
        # Local scope
        local_var = "inner"
        print(outer_var)  # can access enclosing scope

    inner()
    # print(local_var)  # Error: not accessible here

# Modifying variables in different scopes
counter = 0

def increment():
    global counter
    counter += 1

def outer_with_nonlocal():
    count = 0
    def inner():
        nonlocal count
        count += 1
        return count
    return inner

counter_fn = outer_with_nonlocal()
counter_fn()  # 1
counter_fn()  # 2

# Closures: function that remembers its creation environment
def make_multiplier(factor):
    def multiply(number):
        return number * factor
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)
double(5)   # 10
triple(5)   # 15
```

### 1.13 List, dict, and set comprehensions

Comprehensions create collections from iterables in a single expression.

```python
# List comprehension
squares = [x**2 for x in range(10)]

# With condition
even_squares = [x**2 for x in range(10) if x % 2 == 0]

# With if/else
labels = ["even" if x % 2 == 0 else "odd" for x in range(10)]

# Nested loops
pairs = [(x, y) for x in range(3) for y in range(2)]
# [(0, 0), (0, 1), (1, 0), (1, 1), (2, 0), (2, 1)]

# Dict comprehension
word_lengths = {word: len(word) for word in ["hello", "world", "python"]}
# {"hello": 5, "world": 5, "python": 6}

# Set comprehension
unique_lengths = {len(word) for word in ["hello", "world", "python"]}
# {5, 6}

# Generator expression (lazy, uses parentheses)
sum_of_squares = sum(x**2 for x in range(1_000_000))
# Doesn't create a 1M-element list in memory
```

### 1.14 File I/O

```python
# Reading a file
with open("data.txt", "r") as file:
    content = file.read()        # entire file as string

with open("data.txt", "r") as file:
    lines = file.readlines()     # list of lines

with open("data.txt", "r") as file:
    for line in file:            # iterate line by line (memory efficient)
        print(line.strip())

# Writing a file (overwrites)
with open("output.txt", "w") as file:
    file.write("Hello, world\n")
    file.write("Second line\n")

# Appending to a file
with open("log.txt", "a") as file:
    file.write("New log entry\n")

# File modes
# 'r' - read (default)
# 'w' - write (overwrites)
# 'a' - append
# 'rb', 'wb' - binary mode
# 'r+' - read and write

# JSON files
import json

data = {"name": "Ada", "age": 28, "skills": ["Python", "JavaScript"]}

# Write JSON
with open("data.json", "w") as file:
    json.dump(data, file, indent=2)

# Read JSON
with open("data.json", "r") as file:
    loaded = json.load(file)

# JSON string to Python object
json_string = '{"name": "Ada", "age": 28}'
parsed = json.loads(json_string)

# Python object to JSON string
json_string = json.dumps(data, indent=2)
```

The `with` statement ensures the file is properly closed even if an exception occurs. Always use it instead of manually calling `file.close()`.

### 1.15 Error handling

```python
# Basic try/except
try:
    number = int(input("Enter a number: "))
    result = 100 / number
    print(f"Result: {result}")
except ValueError:
    print("That's not a valid number")
except ZeroDivisionError:
    print("Cannot divide by zero")

# Multiple exceptions in one block
try:
    # risky code
    pass
except (ValueError, TypeError) as error:
    print(f"Invalid input: {error}")

# Access the error
try:
    result = 10 / 0
except ZeroDivisionError as error:
    print(f"Error: {error}")  # "Error: division by zero"

# else block (runs if no exception)
try:
    file = open("data.txt")
except FileNotFoundError:
    print("File not found")
else:
    content = file.read()
    file.close()

# finally block (always runs)
try:
    db = connect_to_database()
    db.query("SELECT ...")
except DatabaseError:
    print("Query failed")
finally:
    db.close()  # always close the connection

# Raising exceptions
def validate_email(email):
    if "@" not in email:
        raise ValueError(f"Invalid email: {email}")
    return email.lower()

# Custom exceptions
class ValidationError(Exception):
    def __init__(self, message, field=None):
        self.message = message
        self.field = field
        super().__init__(self.message)

raise ValidationError("Name is required", field="name")
```

### 1.16 The standard library essentials

Python's standard library is extensive. These modules come up constantly in backend work:

```python
# os: operating system interaction
import os

os.getcwd()              # current working directory
os.listdir(".")          # list directory contents
os.path.exists("file.txt")  # check if path exists
os.path.join("dir", "subdir", "file.txt")  # cross-platform path join
os.path.dirname("/path/to/file.txt")       # "/path/to"
os.path.basename("/path/to/file.txt")      # "file.txt"
os.environ.get("HOME")   # environment variables

# pathlib (modern path handling, preferred over os.path)
from pathlib import Path

config_path = Path("config") / "app" / "settings.json"
config_path.exists()
config_path.read_text()
config_path.write_text("content")
for file in Path(".").glob("*.py"):
    print(file)

# datetime: dates and times
from datetime import datetime, timedelta, date

now = datetime.now()
today = date.today()
one_week_ago = now - timedelta(weeks=1)
formatted = now.strftime("%Y-%m-%d %H:%M:%S")
parsed = datetime.strptime("2025-01-15", "%Y-%m-%d")

# collections: specialized containers
from collections import defaultdict, Counter, OrderedDict, deque

# defaultdict: dict with default value for missing keys
word_count = defaultdict(int)
for word in ["a", "b", "a", "c", "b", "a"]:
    word_count[word] += 1

# Counter: count occurrences
counts = Counter(["a", "b", "a", "c", "b", "a"])
counts.most_common(2)  # [("a", 3), ("b", 2)]

# random
import random

random.randint(1, 10)       # random integer 1-10
random.choice(["a", "b"])    # random element
random.shuffle(items)        # shuffle in place

# math
import math

math.ceil(3.14)     # 4
math.floor(3.14)    # 3
math.sqrt(16)       # 4.0

# sys
import sys

sys.argv            # command-line arguments
sys.exit(0)         # exit program
sys.version         # Python version

# time
import time

time.sleep(1)       # pause for 1 second
start = time.time()
# ... do work ...
elapsed = time.time() - start
```

### Exercise 1: Command-line utilities

Build three small command-line programs:

**1. Word counter**

- Read a text file (path provided as command-line argument)
- Count total words, unique words, and top 10 most common words
- Print results formatted nicely

**2. JSON to CSV converter**

- Read a JSON file containing a list of objects with consistent keys
- Write a CSV file with the same data
- Handle missing keys (fill with empty string)

**3. Todo list manager**

- Maintain a todo list in a JSON file
- Commands: add, list, complete, delete (passed as command-line arguments)
- `python todo.py add "Buy groceries"`
- `python todo.py list`
- `python todo.py complete 1`
- `python todo.py delete 2`

### Project 1: File-based CRUD application

Build an application that manages a collection (books, movies, contacts, etc.) stored in a JSON file.

**Requirements:**

- Menu-driven command-line interface
- Create, read, update, and delete records
- Search and filter (by title, date range, category)
- Data persisted to a JSON file
- Input validation with proper error messages
- Separate your code into functions organized by responsibility
- Use type hints on all functions

**Sample interaction:**

```
=== Book Manager ===
1. List all books
2. Add a book
3. Search books
4. Update a book
5. Delete a book
6. Exit

Choose an option: 2

Title: The Pragmatic Programmer
Author: David Thomas
Year: 2019
Category: Software

Book added (ID: 3)
```

## Module 2: Intermediate Python

### 2.1 Object-oriented programming

Python is an object-oriented language. Everything is an object, including integers and functions. You do not need classes for everything, but they are the right tool for modeling real-world entities and organizing larger codebases.

```python
class User:
    # Class attribute (shared across all instances)
    default_role = "user"

    # Constructor
    def __init__(self, name, email, role=None):
        # Instance attributes (unique per instance)
        self.name = name
        self.email = email
        self.role = role or User.default_role
        self.created_at = datetime.now()

    # Instance method
    def promote(self):
        if self.role == "user":
            self.role = "admin"

    # String representation for debugging
    def __repr__(self):
        return f"User(name={self.name!r}, email={self.email!r}, role={self.role!r})"

    # String representation for users (print())
    def __str__(self):
        return f"{self.name} <{self.email}>"

# Creating instances
user1 = User("Ada", "ada@example.com")
user2 = User("Grace", "grace@example.com", role="admin")

print(user1)  # Ada <ada@example.com>
user1.promote()
print(user1.role)  # "admin"
```

#### Special methods (dunder methods)

These let your classes work with Python's built-in operators and functions:

```python
class Money:
    def __init__(self, amount: float, currency: str = "USD"):
        self.amount = amount
        self.currency = currency

    def __add__(self, other):
        if self.currency != other.currency:
            raise ValueError("Cannot add different currencies")
        return Money(self.amount + other.amount, self.currency)

    def __eq__(self, other):
        return self.amount == other.amount and self.currency == other.currency

    def __lt__(self, other):
        return self.amount < other.amount

    def __repr__(self):
        return f"Money({self.amount}, {self.currency!r})"

# Now you can use +, ==, < on Money objects
total = Money(10) + Money(20)
print(total)  # Money(30, 'USD')
print(Money(10) == Money(10))  # True
print(Money(10) < Money(20))   # True
```

Common dunder methods:

| Method | Purpose |
|--------|---------|
| `__init__` | Constructor |
| `__repr__` | Debug string (unambiguous) |
| `__str__` | User-friendly string |
| `__eq__` | Equality (`==`) |
| `__lt__` | Less than (`<`) |
| `__len__` | Length (`len(obj)`) |
| `__getitem__` | Indexing (`obj[key]`) |
| `__setitem__` | Item assignment (`obj[key] = value`) |
| `__contains__` | Membership (`item in obj`) |
| `__iter__` | Iteration (`for item in obj`) |
| `__enter__` / `__exit__` | Context manager (`with obj`) |
| `__call__` | Callable (`obj()`) |

#### Inheritance

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        raise NotImplementedError("Subclass must implement")

class Dog(Animal):
    def speak(self):
        return f"{self.name} says woof"

class Cat(Animal):
    def speak(self):
        return f"{self.name} says meow"

# Polymorphism
animals = [Dog("Rex"), Cat("Whiskers")]
for animal in animals:
    print(animal.speak())

# Checking types
isinstance(dog, Dog)       # True
isinstance(dog, Animal)    # True
issubclass(Dog, Animal)    # True
```

#### Properties

Properties let you control attribute access with getter/setter logic:

```python
class Temperature:
    def __init__(self, celsius=0):
        self._celsius = celsius

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Temperature below absolute zero")
        self._celsius = value

    @property
    def fahrenheit(self):
        return (self._celsius * 9/5) + 32

    @fahrenheit.setter
    def fahrenheit(self, value):
        self.celsius = (value - 32) * 5/9

temp = Temperature(25)
print(temp.celsius)      # 25
print(temp.fahrenheit)   # 77.0
temp.fahrenheit = 32
print(temp.celsius)      # 0.0
temp.celsius = -300      # ValueError
```

#### Class methods and static methods

```python
class User:
    _next_id = 1

    def __init__(self, name, email):
        self.id = User._next_id
        User._next_id += 1
        self.name = name
        self.email = email

    @classmethod
    def from_dict(cls, data):
        """Alternative constructor from a dictionary."""
        return cls(data["name"], data["email"])

    @classmethod
    def from_csv_line(cls, line):
        """Alternative constructor from CSV."""
        name, email = line.strip().split(",")
        return cls(name, email)

    @staticmethod
    def validate_email(email):
        """Utility function related to User but not dependent on instance."""
        return "@" in email and "." in email

# Usage
user = User.from_dict({"name": "Ada", "email": "ada@example.com"})
is_valid = User.validate_email("ada@example.com")
```

`@classmethod` receives the class as the first argument (`cls`). Use it for alternative constructors. `@staticmethod` does not receive class or instance. Use it for utility functions that are logically related to the class but do not need class or instance data.

### 2.2 Iterators and generators

```python
# Iterator protocol
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        self.current -= 1
        return self.current + 1

for num in Countdown(5):
    print(num)  # 5, 4, 3, 2, 1
```

Most of the time you use generators instead of writing iterator classes:

```python
# Generator function (uses yield instead of return)
def countdown(start):
    while start > 0:
        yield start
        start -= 1

for num in countdown(5):
    print(num)  # 5, 4, 3, 2, 1

# Generators are memory-efficient (one value at a time)
def read_large_file(filepath):
    with open(filepath) as f:
        for line in f:
            yield line.strip()

# Generator expression (like list comprehension but lazy)
squares = (x**2 for x in range(1_000_000))
# No list in memory; squares consumed one at a time

# Infinite sequence
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

fib = fibonacci()
[next(fib) for _ in range(10)]  # [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

### 2.3 Decorators

Decorators wrap a function to add behavior before or after it runs. They are functions that take a function and return a new function.

```python
# Basic decorator
def timer(func):
    import time
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        elapsed = time.time() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(1)
    return "done"

# result = "done", prints "slow_function took 1.0000s"

# Decorator with arguments
def retry(max_attempts=3, delay=1):
    import time
    def decorator(func):
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        raise
                    print(f"Attempt {attempt} failed: {e}. Retrying...")
                    time.sleep(delay)
        return wrapper
    return decorator

@retry(max_attempts=3, delay=2)
def flaky_api_call():
    # ...
    pass

# Preserving function metadata
from functools import wraps

def my_decorator(func):
    @wraps(func)  # preserves __name__, __doc__, etc.
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper

# Common use: logging, timing, access control, caching
def require_admin(func):
    @wraps(func)
    def wrapper(user, *args, **kwargs):
        if user.role != "admin":
            raise PermissionError("Admin access required")
        return func(user, *args, **kwargs)
    return wrapper
```

### 2.4 Context managers

Context managers handle setup and teardown. `with` statements use them.

```python
# Using existing context managers
with open("file.txt") as f:
    content = f.read()
# File is automatically closed

# Building a context manager with a class
class DatabaseConnection:
    def __init__(self, dsn):
        self.dsn = dsn
        self.conn = None

    def __enter__(self):
        print("Connecting...")
        self.conn = self._connect()
        return self.conn

    def __exit__(self, exc_type, exc_value, traceback):
        print("Closing...")
        self.conn.close()
        # Return False to propagate exceptions, True to suppress
        return False

    def _connect(self):
        # actual connection logic
        return object()

with DatabaseConnection("postgres://...") as conn:
    # use conn
    pass
# conn is closed automatically

# Building with contextlib (more common)
from contextlib import contextmanager

@contextmanager
def database_connection(dsn):
    print("Connecting...")
    conn = connect(dsn)  # hypothetical
    try:
        yield conn
    finally:
        print("Closing...")
        conn.close()

with database_connection("postgres://...") as conn:
    # use conn
    pass
```

### 2.5 Type hints in depth

Type hints do not affect runtime behavior. They serve as documentation and enable tooling (autocomplete, error detection, mypy):

```python
from typing import Optional, Union, Any, Literal

# Optional = could be None
def find_user(user_id: int) -> Optional[dict]:
    """Returns user dict or None if not found."""
    pass

# Union = one of several types
def process(value: Union[str, int, float]) -> str:
    return str(value)

# In Python 3.10+, use | instead of Union
def process(value: str | int | float) -> str:
    return str(value)

# Any = anything (escape hatch, use sparingly)
def deserialize(data: str) -> Any:
    pass

# Literal = exact values
def set_log_level(level: Literal["DEBUG", "INFO", "WARNING", "ERROR"]) -> None:
    pass

# Type aliases
UserId = int
UserDict = dict[str, Any]
Callback = Callable[[str, int], bool]

# Complex types
def group_by_key(
    items: list[dict[str, Any]],
    key: str,
) -> dict[str, list[dict[str, Any]]]:
    """Group list of dicts by a common key."""
    result: dict[str, list[dict[str, Any]]] = defaultdict(list)
    for item in items:
        result[item[key]].append(item)
    return dict(result)

# TypedDict for dict structures (Python 3.8+)
from typing import TypedDict

class UserDict(TypedDict):
    id: int
    name: str
    email: str
    role: str

def format_user(user: UserDict) -> str:
    return f"{user['name']} <{user['email']}>"

# Protocol: structural subtyping
from typing import Protocol

class Savable(Protocol):
    def save(self) -> None: ...
    def delete(self) -> None: ...

def archive(item: Savable) -> None:
    # Any object with save() and delete() works
    item.save()
```

Install and run `mypy` to check types:

```bash
pip install mypy
mypy my_module.py
```

### 2.6 Working with dates and times

```python
from datetime import datetime, date, timedelta, timezone
import time

# Current time
now = datetime.now()
utc_now = datetime.now(timezone.utc)

# Creating specific datetimes
launch = datetime(2025, 6, 15, 9, 0, 0)
from_timestamp = datetime.fromtimestamp(1700000000)
from_iso = datetime.fromisoformat("2025-01-15T09:00:00+00:00")

# Time deltas
two_weeks = timedelta(weeks=2)
three_days = timedelta(days=3)
hour_and_half = timedelta(hours=1, minutes=30)

deadline = now + two_weeks
since_launch = now - launch

# Formatting
now.strftime("%Y-%m-%d %H:%M:%S")        # "2025-01-15 14:30:00"
now.strftime("%A, %B %d, %Y")            # "Wednesday, January 15, 2025"
now.isoformat()                           # "2025-01-15T14:30:00.123456"

# Parsing
datetime.strptime("2025-01-15", "%Y-%m-%d")
datetime.strptime("Jan 15, 2025", "%b %d, %Y")

# Common format codes
# %Y = 4-digit year (2025)
# %m = month (01-12)
# %d = day (01-31)
# %H = hour (00-23)
# %M = minute (00-59)
# %S = second (00-59)
# %f = microsecond
# %z = UTC offset
# %A = weekday name
# %B = month name

# Timezone handling (use zoneinfo, Python 3.9+)
from zoneinfo import ZoneInfo

pacific = ZoneInfo("America/Los_Angeles")
tokyo = ZoneInfo("Asia/Tokyo")

now_pacific = datetime.now(pacific)
now_tokyo = datetime.now(tokyo)

# Convert between timezones
ny_time = datetime.now(ZoneInfo("America/New_York"))
la_time = ny_time.astimezone(ZoneInfo("America/Los_Angeles"))

# Always store UTC, convert to local for display
```

### 2.7 Logging

Never use `print()` for debugging in real applications. Use the `logging` module:

```python
import logging

# Basic setup
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)

# Get a logger for your module
logger = logging.getLogger(__name__)

# Log levels (increasing severity)
logger.debug("Detailed debug info")
logger.info("Something happened")
logger.warning("Something might be wrong")
logger.error("Something failed")
logger.critical("Application cannot continue")

# Exception logging
try:
    result = 10 / 0
except ZeroDivisionError:
    logger.exception("Failed to calculate result")  # includes traceback

# Configure different handlers
logger = logging.getLogger("api")
logger.setLevel(logging.DEBUG)

# File handler (all messages)
file_handler = logging.FileHandler("api.log")
file_handler.setLevel(logging.DEBUG)

# Console handler (warnings and above)
console_handler = logging.StreamHandler()
console_handler.setLevel(logging.WARNING)

# Formatter
formatter = logging.Formatter(
    "%(asctime)s [%(levelname)s] %(name)s:%(lineno)d: %(message)s"
)
file_handler.setFormatter(formatter)
console_handler.setFormatter(formatter)

logger.addHandler(file_handler)
logger.addHandler(console_handler)
```

Rule of thumb: `DEBUG` for development, `INFO` for production, `WARNING` for recoverable issues, `ERROR` for failures that need attention, `CRITICAL` for show-stoppers.

### 2.8 Configuration management

Hardcoding values in your code creates problems. Use configuration files:

```python
# Using environment variables (12-factor app style)
import os

DATABASE_URL = os.getenv("DATABASE_URL")
SECRET_KEY = os.getenv("SECRET_KEY")
DEBUG = os.getenv("DEBUG", "false").lower() == "true"
PORT = int(os.getenv("PORT", "8000"))

# Using python-dotenv for local development
# .env file (never commit to git)
"""
DATABASE_URL=postgresql://user:pass@localhost/dbname
SECRET_KEY=dev-secret-key
DEBUG=true
"""

from dotenv import load_dotenv
load_dotenv()  # loads .env into environment

# Using TOML files (Python 3.11+ has tomllib)
# config.toml
"""
[app]
name = "My API"
version = "1.0.0"

[server]
host = "0.0.0.0"
port = 8000
workers = 4

[database]
url = "postgresql://user:pass@localhost/dbname"
pool_size = 10
"""

import tomllib  # Python 3.11+
# or: import tomli as tomllib  # pip install tomli for older Python

with open("config.toml", "rb") as f:
    config = tomllib.load(f)

print(config["server"]["port"])  # 8000
```

### 2.9 Testing

```python
# Using pytest (pip install pytest)
# test_math_utils.py
import pytest
from math_utils import add, divide

def test_add_positive_numbers():
    assert add(2, 3) == 5

def test_add_negative_numbers():
    assert add(-1, -2) == -3

def test_add_with_zero():
    assert add(5, 0) == 5

def test_divide_by_zero_raises():
    with pytest.raises(ValueError, match="Cannot divide by zero"):
        divide(10, 0)

# Parametrized tests (same test, multiple inputs)
@pytest.mark.parametrize("a,b,expected", [
    (2, 3, 5),
    (-1, -1, -2),
    (0, 0, 0),
    (100, 200, 300),
])
def test_add_parametrized(a, b, expected):
    assert add(a, b) == expected

# Fixtures (setup and teardown)
@pytest.fixture
def sample_users():
    """Create test data. Fresh for each test."""
    return [
        {"id": 1, "name": "Ada", "role": "admin"},
        {"id": 2, "name": "Grace", "role": "user"},
    ]

def test_filter_admins(sample_users):
    admins = [u for u in sample_users if u["role"] == "admin"]
    assert len(admins) == 1
    assert admins[0]["name"] == "Ada"

# Mocking (isolate unit from dependencies)
from unittest.mock import Mock, patch

def test_send_notification():
    mock_email_service = Mock()
    mock_email_service.send.return_value = {"status": "sent"}

    result = notify_user(mock_email_service, "ada@example.com", "Hello")
    assert result == {"status": "sent"}
    mock_email_service.send.assert_called_once()

@patch("my_module.requests.post")
def test_api_call(mock_post):
    mock_post.return_value.status_code = 201
    mock_post.return_value.json.return_value = {"id": 42}

    result = create_user("Ada")
    assert result == {"id": 42}
```

Run tests:

```bash
pip install pytest
pytest test_math_utils.py -v
pytest test_math_utils.py -v -k "test_add"  # run only tests with "test_add" in name
pytest --cov=my_module  # with coverage (pip install pytest-cov)
```

### 2.10 Virtual environments and dependency management

```bash
# Create virtual environment
python -m venv venv

# Activate
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows

# Install packages
pip install requests
pip install flask

# Freeze current dependencies
pip freeze > requirements.txt

# Install from requirements file
pip install -r requirements.txt

# Upgrade a package
pip install --upgrade requests

# Uninstall
pip uninstall requests

# Check for security vulnerabilities
pip install pip-audit
pip-audit
```

Your `requirements.txt` should pin exact versions for production:

```
flask==3.1.0
requests==2.32.3
psycopg2-binary==2.9.10
gunicorn==23.0.0
```

### Exercise 2: Build a library

Build a Python package for a domain you understand:

**Requirements:**

- At least 3 classes with inheritance
- Properties and dunder methods where appropriate
- Type hints on all public functions and methods
- Custom exceptions for error cases
- Context manager for some resource (database connection, file writer, etc.)
- Logging (not print statements)
- Unit tests with pytest (minimum 80% coverage)
- Configurable via environment variables or config file
- CLI entry point for interacting with the library

**Example domain: a task queue**

- `Task` class with status, priority, retry logic
- `Queue` class that manages tasks (add, get, complete, fail)
- `Worker` class that processes tasks
- `PriorityQueue` subclass that orders by priority
- Persistent storage (JSON or SQLite)
- CLI: `python -m taskqueue add "Process invoice" --priority high`

### Project 2: Data pipeline

Build a command-line data processing pipeline.

**Requirements:**

- Read from one or more data sources (CSV, JSON, API)
- Transform data (clean, filter, aggregate, enrich)
- Write to output format (CSV, JSON, SQLite)
- Configuration via TOML file
- Logging at multiple levels
- Type hints throughout
- Full test suite with pytest
- Error handling: malformed inputs, missing files, API timeouts
- Progress indication for large datasets

**Example pipeline: GitHub issue analyzer**

- Fetch issues from a GitHub repository via API
- Filter by label, date range
- Analyze: response time, issue resolution rate, most active contributors
- Export summary CSV and detailed JSON
- Configurable via config.toml (repo, date range, output format)

## Module 3: Working with data and databases

### 3.1 SQL fundamentals

You need SQL. Every backend stores data in a database, and SQL is how you talk to it.

```sql
-- Create a table
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    role VARCHAR(50) DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert data
INSERT INTO users (name, email, role)
VALUES ('Ada', 'ada@example.com', 'admin');

INSERT INTO users (name, email)
VALUES
    ('Grace', 'grace@example.com'),
    ('Alan', 'alan@example.com');

-- Query data
SELECT * FROM users;

SELECT name, email FROM users WHERE role = 'admin';

SELECT * FROM users
WHERE created_at >= '2025-01-01'
ORDER BY created_at DESC
LIMIT 10;

-- Update data
UPDATE users SET role = 'admin' WHERE id = 2;

-- Delete data
DELETE FROM users WHERE id = 3;

-- Aggregate functions
SELECT role, COUNT(*) as count
FROM users
GROUP BY role;

SELECT role, COUNT(*) as count
FROM users
GROUP BY role
HAVING COUNT(*) > 1;

-- Joins
CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    title VARCHAR(255) NOT NULL,
    body TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Inner join: only matching rows
SELECT users.name, posts.title
FROM users
JOIN posts ON users.id = posts.user_id;

-- Left join: all users, even those without posts
SELECT users.name, posts.title
FROM users
LEFT JOIN posts ON users.id = posts.user_id;

-- Indexing (makes queries faster)
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_posts_created ON posts(created_at);

-- Transactions
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
-- If anything fails: ROLLBACK;
```

### 3.2 SQLite

SQLite is a file-based SQL database. It requires no server setup and is built into Python. Good for prototyping, testing, and applications where concurrent writes are low.

```python
import sqlite3

# Connect (creates file if it doesn't exist)
conn = sqlite3.connect("app.db")

# Enable row factory for dict-like access
conn.row_factory = sqlite3.Row

# Create a cursor
cursor = conn.cursor()

# Create table
cursor.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT UNIQUE NOT NULL,
        role TEXT DEFAULT 'user',
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    )
""")

# Insert (use parameters to prevent SQL injection)
cursor.execute(
    "INSERT INTO users (name, email, role) VALUES (?, ?, ?)",
    ("Ada", "ada@example.com", "admin")
)

# Insert many
users = [
    ("Grace", "grace@example.com", "user"),
    ("Alan", "alan@example.com", "user"),
]
cursor.executemany(
    "INSERT INTO users (name, email, role) VALUES (?, ?, ?)",
    users
)

# Query
cursor.execute("SELECT * FROM users WHERE role = ?", ("user",))
rows = cursor.fetchall()
for row in rows:
    print(row["name"], row["email"])  # dict-like access

# Single row
cursor.execute("SELECT * FROM users WHERE id = ?", (1,))
user = cursor.fetchone()

# Scalar value
cursor.execute("SELECT COUNT(*) FROM users")
count = cursor.fetchone()[0]

# Update
cursor.execute(
    "UPDATE users SET role = ? WHERE id = ?",
    ("admin", 2)
)

# Delete
cursor.execute("DELETE FROM users WHERE id = ?", (3,))

# Commit changes
conn.commit()

# Close
conn.close()

# Using as context manager (auto-commits, auto-closes)
with sqlite3.connect("app.db") as conn:
    conn.row_factory = sqlite3.Row
    conn.execute("INSERT INTO users (name, email) VALUES (?, ?)", ("Test", "test@example.com"))
    # auto-commits on exit
```

**SQLite quirks to know:**

- Single writer at a time (writes lock the database)
- Type system is flexible (you can store a string in an INTEGER column)
- Good for: prototypes, embedded apps, single-user tools, testing
- Not ideal for: high-concurrency web apps, multi-server deployments

### 3.3 PostgreSQL with psycopg

PostgreSQL is the go-to relational database for web backends. It handles concurrency, has a rich type system, and supports JSON.

```bash
# Install PostgreSQL (macOS)
brew install postgresql@16
brew services start postgresql@16

# Install PostgreSQL (Ubuntu)
sudo apt install postgresql postgresql-client

# Create a database
createdb myapp

# Install Python driver
pip install psycopg[binary]
```

```python
import psycopg
from psycopg.rows import dict_row

# Connect
conn = psycopg.connect(
    host="localhost",
    port=5432,
    dbname="myapp",
    user="postgres",
    password="postgres",
    row_factory=dict_row,
)

# Or use connection string
conn = psycopg.connect(
    "postgresql://postgres:postgres@localhost:5432/myapp",
    row_factory=dict_row,
)

# Using as context manager
with conn.cursor() as cur:
    # Create table
    cur.execute("""
        CREATE TABLE IF NOT EXISTS products (
            id SERIAL PRIMARY KEY,
            name VARCHAR(255) NOT NULL,
            price DECIMAL(10, 2) NOT NULL CHECK (price >= 0),
            category VARCHAR(100),
            tags TEXT[],
            metadata JSONB,
            created_at TIMESTAMPTZ DEFAULT NOW()
        )
    """)

    # Insert with parameters
    cur.execute(
        """
        INSERT INTO products (name, price, category, tags, metadata)
        VALUES (%(name)s, %(price)s, %(category)s, %(tags)s, %(metadata)s)
        RETURNING id
        """,
        {
            "name": "Wireless Keyboard",
            "price": 79.99,
            "category": "Electronics",
            "tags": ["keyboard", "wireless", "bluetooth"],
            "metadata": {"brand": "KeyCorp", "model": "K-3000"},
        },
    )
    product_id = cur.fetchone()["id"]

    # Query
    cur.execute("SELECT * FROM products WHERE category = %s", ("Electronics",))
    products = cur.fetchall()

    # JSON queries
    cur.execute(
        "SELECT * FROM products WHERE metadata->>'brand' = %s",
        ("KeyCorp",),
    )

    # Array queries
    cur.execute(
        "SELECT * FROM products WHERE %s = ANY(tags)",
        ("wireless",),
    )

    conn.commit()
```

### 3.4 Connection pooling

Creating a new database connection for every request is slow. Use a connection pool:

```python
from psycopg_pool import ConnectionPool

# Create pool
pool = ConnectionPool(
    "postgresql://postgres:postgres@localhost:5432/myapp",
    min_size=2,
    max_size=10,
    max_idle=300,  # seconds before idle connection is closed
)

# Use a connection from the pool
with pool.connection() as conn:
    with conn.cursor() as cur:
        cur.execute("SELECT * FROM users")
        users = cur.fetchall()
    # Connection returned to pool automatically

# Close pool when shutting down
pool.close()
```

### 3.5 SQLAlchemy (ORM)

SQLAlchemy is the standard Python ORM. It has two layers: Core (SQL abstraction) and ORM (Python-object-to-database-table mapping).

```bash
pip install sqlalchemy psycopg2-binary
```

**Setup:**

```python
from sqlalchemy import create_engine, Column, Integer, String, Float, DateTime, ForeignKey, Text
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship, Session
from datetime import datetime

# Engine
engine = create_engine(
    "postgresql+psycopg2://postgres:postgres@localhost:5432/myapp",
    echo=False,  # Set True to see SQL
)

# Base class
class Base(DeclarativeBase):
    pass

# Models
class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100), nullable=False)
    email: Mapped[str] = mapped_column(String(255), unique=True, nullable=False)
    role: Mapped[str] = mapped_column(String(50), default="user")
    created_at: Mapped[datetime] = mapped_column(default=datetime.utcnow)

    # Relationship
    posts: Mapped[list["Post"]] = relationship(back_populates="author", cascade="all, delete-orphan")

class Post(Base):
    __tablename__ = "posts"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(255), nullable=False)
    body: Mapped[str] = mapped_column(Text, nullable=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"), nullable=False)
    created_at: Mapped[datetime] = mapped_column(default=datetime.utcnow)

    author: Mapped["User"] = relationship(back_populates="posts")

# Create all tables
Base.metadata.create_all(engine)
```

**CRUD operations:**

```python
# Session factory
from sqlalchemy.orm import sessionmaker
SessionLocal = sessionmaker(bind=engine)

def get_db():
    """Dependency for getting database sessions."""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# Create
with SessionLocal() as session:
    user = User(name="Ada", email="ada@example.com", role="admin")
    session.add(user)
    session.commit()
    session.refresh(user)
    print(user.id)  # populated after commit

# Read
with SessionLocal() as session:
    # By primary key
    user = session.get(User, 1)

    # Filter
    admins = session.query(User).filter(User.role == "admin").all()

    # Filter with conditions
    from sqlalchemy import and_, or_
    results = session.query(User).filter(
        and_(
            User.role == "user",
            User.created_at >= datetime(2025, 1, 1)
        )
    ).all()

    # First or None
    user = session.query(User).filter(User.email == "ada@example.com").first()

# Update
with SessionLocal() as session:
    user = session.get(User, 1)
    user.role = "admin"
    session.commit()

# Delete
with SessionLocal() as session:
    user = session.get(User, 3)
    session.delete(user)
    session.commit()

# Using relationships
with SessionLocal() as session:
    # Create user with posts
    user = User(name="Grace", email="grace@example.com")
    user.posts = [
        Post(title="First post", body="Hello world"),
        Post(title="Second post", body="Another day"),
    ]
    session.add(user)
    session.commit()

    # Query with eager loading (avoid N+1)
    from sqlalchemy.orm import joinedload
    user = session.query(User).options(joinedload(User.posts)).filter(User.id == 1).first()
    print([post.title for post in user.posts])  # no extra queries
```

### 3.6 Database migrations with Alembic

Schema changes need to be versioned. Alembic handles this:

```bash
pip install alembic
alembic init migrations
```

Edit `alembic.ini` to set your database URL, then edit `migrations/env.py` to import your models:

```python
# migrations/env.py
from myapp.models import Base
target_metadata = Base.metadata
```

```bash
# Create a migration after changing models
alembic revision --autogenerate -m "add users table"

# Apply migrations
alembic upgrade head

# Rollback one migration
alembic downgrade -1

# See current state
alembic current

# See migration history
alembic history
```

### 3.7 Redis

Redis is an in-memory data store used for caching, sessions, rate limiting, and message queues.

```bash
pip install redis
```

```python
import redis

# Connect
r = redis.Redis(host="localhost", port=6379, db=0, decode_responses=True)

# String operations
r.set("user:1:name", "Ada")
r.setex("session:abc", 3600, "user_data")  # with expiry (seconds)
name = r.get("user:1:name")

# Increment (atomic)
r.incr("page_views")
r.incrby("page_views", 10)

# Lists (queues)
r.lpush("task_queue", "task1", "task2")  # push to left
task = r.rpop("task_queue")              # pop from right (FIFO)

# Hashes (objects)
r.hset("user:1", mapping={"name": "Ada", "email": "ada@example.com"})
name = r.hget("user:1", "name")
all_fields = r.hgetall("user:1")

# Sets (unique collections)
r.sadd("tags:post:1", "python", "redis", "backend")
tags = r.smembers("tags:post:1")
is_tagged = r.sismember("tags:post:1", "python")

# Sorted sets (ranked collections)
r.zadd("leaderboard", {"ada": 100, "grace": 85, "alan": 92})
top = r.zrevrange("leaderboard", 0, 2, withscores=True)
rank = r.zrevrank("leaderboard", "ada")

# Caching pattern
def get_user(user_id):
    cache_key = f"user:{user_id}"
    cached = r.get(cache_key)
    if cached:
        return json.loads(cached)

    user = db.get_user(user_id)  # expensive operation
    r.setex(cache_key, 300, json.dumps(user))  # cache for 5 minutes
    return user

# Distributed locking
lock = r.lock("resource_lock", timeout=10)
if lock.acquire(blocking=False):
    try:
        # do exclusive work
        pass
    finally:
        lock.release()
```

### 3.8 Environment variables and secrets

```python
import os
from pathlib import Path
from dotenv import load_dotenv

# Load .env file if it exists (development only)
env_path = Path(".env")
if env_path.exists():
    load_dotenv(env_path)

class Settings:
    """Application settings from environment variables."""

    # App
    APP_NAME: str = os.getenv("APP_NAME", "My API")
    DEBUG: bool = os.getenv("DEBUG", "false").lower() == "true"
    PORT: int = int(os.getenv("PORT", "8000"))

    # Database
    DATABASE_URL: str = os.getenv("DATABASE_URL", "sqlite:///app.db")

    # Redis
    REDIS_URL: str = os.getenv("REDIS_URL", "redis://localhost:6379/0")

    # Security
    SECRET_KEY: str = os.getenv("SECRET_KEY", "")
    ACCESS_TOKEN_EXPIRE_MINUTES: int = int(os.getenv("ACCESS_TOKEN_EXPIRE", "30"))

    # External APIs
    SENDGRID_API_KEY: str = os.getenv("SENDGRID_API_KEY", "")
    AWS_ACCESS_KEY_ID: str = os.getenv("AWS_ACCESS_KEY_ID", "")
    AWS_SECRET_ACCESS_KEY: str = os.getenv("AWS_SECRET_ACCESS_KEY", "")

    def __post_init__(self):
        if not self.SECRET_KEY and not self.DEBUG:
            raise ValueError("SECRET_KEY must be set in production")

settings = Settings()
```

### Exercise 3: Database-backed application

Build a CLI application that uses a real database:

**Requirements:**

- SQLAlchemy models for at least 3 related entities
- Full CRUD operations through a command-line interface
- Database migrations with Alembic
- Connection pooling (if using PostgreSQL)
- Caching layer with Redis
- Configuration via environment variables
- Proper error handling and validation
- Unit tests with a test database

**Example: blog engine**

- Users (name, email, role)
- Posts (title, body, published_at, user_id)
- Comments (body, user_id, post_id)
- CLI: create users, write posts, add comments, list with filters
- Cache popular posts in Redis

### Project 3: E-commerce data model

Design and implement the data layer for an e-commerce platform.

**Entities:**

- Products (name, description, price, stock, category, tags)
- Users (name, email, password_hash, role)
- Orders (user_id, status, total, shipping_address)
- OrderItems (order_id, product_id, quantity, unit_price)
- Reviews (user_id, product_id, rating, comment)

**Requirements:**

- SQLAlchemy models with proper relationships and constraints
- Alembic migrations
- Repository pattern (classes that encapsulate database operations)
- Seed script that populates the database with realistic test data
- CLI for querying: top products, order history, revenue by category
- Redis caching for product catalog
- Full test suite with a test database
- Data validation (prices cannot be negative, emails must be unique, etc.)

## Module 4: Web frameworks and APIs

### 4.1 HTTP fundamentals

A backend developer needs to understand HTTP. Every API interaction is HTTP.

**Request structure:**

```
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer eyJhbGciOi...
Accept: application/json

{"name": "Ada", "email": "ada@example.com"}
```

**Response structure:**

```
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/42

{"id": 42, "name": "Ada", "email": "ada@example.com"}
```

**Common HTTP methods:**

| Method | Purpose | Safe | Idempotent |
|--------|---------|------|------------|
| GET | Retrieve a resource | Yes | Yes |
| POST | Create a resource | No | No |
| PUT | Replace a resource | No | Yes |
| PATCH | Partially update a resource | No | No |
| DELETE | Remove a resource | No | Yes |
| HEAD | Get headers only (like GET without body) | Yes | Yes |
| OPTIONS | Get supported methods | Yes | Yes |

**Common status codes:**

| Code | Meaning | When to use |
|------|---------|-------------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 301 | Moved Permanently | URL has changed permanently |
| 302 | Found | Temporary redirect |
| 400 | Bad Request | Invalid input (malformed JSON, missing fields) |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Authenticated but not allowed |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Resource state conflict (duplicate, version mismatch) |
| 422 | Unprocessable Entity | Validation error |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server error |
| 502 | Bad Gateway | Upstream server error |
| 503 | Service Unavailable | Server overloaded or in maintenance |

**Common headers:**

| Header | Purpose |
|--------|---------|
| `Content-Type` | Format of request/response body (`application/json`) |
| `Authorization` | Authentication credentials (`Bearer <token>`) |
| `Accept` | Formats client accepts (`application/json`) |
| `User-Agent` | Client application identifier |
| `X-Request-ID` | Request tracing across services |
| `Cache-Control` | Caching directives |
| `ETag` | Resource version for caching/conflict detection |
| `Location` | URL of newly created resource |
| `Retry-After` | When to retry (used with 429/503) |

### 4.2 REST API design principles

**Resource-oriented URLs:**

```
GET    /api/users          # List users
POST   /api/users          # Create user
GET    /api/users/42       # Get user 42
PUT    /api/users/42       # Replace user 42
PATCH  /api/users/42       # Update user 42
DELETE /api/users/42       # Delete user 42

GET    /api/users/42/posts # Get posts by user 42
```

**Query parameters for filtering, sorting, pagination:**

```
GET /api/users?role=admin&sort=-created_at&page=2&limit=20
GET /api/products?category=electronics&min_price=100&max_price=500&q=keyboard
```

**Consistent response format:**

```json
// Success (single resource)
{
  "data": {
    "id": 42,
    "name": "Ada",
    "email": "ada@example.com"
  }
}

// Success (list)
{
  "data": [
    {"id": 42, "name": "Ada"},
    {"id": 43, "name": "Grace"}
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 2,
    "pages": 1
  }
}

// Error
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": [
      {"field": "email", "message": "Invalid email format"}
    ]
  }
}
```

### 4.3 FastAPI

FastAPI is the modern Python web framework. It is fast, uses type hints for validation and documentation, and has built-in async support.

```bash
pip install fastapi uvicorn[standard]
```

```python
# main.py
from fastapi import FastAPI, HTTPException, Query, Path, Depends, status
from pydantic import BaseModel, EmailStr, Field
from typing import Optional
from datetime import datetime

app = FastAPI(
    title="User API",
    description="A simple user management API",
    version="1.0.0",
)

# Pydantic models
class UserCreate(BaseModel):
    name: str = Field(min_length=2, max_length=100)
    email: EmailStr
    role: str = Field(default="user", pattern="^(user|admin)$")

class UserUpdate(BaseModel):
    name: Optional[str] = Field(None, min_length=2, max_length=100)
    email: Optional[EmailStr] = None
    role: Optional[str] = Field(None, pattern="^(user|admin)$")

class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    role: str
    created_at: datetime

# In-memory storage (replace with database)
users: dict[int, dict] = {}
next_id = 1

@app.get("/api/users", response_model=list[UserResponse])
async def list_users(
    role: Optional[str] = Query(None, description="Filter by role"),
    limit: int = Query(20, ge=1, le=100),
    offset: int = Query(0, ge=0),
):
    result = list(users.values())
    if role:
        result = [u for u in result if u["role"] == role]
    return result[offset:offset + limit]

@app.post("/api/users", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def create_user(user: UserCreate):
    global next_id

    # Check for duplicate email
    if any(u["email"] == user.email for u in users.values()):
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail="A user with this email already exists",
        )

    new_user = {
        "id": next_id,
        "name": user.name,
        "email": user.email,
        "role": user.role,
        "created_at": datetime.utcnow(),
    }
    users[next_id] = new_user
    next_id += 1
    return new_user

@app.get("/api/users/{user_id}", response_model=UserResponse)
async def get_user(user_id: int = Path(ge=1)):
    if user_id not in users:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="User not found")
    return users[user_id]

@app.patch("/api/users/{user_id}", response_model=UserResponse)
async def update_user(user_id: int, update: UserUpdate):
    if user_id not in users:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="User not found")

    user = users[user_id]
    update_data = update.model_dump(exclude_unset=True)

    # Check email uniqueness
    if "email" in update_data and update_data["email"] != user["email"]:
        if any(u["email"] == update_data["email"] for u in users.values()):
            raise HTTPException(
                status_code=status.HTTP_409_CONFLICT,
                detail="Email already in use",
            )

    user.update(update_data)
    return user

@app.delete("/api/users/{user_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_user(user_id: int):
    if user_id not in users:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="User not found")
    del users[user_id]
```

Run it:

```bash
uvicorn main:app --reload
```

Open <http://localhost:8000/docs> for the auto-generated Swagger documentation. Every endpoint is documented, and you can test API calls directly from the browser.

### 4.4 Dependency injection in FastAPI

Dependencies handle cross-cutting concerns: database sessions, authentication, configuration:

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

# Database dependency
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# Config dependency
def get_settings():
    return Settings()

# Authentication dependency
security = HTTPBearer()

def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: Session = Depends(get_db),
) -> User:
    token = credentials.credentials
    user_id = decode_token(token)  # verify JWT
    if user_id is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired token",
        )
    user = db.query(User).get(user_id)
    if user is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="User not found",
        )
    return user

# Role-based access
def require_role(role: str):
    def dependency(current_user: User = Depends(get_current_user)):
        if current_user.role != role:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Requires {role} role",
            )
        return current_user
    return dependency

# Using dependencies in routes
@app.get("/api/admin/users")
async def admin_users(
    admin: User = Depends(require_role("admin")),
    db: Session = Depends(get_db),
):
    return db.query(User).all()

@app.post("/api/posts")
async def create_post(
    post: PostCreate,
    current_user: User = Depends(get_current_user),
    db: Session = Depends(get_db),
):
    new_post = Post(**post.model_dump(), user_id=current_user.id)
    db.add(new_post)
    db.commit()
    db.refresh(new_post)
    return new_post
```

### 4.5 Middleware

Middleware runs before and after every request:

```python
import time
import logging
from fastapi import Request

logger = logging.getLogger(__name__)

# Timing middleware
@app.middleware("http")
async def add_process_time_header(request: Request, call_next):
    start_time = time.time()
    response = await call_next(request)
    process_time = time.time() - start_time
    response.headers["X-Process-Time"] = str(process_time)
    return response

# Request logging middleware
@app.middleware("http")
async def log_requests(request: Request, call_next):
    logger.info(f"{request.method} {request.url.path}")

    try:
        response = await call_next(request)
        logger.info(f"{request.method} {request.url.path} -> {response.status_code}")
        return response
    except Exception as e:
        logger.exception(f"{request.method} {request.url.path} failed")
        raise

# CORS middleware
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000", "https://myapp.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### 4.6 Background tasks

For work that should not block the response:

```python
from fastapi import BackgroundTasks

def send_welcome_email(email: str, name: str):
    # Simulate sending email (5 seconds)
    import time
    time.sleep(5)
    logger.info(f"Welcome email sent to {email}")

@app.post("/api/users")
async def create_user(
    user: UserCreate,
    background_tasks: BackgroundTasks,
):
    # Create user...
    new_user = create_user_in_db(user)

    # Schedule background task
    background_tasks.add_task(send_welcome_email, new_user.email, new_user.name)

    return new_user  # Response returns immediately
```

For more complex background processing, use Celery or RQ with Redis.

### 4.7 File uploads

```python
from fastapi import UploadFile, File
import shutil
from pathlib import Path

UPLOAD_DIR = Path("uploads")
UPLOAD_DIR.mkdir(exist_ok=True)

@app.post("/api/upload")
async def upload_file(file: UploadFile = File(...)):
    # Validate file type
    allowed_types = ["image/jpeg", "image/png", "application/pdf"]
    if file.content_type not in allowed_types:
        raise HTTPException(
            status_code=400,
            detail=f"File type {file.content_type} not allowed",
        )

    # Validate size (10MB limit)
    contents = await file.read()
    if len(contents) > 10 * 1024 * 1024:
        raise HTTPException(status_code=400, detail="File too large")

    # Save file
    file_path = UPLOAD_DIR / f"{uuid.uuid4()}_{file.filename}"
    with open(file_path, "wb") as f:
        f.write(contents)

    return {"filename": file.filename, "path": str(file_path), "size": len(contents)}
```

### 4.8 Authentication and authorization

**Password hashing:**

```python
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)
```

**JWT tokens:**

```bash
pip install python-jose[cryptography]
```

```python
from jose import JWTError, jwt
from datetime import datetime, timedelta

SECRET_KEY = settings.SECRET_KEY
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

def create_access_token(data: dict, expires_delta: timedelta | None = None) -> str:
    to_encode = data.copy()
    expire = datetime.utcnow() + (expires_delta or timedelta(minutes=15))
    to_encode.update({"exp": expire, "iat": datetime.utcnow()})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

def decode_access_token(token: str) -> dict | None:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return payload
    except JWTError:
        return None

# Login endpoint
class LoginRequest(BaseModel):
    email: EmailStr
    password: str

class TokenResponse(BaseModel):
    access_token: str
    token_type: str = "bearer"

@app.post("/api/auth/login", response_model=TokenResponse)
async def login(credentials: LoginRequest, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.email == credentials.email).first()

    if not user or not verify_password(credentials.password, user.password_hash):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid email or password",
        )

    access_token = create_access_token(
        data={"sub": str(user.id), "role": user.role},
        expires_delta=timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES),
    )

    return {"access_token": access_token}
```

### 4.9 Request validation with Pydantic

Pydantic is FastAPI's data validation backbone:

```python
from pydantic import BaseModel, Field, EmailStr, field_validator, model_validator
from typing import Optional
from datetime import date

class OrderCreate(BaseModel):
    items: list["OrderItemCreate"]
    shipping_address: str = Field(min_length=10, max_length=500)
    coupon_code: Optional[str] = Field(None, max_length=20)

    @field_validator("shipping_address")
    @classmethod
    def validate_shipping_address(cls, v):
        if len(v.strip()) < 10:
            raise ValueError("Shipping address is too short")
        return v.strip()

    @model_validator(mode="after")
    def validate_items_not_empty(self):
        if not self.items:
            raise ValueError("Order must contain at least one item")
        return self

    @model_validator(mode="after")
    def validate_total(self):
        total = sum(item.price * item.quantity for item in self.items)
        if total <= 0:
            raise ValueError("Order total must be positive")
        return self

class OrderItemCreate(BaseModel):
    product_id: int
    quantity: int = Field(gt=0, le=100)
    price: float = Field(gt=0)

# Nested models
class PostResponse(BaseModel):
    id: int
    title: str
    body: str
    author: "UserSummary"
    comment_count: int = 0

class UserSummary(BaseModel):
    id: int
    name: str
```

### 4.10 Error handling

```python
from fastapi import Request
from fastapi.responses import JSONResponse

class AppException(Exception):
    def __init__(self, status_code: int, detail: str, code: str = "ERROR"):
        self.status_code = status_code
        self.detail = detail
        self.code = code

class NotFoundError(AppException):
    def __init__(self, resource: str, identifier):
        super().__init__(
            status_code=404,
            detail=f"{resource} with id {identifier} not found",
            code="NOT_FOUND",
        )

class ValidationError(AppException):
    def __init__(self, detail: str):
        super().__init__(status_code=422, detail=detail, code="VALIDATION_ERROR")

@app.exception_handler(AppException)
async def app_exception_handler(request: Request, exc: AppException):
    return JSONResponse(
        status_code=exc.status_code,
        content={
            "error": {
                "code": exc.code,
                "message": exc.detail,
            }
        },
    )

@app.exception_handler(Exception)
async def unhandled_exception_handler(request: Request, exc: Exception):
    logger.exception("Unhandled exception")
    return JSONResponse(
        status_code=500,
        content={
            "error": {
                "code": "INTERNAL_ERROR",
                "message": "An unexpected error occurred",
            }
        },
    )

# Usage in routes
@app.get("/api/products/{product_id}")
async def get_product(product_id: int, db: Session = Depends(get_db)):
    product = db.query(Product).get(product_id)
    if product is None:
        raise NotFoundError("Product", product_id)
    return product
```

### 4.11 Testing APIs

```python
from fastapi.testclient import TestClient
from main import app
import pytest

client = TestClient(app)

def test_create_user():
    response = client.post(
        "/api/users",
        json={"name": "Ada", "email": "ada@example.com"},
    )
    assert response.status_code == 201
    data = response.json()
    assert data["name"] == "Ada"
    assert data["id"] is not None

def test_create_user_duplicate_email():
    client.post("/api/users", json={"name": "Ada", "email": "ada@example.com"})
    response = client.post(
        "/api/users",
        json={"name": "Grace", "email": "ada@example.com"},
    )
    assert response.status_code == 409

def test_get_nonexistent_user():
    response = client.get("/api/users/9999")
    assert response.status_code == 404

@pytest.mark.parametrize("invalid_data,expected_detail", [
    ({"name": "A", "email": "bad"}, None),  # validation error
    ({"name": "Ada"}, "field required"),    # missing email
    ({"email": "a@b.com"}, "field required"), # missing name
])
def test_create_user_validation(invalid_data, expected_detail):
    response = client.post("/api/users", json=invalid_data)
    assert response.status_code == 422
    if expected_detail:
        assert expected_detail in str(response.json())

# Testing authenticated endpoints
def test_admin_endpoint():
    # Create user and get token first
    token = get_admin_token()
    response = client.get(
        "/api/admin/users",
        headers={"Authorization": f"Bearer {token}"},
    )
    assert response.status_code == 200
```

### Exercise 4: REST API

Build a REST API for a library system:

**Resources:** Books, Authors, Members, Loans

**Endpoints:**

- Full CRUD for books and authors
- Search books by title, author, ISBN, category
- Member registration with email verification (stub)
- Check out and return books
- List overdue loans
- Member borrowing history

**Requirements:**

- FastAPI with proper Pydantic models
- SQLAlchemy with PostgreSQL (or SQLite for simplicity)
- Proper HTTP status codes
- Input validation with meaningful error messages
- Pagination on list endpoints
- Filtering and sorting
- Authentication (JWT)
- API documentation (auto-generated by FastAPI)
- Full test suite with TestClient
- Middleware for request logging and timing

### Project 4: Task management API

Build a production-style task management API (think Trello/Jira-lite).

**Features:**

- User registration and login
- Projects (CRUD, members)
- Task boards within projects
- Tasks with status, priority, assignee, due dates, labels
- Comments on tasks
- Activity feed (task created, status changed, etc.)
- Search across all tasks

**Technical requirements:**

- FastAPI with async endpoints
- PostgreSQL with SQLAlchemy async
- Alembic migrations
- JWT authentication with refresh tokens
- Role-based access (project owner, member, viewer)
- Request validation with Pydantic
- Pagination, filtering, sorting on all list endpoints
- Proper error handling
- Background tasks for notifications (stub)
- Redis for caching frequently accessed boards
- Docker Compose for local development (PostgreSQL + Redis + API)
- Rate limiting on auth endpoints
- 90%+ test coverage

## Module 5: Production-ready backends

### 5.1 Application structure

A production FastAPI project should not be a single file. This structure scales:

```
myapp/
├── alembic/
│   ├── versions/
│   └── env.py
├── alembic.ini
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI app creation, middleware, routers
│   ├── config.py            # Settings from environment
│   ├── database.py          # Engine, session, Base
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── project.py
│   │   └── task.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── project.py
│   │   └── task.py
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py          # Dependencies (get_db, get_current_user)
│   │   ├── v1/
│   │   │   ├── __init__.py
│   │   │   ├── router.py    # Combine all v1 routers
│   │   │   ├── users.py
│   │   │   ├── projects.py
│   │   │   └── tasks.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── user_service.py
│   │   ├── project_service.py
│   │   └── task_service.py
│   ├── repositories/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── user_repo.py
│   │   └── task_repo.py
│   └── utils/
│       ├── __init__.py
│       ├── security.py      # Password hashing, JWT
│       └── exceptions.py    # Custom exceptions
├── tests/
│   ├── __init__.py
│   ├── conftest.py          # Fixtures
│   ├── test_users.py
│   ├── test_projects.py
│   └── test_tasks.py
├── .env
├── .env.example
├── pyproject.toml
├── Dockerfile
├── docker-compose.yml
└── README.md
```

**app/main.py:**

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.config import settings
from app.api.v1.router import api_router
from app.database import engine, Base

def create_application() -> FastAPI:
    application = FastAPI(
        title=settings.APP_NAME,
        version="1.0.0",
        docs_url="/docs" if settings.DEBUG else None,  # Hide docs in prod
    )

    # CORS
    application.add_middleware(
        CORSMiddleware,
        allow_origins=settings.ALLOWED_ORIGINS,
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )

    # Include routers
    application.include_router(api_router, prefix="/api/v1")

    return application

app = create_application()

@app.on_event("startup")
async def startup():
    # Create tables (Alembic is better for production)
    Base.metadata.create_all(bind=engine)

@app.get("/health")
async def health_check():
    return {"status": "ok"}
```

### 5.2 Configuration with Pydantic Settings

```python
# app/config.py
from pydantic_settings import BaseSettings
from typing import Optional

class Settings(BaseSettings):
    # Application
    APP_NAME: str = "My API"
    DEBUG: bool = False
    ENVIRONMENT: str = "development"

    # Server
    HOST: str = "0.0.0.0"
    PORT: int = 8000

    # Database
    DATABASE_URL: str

    # Redis
    REDIS_URL: str = "redis://localhost:6379/0"

    # Security
    SECRET_KEY: str
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    REFRESH_TOKEN_EXPIRE_DAYS: int = 7

    # CORS
    ALLOWED_ORIGINS: list[str] = ["http://localhost:3000"]

    # Email (optional)
    SMTP_HOST: Optional[str] = None
    SMTP_PORT: int = 587
    SMTP_USER: Optional[str] = None
    SMTP_PASSWORD: Optional[str] = None

    # Sentry (error tracking)
    SENTRY_DSN: Optional[str] = None

    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"

settings = Settings()
```

### 5.3 Docker and Docker Compose

**Dockerfile:**

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create non-root user
RUN useradd --create-home appuser
USER appuser

# Run the application
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**docker-compose.yml:**

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql+asyncpg://postgres:postgres@db:5432/myapp
      - REDIS_URL=redis://redis:6379/0
      - SECRET_KEY=dev-secret-key-change-in-production
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    volumes:
      - ./app:/app/app  # hot reload in development
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: myapp
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
  redis_data:
```

### 5.4 Environment management

```bash
# Create .env from example
cp .env.example .env

# .env.example (committed to git)
APP_NAME=My API
DEBUG=false
ENVIRONMENT=development
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/myapp
REDIS_URL=redis://localhost:6379/0
SECRET_KEY=change-me-to-a-random-string
ALLOWED_ORIGINS=["http://localhost:3000"]
```

Never commit `.env` to git. Add it to `.gitignore`.

### 5.5 Logging in production

```python
# app/logging_config.py
import logging
import sys

def setup_logging():
    config = {
        "version": 1,
        "disable_existing_loggers": False,
        "formatters": {
            "json": {
                "()": "pythonjsonlogger.jsonlogger.JsonFormatter",
                "format": "%(asctime)s %(name)s %(levelname)s %(message)s",
            },
        },
        "handlers": {
            "stdout": {
                "class": "logging.StreamHandler",
                "stream": sys.stdout,
                "formatter": "json",
            },
        },
        "root": {
            "level": "INFO",
            "handlers": ["stdout"],
        },
        "loggers": {
            "uvicorn": {"level": "INFO"},
            "sqlalchemy": {"level": "WARNING"},
        },
    }

    logging.config.dictConfig(config)

# Call at app startup
setup_logging()
```

For production, structured logging (JSON format) is standard. It lets log aggregators like CloudWatch, Datadog, or ELK parse and search your logs.

### 5.6 Monitoring and observability

```python
# Health check endpoint
@app.get("/health")
async def health(db: Session = Depends(get_db)):
    health_status = {"status": "ok", "checks": {}}

    # Check database
    try:
        db.execute(text("SELECT 1"))
        health_status["checks"]["database"] = "ok"
    except Exception as e:
        health_status["checks"]["database"] = f"error: {e}"
        health_status["status"] = "degraded"

    # Check Redis
    try:
        redis_client.ping()
        health_status["checks"]["redis"] = "ok"
    except Exception as e:
        health_status["checks"]["redis"] = f"error: {e}"
        health_status["status"] = "degraded"

    return health_status

# Prometheus metrics (pip install prometheus-fastapi-instrumentator)
from prometheus_fastapi_instrumentator import Instrumentator

instrumentator = Instrumentator()
instrumentator.instrument(app).expose(app, endpoint="/metrics")
```

### 5.7 Rate limiting

```python
# pip install slowapi
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.post("/api/auth/login")
@limiter.limit("5/minute")
async def login(request: Request, credentials: LoginRequest):
    # Rate limited to 5 attempts per minute per IP
    pass

@app.get("/api/public/data")
@limiter.limit("100/minute")
async def public_data(request: Request):
    pass
```

### 5.8 Async database with SQLAlchemy

For production workloads, use async:

```python
# app/database.py
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
from sqlalchemy.orm import DeclarativeBase

from app.config import settings

engine = create_async_engine(
    settings.DATABASE_URL,
    echo=settings.DEBUG,
    pool_size=10,
    max_overflow=20,
)

async_session = async_sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

class Base(DeclarativeBase):
    pass

async def get_db() -> AsyncSession:
    async with async_session() as session:
        try:
            yield session
        finally:
            await session.close()
```

Then use `async`/`await` in your routes:

```python
@app.get("/api/users")
async def list_users(db: AsyncSession = Depends(get_db)):
    result = await db.execute(select(User).limit(20))
    return result.scalars().all()
```

### 5.9 Deployment

**Using Gunicorn with Uvicorn workers:**

```bash
pip install gunicorn uvicorn[standard]

gunicorn app.main:app \
  --workers 4 \
  --worker-class uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:8000 \
  --access-logfile - \
  --error-logfile -
```

**Systemd service (Linux):**

```
# /etc/systemd/system/myapp.service
[Unit]
Description=My FastAPI Application
After=network.target

[Service]
User=appuser
Group=appuser
WorkingDirectory=/opt/myapp
Environment="PATH=/opt/myapp/venv/bin"
EnvironmentFile=/opt/myapp/.env
ExecStart=/opt/myapp/venv/bin/gunicorn app.main:app \
  --workers 4 \
  --worker-class uvicorn.workers.UvicornWorker \
  --bind 127.0.0.1:8000
Restart=always

[Install]
WantedBy=multi-user.target
```

**Nginx reverse proxy:**

```
# /etc/nginx/sites-available/myapp
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 5.10 Security checklist

Before deploying:

1. **HTTPS** - Always. Use Let's Encrypt or a load balancer that terminates TLS.
2. **Secret key** - Generate with `openssl rand -hex 32`. Never hardcode.
3. **Environment variables** - All secrets from environment, never in code.
4. **CORS** - Lock down to specific origins, not `*`.
5. **Rate limiting** - On auth endpoints, at minimum.
6. **Request size limits** - Set reasonable limits (Nginx `client_max_body_size`, FastAPI middleware).
7. **Dependencies** - Run `pip-audit` regularly for known vulnerabilities.
8. **Headers** - Set security headers: `X-Content-Type-Options`, `X-Frame-Options`, `Content-Security-Policy`, `Strict-Transport-Security`.
9. **Database** - Least privilege principle. Application user should not have DDL permissions in production.
10. **SQL injection** - Use parameterized queries (SQLAlchemy handles this). Never format strings into SQL.

### Exercise 5: Productionize your API

Take the API from Module 4 and make it production-ready:

- Restructure into the layered architecture from section 5.1
- Add Docker and Docker Compose
- Add structured logging
- Add health checks
- Add rate limiting on auth endpoints
- Add proper configuration with Pydantic Settings
- Add database migration support
- Write a README with setup and deployment instructions

### Project 5: Real-time chat backend

Build a backend for a real-time chat application.

**Features:**

- User authentication (register, login, refresh tokens)
- Create and list chat rooms
- Send and receive messages in real-time (WebSockets)
- Typing indicators
- Online/offline status
- Message history with pagination
- File upload (images)
- Unread message counts

**Technical requirements:**

- FastAPI with WebSocket support
- PostgreSQL for persistence
- Redis for pub/sub (broadcasting messages across workers) and presence
- JWT authentication for both HTTP and WebSocket connections
- Proper error handling on WebSocket connections
- Rate limiting
- Docker Compose for all services
- Integration tests that test WebSocket flows

**WebSocket basics with FastAPI:**

```python
from fastapi import WebSocket, WebSocketDisconnect
from typing import dict

class ConnectionManager:
    def __init__(self):
        self.active_connections: dict[int, list[WebSocket]] = defaultdict(list)

    async def connect(self, user_id: int, websocket: WebSocket):
        await websocket.accept()
        self.active_connections[user_id].append(websocket)

    def disconnect(self, user_id: int, websocket: WebSocket):
        self.active_connections[user_id].remove(websocket)

    async def send_personal(self, message: dict, user_id: int):
        for ws in self.active_connections[user_id]:
            await ws.send_json(message)

    async def broadcast_to_room(self, message: dict, room_id: int, exclude_user: int = None):
        # Get users in room, broadcast to all
        pass

manager = ConnectionManager()

@app.websocket("/ws/{room_id}")
async def websocket_endpoint(
    websocket: WebSocket,
    room_id: int,
    token: str = Query(...),
):
    user = verify_websocket_token(token)
    if not user:
        await websocket.close(code=4001)
        return

    await manager.connect(user.id, websocket)

    try:
        while True:
            data = await websocket.receive_json()
            # Process message, save to DB, broadcast
            message = save_message(user.id, room_id, data["content"])
            await manager.broadcast_to_room(message.dict(), room_id)
    except WebSocketDisconnect:
        manager.disconnect(user.id, websocket)
```

## Capstone project

Build a complete, production-ready backend for a **food delivery platform** (simplified).

**Domain:**

- Restaurants (name, cuisine, address, rating, menu)
- Menu items (name, description, price, category, image)
- Users (customers and restaurant owners)
- Orders (items, status, total, delivery address)
- Reviews (rating, comment, restaurant, user)

**Core features:**

- Restaurant search (by cuisine, location, rating, price range)
- User registration and login
- Browse restaurant menus
- Place orders with multiple items
- Order status tracking (confirmed → preparing → out for delivery → delivered)
- Leave reviews after delivery
- Restaurant owners manage their menu and view orders

**API requirements:**

- RESTful API with FastAPI
- PostgreSQL with SQLAlchemy async
- Redis caching for restaurant listings
- JWT authentication
- Role-based access (customer vs. restaurant owner)
- File upload for menu item images
- Background tasks for order status notifications
- Pagination on all list endpoints
- Proper validation and error messages
- Full test suite

**DevOps requirements:**

- Docker Compose for local development
- Dockerfile optimized for production
- Environment-based configuration
- Database migrations with Alembic
- Structured logging
- Health checks
- README with setup instructions

**Stretch goals:**

- WebSocket endpoint for real-time order updates to restaurant owners
- Geolocation-based restaurant search
- Order history with date filtering
- Admin dashboard endpoints
- CI/CD pipeline (GitHub Actions)
- Deploy to a cloud provider (Railway, Render, or a VPS)

## Tools and resources

**Editors:**

- Visual Studio Code (recommended) with Python, Pylance, Black, Ruff extensions
- PyCharm Professional (free for students)
- Zed, Sublime Text

**Python essentials:**

- python.org - official downloads and documentation
- pip - package installer (`pip install`, `pip freeze`, `pip install -r requirements.txt`)
- venv - built-in virtual environments
- Black - code formatter (`pip install black; black .`)
- Ruff - fast linter (`pip install ruff; ruff check .`)
- mypy - static type checker (`pip install mypy; mypy .`)
- pytest - testing framework (`pip install pytest; pytest -v`)

**Development tools:**

- ipython - better interactive Python shell
- httpie or curl - test APIs from command line
- Postman or Insomnia - GUI API client
- pgcli - better PostgreSQL CLI
- TablePlus or DBeaver - GUI database browser
- RedisInsight - Redis GUI
- Docker Desktop - containers for local development

**Reference:**

- docs.python.org - official Python documentation
- fastapi.tiangolo.com - FastAPI docs (excellent)
- docs.sqlalchemy.org - SQLAlchemy docs
- postgresql.org/docs - PostgreSQL docs
- redis.io/docs - Redis docs
- 12factor.net - modern application deployment principles

**Learning resources:**

- Real Python (realpython.com) - tutorials
- TestDriven.io - Django/FastAPI + Docker tutorials
- SQL for Devs (sqlfordevs.com) - database patterns

## What comes next

After this course, you have the foundation for most backend work. Where to go next depends on what you want to build:

**Deepen your Python:**

- Asyncio in depth - understanding the event loop, writing custom async libraries
- CPython internals - memory management, GIL, C extensions
- Type-driven development - mypy strict mode, sum types, discriminated unions

**Other frameworks:**

- Django - batteries-included framework with ORM, admin, auth built in
- Litestar - modern async framework similar to FastAPI
- Flask - minimal framework, good to understand even if you use others

**Infrastructure:**

- AWS, GCP, or Azure - cloud providers
- Kubernetes - container orchestration
- Terraform or Pulumi - infrastructure as code
- GitHub Actions or GitLab CI - continuous integration/deployment
- Datadog, Sentry, Grafana - observability stack

**Architecture:**

- System design - load balancing, caching strategies, database sharding
- Event-driven architecture - message queues (RabbitMQ, Kafka), event sourcing
- CQRS - separating read and write models
- Domain-Driven Design - modeling complex business domains

**Security:**

- OWASP Top 10 - common web vulnerabilities
- OAuth 2.0 / OpenID Connect - authentication protocols
- Cryptography fundamentals - hashing, encryption, signatures

Pick one area and go deep. You do not need to learn everything. Build projects, get feedback, and iterate.
