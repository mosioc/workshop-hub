# C++ and Qt: From Fundamentals to Desktop Applications

A complete course from writing your first C++ program to building professional desktop applications with Qt. Assumes basic programming familiarity (variables, loops, functions) but no prior C++ or Qt experience.

## Table of Contents

1. [How to use this course](#how-to-use-this-course)
2. [Setting up your environment](#setting-up-your-environment)
3. [Module 1: C++ fundamentals](#module-1-c-fundamentals)
4. [Module 2: Intermediate C++](#module-2-intermediate-c)
5. [Module 3: Modern C++ and the standard library](#module-3-modern-c-and-the-standard-library)
6. [Module 4: Qt core](#module-4-qt-core)
7. [Module 5: Qt widgets](#module-5-qt-widgets)
8. [Module 6: Advanced Qt](#module-6-advanced-qt)
9. [Capstone project](#capstone-project)
10. [Tools and resources](#tools-and-resources)
11. [What comes next](#what-comes-next)

## How to use this course

Work through each module in order. Type out every code example and compile it. Reading about C++ is not enough - the compiler is your primary teacher. When you see an error message, read it carefully. C++ error messages are verbose but they contain the answer.

After each section, do the exercise before moving on. At the end of each module, build the project. The projects connect isolated concepts into real programs.

If you get stuck: read the error message again, check cppreference.com, and add print statements. Stuck is part of the process.

## Setting up your environment

### Windows

Install the Qt Online Installer from qt.io. Select Qt 6.7+ with the MSVC 2022 or MinGW kit. The installer includes Qt Creator (the IDE) and the Qt libraries.

During installation, also select CMake under Developer and Designer Tools.

### macOS

```bash
brew install cmake
```

Install Qt via the online installer from qt.io, or:

```bash
brew install qt@6
```

Qt Creator is included with the installer or available separately.

### Linux (Ubuntu/Debian)

```bash
sudo apt install build-essential cmake
sudo apt install qt6-base-dev qt6-tools-dev qt6-tools-dev-tools
sudo apt install qtcreator
```

### Verify your setup

Open Qt Creator. Create a new project: File → New Project → Qt Widgets Application. Accept the defaults and click through the wizard. Click the green Run button. If a blank window appears, your environment works.

### Project structure for this course

```
cpp-qt-course/
  module-1-fundamentals/
  module-2-intermediate/
  module-3-modern-cpp/
  module-4-qt-core/
  module-5-qt-widgets/
  module-6-advanced-qt/
  capstone/
```

For Module 1 through 3, create plain C++ projects (Non-Qt Project → Plain C++ Application). Starting with Module 4, use Qt Widgets Application projects.

## Module 1: C++ fundamentals

C++ is a compiled, statically typed language that gives you direct control over memory. It compiles to native machine code. The language has two major eras: classical C++ (C++98/03) and modern C++ (C++11 through C++23). This course teaches modern C++ first, then shows the older patterns so you can read existing code.

### 1.1 Your first C++ program

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, world\n";
    return 0;
}
```

Line by line:

- `#include <iostream>` brings in the standard I/O library. `#include` is a preprocessor directive that copies the contents of a header file into your source file before compilation.
- `int main()` is the entry point. Every C++ program starts here. It returns an integer to the operating system (0 means success).
- `std::cout` is the standard output stream. The `<<` operator sends data to it.
- `\n` is a newline character. You can also use `std::endl` but `\n` is preferred because `std::endl` also flushes the output buffer, which is often unnecessary.

Compile and run (from Qt Creator: Build → Run, or from terminal):

```bash
g++ -std=c++20 -o hello hello.cpp
./hello
```

### 1.2 Variables and fundamental types

C++ is statically typed. Every variable has a type that is fixed at compile time.

```cpp
#include <iostream>
#include <string>

int main() {
    // Integer types
    int count = 42;                    // at least 16 bits, typically 32
    long big = 1000000L;               // at least 32 bits
    long long huge = 10000000000LL;    // at least 64 bits
    short small = 32000;               // at least 16 bits

    // Unsigned versions (no negative values, wrap around)
    unsigned int positive = 42u;
    size_t array_index = 0;            // unsigned, used for sizes and indices

    // Fixed-width integers (include <cstdint>)
    int32_t exact_32 = 0;              // exactly 32 bits
    uint64_t exact_64 = 0;             // exactly 64 bits, unsigned

    // Floating point
    float single = 3.14f;              // single precision
    double precise = 3.14159265359;    // double precision (preferred default)
    long double extended = 3.14L;

    // Boolean
    bool is_active = true;             // true or false

    // Character
    char letter = 'A';                 // single character, 1 byte

    // String (from <string> header)
    std::string name = "Ada";

    // Auto type deduction
    auto inferred = 42;                // int
    auto inferred_float = 3.14;        // double
    auto inferred_string = std::string("hello");

    return 0;
}
```

**Key differences from other languages:**

- Integer sizes are platform-dependent (except the `intN_t` types)
- `int` and `unsigned int` mixing can cause subtle bugs. Prefer `int` for numbers unless you specifically need unsigned behavior (bit manipulation, sizes).
- Prefer `double` over `float` unless you have a specific reason.
- `auto` deduces the type from the initializer. Use it when the type is obvious or long (iterators), not everywhere.

### 1.3 Initialization

C++ has multiple ways to initialize variables. Know the differences:

```cpp
#include <iostream>
#include <vector>

int main() {
    // Copy initialization
    int a = 5;

    // Direct initialization
    int b(5);

    // Brace initialization (preferred for consistency)
    int c{5};

    // Value initialization (zero-initializes)
    int d{};          // 0
    double e{};       // 0.0
    bool f{};         // false

    // Brace initialization prevents narrowing conversions
    // int bad{3.14};  // Compilation error: narrowing conversion
    int okay(3.14);    // Compiles, truncates to 3 (silent data loss)

    // Direct list initialization
    std::vector<int> v{1, 2, 3, 4, 5};

    // auto with brace initialization
    auto g = 42;      // int
    auto h = {42};    // std::initializer_list<int> (watch out)

    return 0;
}
```

Use brace initialization `{}` as your default. It prevents narrowing conversions and works everywhere. The exception is when using `auto` - `auto x{42}` deduces differently across compilers, so prefer `auto x = 42` for simple types.

### 1.4 References and pointers

This is where C++ diverges sharply from managed languages. You must understand how memory works.

```cpp
#include <iostream>
#include <string>

int main() {
    // References: aliases for existing variables
    int original = 42;
    int& ref = original;       // ref is an alias for original
    ref = 100;                 // changes original to 100

    // References must be initialized and cannot be reassigned
    const int& cref = original;  // const reference (read-only)

    // Pointers: store memory addresses
    int* ptr = &original;      // & takes the address of original
    *ptr = 200;                // * dereferences (follows the pointer)
    std::cout << original;    // 200

    // Null pointer (points to nothing)
    int* null_ptr = nullptr;   // modern C++ (never use NULL or 0)

    // Pointer to const vs const pointer
    const int* ptr_to_const = &original;   // can't modify through this pointer
    // *ptr_to_const = 300;   // Error
    ptr_to_const = &other;     // OK: pointer itself can change

    int* const const_ptr = &original;      // pointer can't change address
    *const_ptr = 300;          // OK: can modify through it
    // const_ptr = &other;    // Error

    // Pointer to dynamic memory (raw, prefer smart pointers in real code)
    int* heap_int = new int{42};
    std::cout << *heap_int;
    delete heap_int;           // MUST free or memory leaks

    return 0;
}
```

**Mental model:**

- A variable is a named box holding a value, stored somewhere in memory.
- A reference is another name for the same box.
- A pointer is a separate box that holds the address of another box.

When to use each:

- **Value**: the default. Copy semantics, no aliasing.
- **Reference**: when you need to modify an argument or avoid copying large objects. Use `const&` for read-only parameters.
- **Pointer**: when "no object" is a valid state (nullptr), or when ownership transfer is needed. In modern C++, raw pointers are for non-owning observation only.

### 1.5 Control flow

```cpp
#include <iostream>

int main() {
    // if/else
    int score = 85;

    if (score >= 90) {
        std::cout << "A\n";
    } else if (score >= 80) {
        std::cout << "B\n";
    } else {
        std::cout << "C or lower\n";
    }

    // Ternary operator
    std::string result = score >= 70 ? "Pass" : "Fail";

    // switch (works with integral types and enums)
    int day = 3;
    switch (day) {
        case 1:
            std::cout << "Monday\n";
            break;  // don't forget break, or execution falls through
        case 2:
            std::cout << "Tuesday\n";
            break;
        default:
            std::cout << "Other\n";
            break;
    }

    // for loop
    for (int i = 0; i < 5; ++i) {
        std::cout << i << ' ';
    }
    std::cout << '\n';

    // Range-based for (modern C++)
    int numbers[] = {1, 2, 3, 4, 5};
    for (int n : numbers) {
        std::cout << n << ' ';
    }
    std::cout << '\n';

    // while loop
    int count = 0;
    while (count < 5) {
        std::cout << count++;
    }

    // do-while (runs at least once)
    int attempt = 0;
    do {
        std::cout << "Attempt " << ++attempt << '\n';
    } while (attempt < 3);

    return 0;
}
```

### 1.6 Functions

```cpp
#include <iostream>
#include <string>

// Function declaration (prototype)
int add(int a, int b);

// Function definition
int add(int a, int b) {
    return a + b;
}

// Default parameters (rightmost only)
void log(std::string message, std::string level = "INFO") {
    std::cout << "[" << level << "] " << message << '\n';
}

// Pass by value (copies the argument)
void by_value(int x) {
    x = 100;  // caller's variable unchanged
}

// Pass by reference (modifies the original)
void by_reference(int& x) {
    x = 100;  // caller's variable is modified
}

// Pass by const reference (read-only, no copy for large objects)
void print(const std::string& str) {
    std::cout << str << '\n';
    // str = "new";  // Error: const
}

// Function overloading (same name, different parameters)
int multiply(int a, int b) { return a * b; }
double multiply(double a, double b) { return a * b; }

// Return type deduction (C++14)
auto get_message() {
    return std::string("Hello");
}

// Inline functions (hint to compiler, defined in headers)
inline int square(int x) { return x * x; }

int main() {
    log("Starting application");       // level defaults to "INFO"
    log("Something went wrong", "ERROR");

    int value = 42;
    by_value(value);                   // value is still 42
    by_reference(value);               // value is now 100

    print("Hello, world");

    std::cout << add(5, 3) << '\n';   // 8
    std::cout << multiply(5, 3) << '\n';    // 15 (int version)
    std::cout << multiply(5.0, 3.0) << '\n'; // 15.0 (double version)

    return 0;
}
```

### 1.7 Classes (basics)

C++ classes are the foundation of object-oriented programming:

```cpp
#include <iostream>
#include <string>

class Person {
private:   // accessible only within the class
    std::string name;
    int age;

public:    // accessible from anywhere
    // Constructor
    Person(std::string n, int a) : name{std::move(n)}, age{a} {
        // Initialization list above is preferred over assignment in the body
    }

    // Default constructor
    Person() : name{"Unknown"}, age{0} {}

    // Member functions (methods)
    void introduce() const {   // const means this method doesn't modify the object
        std::cout << "I am " << name << ", age " << age << '\n';
    }

    // Getters (accessors)
    std::string get_name() const { return name; }
    int get_age() const { return age; }

    // Setters (mutators)
    void set_name(std::string n) { name = std::move(n); }
    void set_age(int a) {
        if (a >= 0) age = a;  // validation
    }

    void birthday() {
        ++age;
    }
};

int main() {
    Person ada{"Ada", 28};
    Person anonymous;  // default constructor

    ada.introduce();
    ada.birthday();
    std::cout << ada.get_name() << " is now " << ada.get_age() << '\n';

    return 0;
}
```

Key concepts:

- **Encapsulation**: `private` data, `public` interface. The class controls how its data is accessed and modified.
- **Constructor**: called when an object is created. The member initializer list (`: name{n}`) is more efficient than assignment in the body.
- **Const correctness**: mark methods that don't modify state as `const`. This lets the compiler catch mistakes.
- **`std::move`**: enables move semantics, avoiding unnecessary string copies. We will cover this in depth later.

### 1.8 Vectors and arrays

```cpp
#include <iostream>
#include <vector>
#include <array>
#include <span>

int main() {
    // std::vector: dynamic array (most common container)
    std::vector<int> v{1, 2, 3, 4, 5};
    v.push_back(6);
    v.push_back(7);

    std::cout << "Size: " << v.size() << '\n';         // 7
    std::cout << "First: " << v[0] << '\n';            // 1
    std::cout << "Last: " << v.back() << '\n';         // 7

    // Iterate
    for (size_t i = 0; i < v.size(); ++i) {
        std::cout << v[i] << ' ';
    }
    std::cout << '\n';

    // Range-based for
    for (int n : v) {
        std::cout << n << ' ';
    }
    std::cout << '\n';

    // Vector operations
    v.pop_back();                    // remove last element
    v.insert(v.begin() + 2, 99);    // insert 99 at index 2
    v.erase(v.begin());             // remove first element
    v.clear();                      // remove all elements

    // std::array: fixed-size array (size known at compile time)
    std::array<int, 5> arr{10, 20, 30, 40, 50};
    std::cout << arr.size() << '\n';  // 5
    std::cout << arr[2] << '\n';      // 30

    // C-style array (avoid in new code)
    int old_style[] = {1, 2, 3};

    // std::span: view into contiguous data (C++20)
    std::span<int> view{arr};
    for (int n : view) {
        std::cout << n << ' ';
    }

    return 0;
}
```

**Container choice:**

- `std::vector` is your default. It stores elements contiguously, supports fast random access, and grows dynamically.
- `std::array` when the size is fixed and known at compile time.
- `std::span` when you want to pass a contiguous range to a function without caring whether it is a vector, array, or C-style array.
- Avoid C-style arrays in new code.

### 1.9 Strings

```cpp
#include <iostream>
#include <string>
#include <string_view>

int main() {
    // std::string: mutable, owning string
    std::string s = "Hello";
    s += ", world";
    s.append("!");

    std::cout << s << '\n';                    // "Hello, world!"
    std::cout << "Length: " << s.length() << '\n';
    std::cout << s.substr(0, 5) << '\n';       // "Hello"

    // Find
    size_t pos = s.find("world");
    if (pos != std::string::npos) {
        std::cout << "Found at position " << pos << '\n';
    }

    // Modify
    s.replace(7, 5, "C++");
    std::cout << s << '\n';                    // "Hello, C++!"

    // std::string_view: non-owning view (C++17)
    // Does not copy the string; just points to existing data
    std::string_view sv = s;
    std::string_view sub = sv.substr(0, 5);    // O(1), no copy
    std::cout << sub << '\n';                  // "Hello"

    // Use string_view for function parameters when you don't need to modify
    // and don't need a null-terminated string
    auto count_vowels(std::string_view text) -> size_t {
        size_t count = 0;
        for (char c : text) {
            if (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u') {
                ++count;
            }
        }
        return count;
    }

    std::cout << count_vowels("Hello") << '\n';  // works with string literals
    std::cout << count_vowels(s) << '\n';        // works with std::string

    return 0;
}
```

Use `std::string_view` for function parameters when the function only reads the string. It avoids copies and works with string literals, `std::string`, and other string types.

### 1.10 Enums

```cpp
#include <iostream>

// Old-style enum (unscoped, pollutes namespace)
enum Color {
    RED,
    GREEN,
    BLUE
};

// Modern enum class (scoped, type-safe) - always use this
enum class Status {
    Pending,
    Active,
    Completed,
    Cancelled
};

enum class HttpCode : int {  // specify underlying type
    OK = 200,
    Created = 201,
    BadRequest = 400,
    NotFound = 404,
    InternalError = 500
};

int main() {
    Color c = RED;                   // no scope, implicit int
    int x = RED;                     // compiles (bug-prone)

    Status s = Status::Active;       // must use scope
    // int y = Status::Active;       // Error: no implicit conversion

    HttpCode code = HttpCode::NotFound;
    int numeric = static_cast<int>(code);  // 404 (explicit conversion)

    // Switch with enum class
    switch (s) {
        case Status::Pending:
            std::cout << "Still waiting\n";
            break;
        case Status::Active:
            std::cout << "In progress\n";
            break;
        default:
            std::cout << "Done\n";
            break;
    }

    return 0;
}
```

Always use `enum class`. It prevents implicit conversion to int, requires scoped access, and is more type-safe.

### 1.11 Structs

A struct is the same as a class except members are `public` by default:

```cpp
#include <iostream>
#include <string>
#include <vector>

struct Point {
    double x{0.0};
    double y{0.0};

    // Structs can have methods too
    double distance_from_origin() const {
        return std::sqrt(x*x + y*y);
    }
};

// Aggregate initialization
Point p{3.0, 4.0};
std::cout << p.distance_from_origin() << '\n';  // 5.0

// Use structs for plain data bundles
struct User {
    int id;
    std::string name;
    std::string email;
    bool active;
};

std::vector<User> users{
    {1, "Ada", "ada@example.com", true},
    {2, "Grace", "grace@example.com", false},
};

// Designated initializers (C++20)
User guest{.name = "Guest", .email = "guest@example.com"};
// id and active are default-initialized
```

Guideline: use `struct` when the data members are the main point and invariants are simple. Use `class` when you need to enforce invariants through a controlled interface.

### 1.12 Headers and source files

Real C++ projects split code into header files (`.h`, `.hpp`) and source files (`.cpp`):

**person.hpp:**

```cpp
#pragma once  // or #ifndef PERSON_HPP / #define PERSON_HPP / #endif

#include <string>

class Person {
public:
    Person(std::string name, int age);

    void introduce() const;
    void birthday();

    std::string get_name() const;
    int get_age() const;

private:
    std::string name_;
    int age_;
};
```

**person.cpp:**

```cpp
#include "person.hpp"
#include <iostream>

Person::Person(std::string name, int age)
    : name_{std::move(name)}, age_{age} {}

void Person::introduce() const {
    std::cout << "I am " << name_ << ", age " << age_ << '\n';
}

void Person::birthday() {
    ++age_;
}

std::string Person::get_name() const { return name_; }
int Person::get_age() const { return age_; }
```

**main.cpp:**

```cpp
#include "person.hpp"

int main() {
    Person ada{"Ada", 28};
    ada.introduce();
    return 0;
}
```

Compile:

```bash
g++ -std=c++20 -o program main.cpp person.cpp
```

The `#pragma once` directive (or include guards) prevents the header from being included multiple times in the same translation unit.

### 1.13 The preprocessor

The preprocessor runs before the compiler. It handles `#include`, `#define`, and conditional compilation:

```cpp
// Include guards (traditional, still used)
#ifndef MY_HEADER_HPP
#define MY_HEADER_HPP
// ... header contents ...
#endif

// Or simply use #pragma once (non-standard but universally supported)

// Macros (avoid for constants; use constexpr instead)
#define PI 3.14159            // bad: no type safety
constexpr double pi = 3.14159; // good

// Conditional compilation
#ifdef DEBUG
    std::cout << "Debug mode\n";
#endif

// Useful predefined macros
std::cout << __FILE__ << '\n';  // current file
std::cout << __LINE__ << '\n';  // current line
std::cout << __func__ << '\n';  // current function name
```

### Exercise 1: Build a student grade manager

Build a command-line application that manages student grades.

**Requirements:**

Create these files:

- `student.hpp` / `student.cpp` - `Student` class with name, ID, and a vector of grades. Methods: `add_grade()`, `average()`, `letter_grade()`, and a method to print a formatted report.
- `gradebook.hpp` / `gradebook.cpp` - `Gradebook` class that holds a vector of Students. Methods: `add_student()`, `find_student()`, `class_average()`, `print_all()`.
- `main.cpp` - Menu-driven interface: add student, add grade, view student, view all, class average, exit.
- Use `std::vector`, `std::string`, enum class for letter grades.
- All methods properly const-qualified where appropriate.
- No raw pointers. Use references and `const` references.
- Compile with all warnings enabled (`-Wall -Wextra -Wpedantic`).

### Project 1: Library management system

Build a library management system using the console.

**Core classes:**

- `Book`: title, author, ISBN, year, available (bool)
- `Member`: name, ID, email, vector of borrowed book IDs
- `Library`: holds vectors of books and members

**Features:**

- Add, remove, search books (by title, author, ISBN)
- Register members, list members
- Check out and return books
- List overdue books (simplified: checked out more than 14 days ago)
- Save and load data to/from text files

**Technical requirements:**

- Header/source separation for all classes
- Proper const-correctness
- Enum class for book status
- Range-based for loops
- Fixed-width integers where appropriate
- Designated initializers (C++20)
- No global variables
- Input validation

## Module 2: Intermediate C++

### 2.1 RAII and resource management

RAII (Resource Acquisition Is Initialization) is the most important C++ idiom. It means: acquire a resource in a constructor, release it in the destructor. The compiler guarantees the destructor runs when the object goes out of scope.

```cpp
#include <iostream>
#include <fstream>
#include <memory>

// Manual resource management (DON'T DO THIS)
void bad_example() {
    int* data = new int[1000];
    // ... if an exception occurs here, data leaks ...
    delete[] data;
}

// RAII: std::vector handles the memory
void good_example() {
    std::vector<int> data(1000);
    // ... if an exception occurs here, vector's destructor runs ...
    // No leak. Data is freed automatically.
}

// Custom RAII class
class FileHandle {
    std::fstream file;
public:
    FileHandle(const std::string& path) {
        file.open(path);
        if (!file.is_open()) {
            throw std::runtime_error("Could not open file");
        }
    }

    ~FileHandle() {
        if (file.is_open()) {
            file.close();
        }
    }

    // Delete copy (file handles shouldn't be copied)
    FileHandle(const FileHandle&) = delete;
    FileHandle& operator=(const FileHandle&) = delete;

    // Allow move
    FileHandle(FileHandle&& other) noexcept : file(std::move(other.file)) {}
    FileHandle& operator=(FileHandle&& other) noexcept {
        file = std::move(other.file);
        return *this;
    }

    void write(const std::string& data) {
        file << data;
    }
};
```

RAII applies to: memory (`std::vector`, `std::unique_ptr`), files (`std::fstream`, `std::ofstream`), locks (`std::lock_guard`, `std::mutex`), database connections, sockets - any resource that needs cleanup.

### 2.2 Rule of Five

When a class manages a resource, you must decide its copy and move behavior:

```cpp
#include <iostream>
#include <cstring>
#include <utility>

class String {
    char* data_;
    size_t size_;

public:
    // Constructor
    String(const char* str) : size_{std::strlen(str)} {
        data_ = new char[size_ + 1];
        std::strcpy(data_, str);
    }

    // Destructor (1)
    ~String() {
        delete[] data_;
    }

    // Copy constructor (2)
    String(const String& other) : size_{other.size_} {
        data_ = new char[size_ + 1];
        std::strcpy(data_, other.data_);
    }

    // Copy assignment (3)
    String& operator=(const String& other) {
        if (this != &other) {   // guard against self-assignment
            delete[] data_;
            size_ = other.size_;
            data_ = new char[size_ + 1];
            std::strcpy(data_, other.data_);
        }
        return *this;
    }

    // Move constructor (4)
    String(String&& other) noexcept
        : data_{other.data_}, size_{other.size_} {
        other.data_ = nullptr;
        other.size_ = 0;
    }

    // Move assignment (5)
    String& operator=(String&& other) noexcept {
        if (this != &other) {
            delete[] data_;
            data_ = other.data_;
            size_ = other.size_;
            other.data_ = nullptr;
            other.size_ = 0;
        }
        return *this;
    }

    const char* c_str() const { return data_; }
    size_t size() const { return size_; }
};
```

**Rule of Five:** if you define or delete any of destructor, copy constructor, copy assignment, move constructor, or move assignment, you should define or delete all five.

**Rule of Zero:** prefer to use types that already manage their resources (`std::string`, `std::vector`, `std::unique_ptr`) so your class doesn't need any of the five.

### 2.3 Operator overloading

```cpp
#include <iostream>
#include <compare>  // C++20

class Vector2D {
public:
    double x{0.0};
    double y{0.0};

    Vector2D() = default;
    Vector2D(double x, double y) : x{x}, y{y} {}

    // Arithmetic operators
    Vector2D operator+(const Vector2D& other) const {
        return {x + other.x, y + other.y};
    }

    Vector2D operator-(const Vector2D& other) const {
        return {x - other.x, y - other.y};
    }

    Vector2D operator*(double scalar) const {
        return {x * scalar, y * scalar};
    }

    // Compound assignment
    Vector2D& operator+=(const Vector2D& other) {
        x += other.x;
        y += other.y;
        return *this;
    }

    // Comparison (C++20 spaceship operator)
    auto operator<=>(const Vector2D&) const = default;

    // Subscript
    double operator[](size_t index) const {
        return index == 0 ? x : y;
    }

    // Output stream
    friend std::ostream& operator<<(std::ostream& os, const Vector2D& v) {
        return os << '(' << v.x << ", " << v.y << ')';
    }
};

int main() {
    Vector2D a{1.0, 2.0};
    Vector2D b{3.0, 4.0};

    Vector2D c = a + b;
    std::cout << c << '\n';                    // (4, 6)

    Vector2D d = a * 3.0;
    std::cout << d << '\n';                    // (3, 6)

    a += b;
    std::cout << a << '\n';                    // (4, 6)

    std::cout << std::boolalpha;
    std::cout << (a == b) << '\n';             // false

    return 0;
}
```

Only overload operators when the meaning is natural and unambiguous. Do not make `operator+` send an email.

### 2.4 Templates (basics)

Templates let you write generic code that works with any type:

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <type_traits>

// Function template
template<typename T>
T max(T a, T b) {
    return a > b ? a : b;
}

// Multiple template parameters
template<typename T, typename U>
auto multiply(T a, U b) -> decltype(a * b) {  // trailing return type
    return a * b;
}

// Or use auto return type (C++14)
template<typename T, typename U>
auto multiply2(T a, U b) {
    return a * b;
}

// Class template
template<typename T>
class Stack {
    std::vector<T> elements;
public:
    void push(const T& value) {
        elements.push_back(value);
    }

    void push(T&& value) {
        elements.push_back(std::move(value));
    }

    T pop() {
        T top = std::move(elements.back());
        elements.pop_back();
        return top;
    }

    bool empty() const { return elements.empty(); }
    size_t size() const { return elements.size(); }
};

// Template specialization
template<>
class Stack<bool> {
    // Space-efficient implementation for bool
    std::vector<bool> elements;  // vector<bool> is specialized
public:
    void push(bool value) { elements.push_back(value); }
    bool pop() {
        bool top = elements.back();
        elements.pop_back();
        return top;
    }
    bool empty() const { return elements.empty(); }
};

int main() {
    std::cout << max(10, 20) << '\n';              // 20
    std::cout << max(3.14, 2.71) << '\n';           // 3.14
    std::cout << max(std::string("abc"), std::string("xyz")) << '\n';  // xyz

    std::cout << multiply(3, 2.5) << '\n';          // 7.5

    Stack<int> stack;
    stack.push(1);
    stack.push(2);
    stack.push(3);
    while (!stack.empty()) {
        std::cout << stack.pop() << ' ';            // 3 2 1
    }
    std::cout << '\n';

    return 0;
}
```

Templates are compiled on demand. Each instantiation with a different type generates separate code. This is zero-overhead at runtime but increases compile times and binary size.

### 2.5 Iterators and algorithms

The Standard Template Library (STL) connects containers and algorithms through iterators:

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <numeric>
#include <iterator>

int main() {
    std::vector<int> v{5, 2, 8, 1, 9, 3, 7, 4, 6};

    // Sorting
    std::sort(v.begin(), v.end());  // ascending
    // v: {1, 2, 3, 4, 5, 6, 7, 8, 9}

    std::sort(v.begin(), v.end(), std::greater{});  // descending

    // Finding
    auto it = std::find(v.begin(), v.end(), 5);
    if (it != v.end()) {
        std::cout << "Found at index " << std::distance(v.begin(), it) << '\n';
    }

    // Counting
    auto count = std::count_if(v.begin(), v.end(), [](int n) {
        return n % 2 == 0;  // even numbers
    });
    std::cout << "Even numbers: " << count << '\n';

    // Transforming
    std::vector<int> squares;
    std::transform(v.begin(), v.end(), std::back_inserter(squares),
                   [](int n) { return n * n; });

    // Accumulating
    int sum = std::accumulate(v.begin(), v.end(), 0);

    // Removing
    auto [first, last] = std::remove_if(v.begin(), v.end(),
                                         [](int n) { return n < 3; });
    v.erase(first, last);  // actually remove the elements

    // Copying with condition
    std::vector<int> evens;
    std::copy_if(v.begin(), v.end(), std::back_inserter(evens),
                 [](int n) { return n % 2 == 0; });

    // Binary search (must be sorted)
    bool found = std::binary_search(v.begin(), v.end(), 5);

    // Min/max
    auto [min_it, max_it] = std::minmax_element(v.begin(), v.end());
    std::cout << "Min: " << *min_it << ", Max: " << *max_it << '\n';

    return 0;
}
```

**Iterator categories:**

- **Input**: read once, one direction (`istream_iterator`)
- **Forward**: read multiple times, one direction (`std::forward_list`)
- **Bidirectional**: forward and backward (`std::list`)
- **Random access**: jump anywhere (`std::vector`, `std::array`, `std::deque`)
- **Contiguous**: random access, elements are adjacent in memory (`std::vector`, `std::array`)

Algorithms require the least powerful iterator they can work with. `std::sort` needs random access; `std::find` only needs input.

### 2.6 Lambda expressions

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> v{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

    // Basic lambda
    auto is_even = [](int n) { return n % 2 == 0; };

    // Capture by value (copy)
    int threshold = 5;
    auto above_threshold = [threshold](int n) { return n > threshold; };

    // Capture by reference
    int count = 0;
    auto counter = [&count](int n) { if (n % 2 == 0) ++count; };

    // Capture all by value [=], all by reference [&], or mixed
    int a = 1, b = 2, c = 3;
    auto mixed = [=, &c]() { return a + b + c; };  // a,b by value, c by reference

    // Mutable lambda (can modify copies)
    int sum = 0;
    auto accumulator = [sum](int n) mutable {
        sum += n;
        return sum;
    };
    std::cout << accumulator(5) << '\n';  // 5
    std::cout << accumulator(5) << '\n';  // 10

    // Generic lambda (C++14, template parameter)
    auto twice = [](auto x) { return x + x; };
    std::cout << twice(5) << '\n';        // 10
    std::cout << twice(3.14) << '\n';     // 6.28

    // Lambda with explicit return type
    auto divide = [](int a, int b) -> double {
        return static_cast<double>(a) / b;
    };

    // Using with algorithms
    std::for_each(v.begin(), v.end(), [](int& n) { n *= 2; });

    v.erase(std::remove_if(v.begin(), v.end(),
             [](int n) { return n > 10; }), v.end());

    return 0;
}
```

Lambdas are syntactic sugar for function objects (callable classes). The capture list defines what variables from the enclosing scope are accessible inside the lambda body.

### 2.7 Inheritance and polymorphism

```cpp
#include <iostream>
#include <vector>
#include <memory>
#include <string>

// Base class
class Shape {
public:
    virtual ~Shape() = default;  // virtual destructor for polymorphic deletion

    virtual double area() const = 0;  // pure virtual (abstract)
    virtual std::string name() const { return "Shape"; }
};

class Circle : public Shape {
    double radius_;
public:
    explicit Circle(double r) : radius_{r} {}

    double area() const override {
        return 3.14159 * radius_ * radius_;
    }

    std::string name() const override {
        return "Circle";
    }
};

class Rectangle : public Shape {
    double width_, height_;
public:
    Rectangle(double w, double h) : width_{w}, height_{h} {}

    double area() const override {
        return width_ * height_;
    }

    std::string name() const override {
        return "Rectangle";
    }
};

class Square : public Rectangle {
public:
    explicit Square(double side) : Rectangle{side, side} {}

    std::string name() const override {
        return "Square";
    }
};

// Polymorphism: use base class pointer/reference
void print_info(const Shape& shape) {
    std::cout << shape.name() << " area: " << shape.area() << '\n';
}

int main() {
    // Can't instantiate Shape directly (abstract)
    // Shape s;  // Error

    Circle c{5.0};
    Rectangle r{4.0, 6.0};
    Square sq{3.0};

    print_info(c);   // Circle area: 78.5397
    print_info(r);   // Rectangle area: 24
    print_info(sq);  // Square area: 9

    // Polymorphic container
    std::vector<std::unique_ptr<Shape>> shapes;
    shapes.push_back(std::make_unique<Circle>(5.0));
    shapes.push_back(std::make_unique<Rectangle>(4.0, 6.0));
    shapes.push_back(std::make_unique<Square>(3.0));

    for (const auto& shape : shapes) {
        print_info(*shape);
    }

    return 0;
}
```

Key rules:

- Always declare destructors `virtual` in base classes when inheritance is involved.
- Use `override` on overridden methods - the compiler catches typos and signature mismatches.
- Use `= 0` for pure virtual functions (makes the class abstract).
- Prefer composition over deep inheritance hierarchies.
- `dynamic_cast` exists but frequent use suggests a design problem.

### 2.8 Smart pointers

Smart pointers automate memory management. In modern C++, never write `new` or `delete` directly.

```cpp
#include <iostream>
#include <memory>
#include <vector>

class Resource {
public:
    Resource() { std::cout << "Resource acquired\n"; }
    ~Resource() { std::cout << "Resource released\n"; }
    void use() { std::cout << "Using resource\n"; }
};

// std::unique_ptr: exclusive ownership
void unique_ptr_demo() {
    // Create
    auto ptr = std::make_unique<Resource>();

    // Use
    ptr->use();

    // Transfer ownership
    auto ptr2 = std::move(ptr);  // ptr is now nullptr
    // ptr->use();  // Undefined behavior: ptr is null

    // Automatically deleted when ptr2 goes out of scope
}

// std::shared_ptr: shared ownership
void shared_ptr_demo() {
    auto ptr1 = std::make_shared<Resource>();

    {
        auto ptr2 = ptr1;  // reference count: 2
        ptr2->use();
    }  // ptr2 destroyed, reference count: 1

    std::cout << "Ref count: " << ptr1.use_count() << '\n';  // 1

    // Automatically deleted when last shared_ptr is destroyed
}

// std::weak_ptr: non-owning reference to shared_ptr
void weak_ptr_demo() {
    auto shared = std::make_shared<Resource>();
    std::weak_ptr<Resource> weak = shared;

    if (auto locked = weak.lock()) {
        locked->use();  // safe access
    }

    shared.reset();  // delete the resource

    if (auto locked = weak.lock()) {
        // Won't execute: resource is gone
    } else {
        std::cout << "Resource no longer exists\n";
    }
}

// Custom deleter
void custom_deleter_demo() {
    // For resources that need special cleanup
    auto deleter = [](Resource* r) {
        std::cout << "Custom cleanup\n";
        delete r;
    };
    std::unique_ptr<Resource, decltype(deleter)> ptr{new Resource, deleter};
}

int main() {
    std::cout << "=== unique_ptr ===\n";
    unique_ptr_demo();

    std::cout << "\n=== shared_ptr ===\n";
    shared_ptr_demo();

    std::cout << "\n=== weak_ptr ===\n";
    weak_ptr_demo();

    std::cout << "\n=== custom deleter ===\n";
    custom_deleter_demo();

    return 0;
}
```

**Ownership rules:**

- `std::unique_ptr`: the default. One owner. Move-only. Zero overhead over raw pointer.
- `std::shared_ptr`: shared ownership. Reference counted. Slight overhead. Use when multiple objects genuinely need to share ownership.
- `std::weak_ptr`: breaks reference cycles. Does not keep the resource alive. Convert to `shared_ptr` before use.
- Raw pointers: non-owning observation only. If you write `new` or `delete` in application code, you are doing something wrong.

### Exercise 2: Build an expression evaluator

Build a program that parses and evaluates simple arithmetic expressions using polymorphism.

**Requirements:**

- Abstract base class `ExprNode` with virtual `evaluate()` and `to_string()` methods
- Derived classes: `NumberNode`, `AddNode`, `SubtractNode`, `MultiplyNode`, `DivideNode`
- Use `std::unique_ptr<ExprNode>` for child ownership
- Operator overloading: `operator+`, `operator-`, `operator*`, `operator/` that return `std::unique_ptr<ExprNode>` for building expression trees
- Recursive evaluation: `AddNode::evaluate()` calls `evaluate()` on left and right children
- Read expressions from standard input, build the tree, print the result and the expression string
- Handle division by zero with a custom exception

**Example:**

```
Input: 5 + 3 * 2
Tree: (5 + (3 * 2))
Result: 11
```

### Project 2: Contact manager with file storage

Build a contact manager with persistent storage.

**Core classes:**

- `Contact`: name, phone, email, address, birthday, notes
- `ContactBook`: manages a collection of contacts
- `FileStorage`: handles reading/writing contacts to disk (use RAII)

**Features:**

- Add, edit, delete contacts
- Search (by name, phone, email - use STL algorithms)
- Sort by different fields
- Import/export CSV
- Duplicate detection
- Data automatically saved on changes

**Technical requirements:**

- Smart pointers throughout (no raw `new`/`delete`)
- STL algorithms (`std::sort`, `std::find_if`, `std::copy_if`)
- Templates (the storage layer should work with any serializable type)
- Lambda expressions with algorithm usage
- Custom exceptions for file errors, not found, validation failures
- Proper const-correctness
- Header/source separation for all classes
- Unit tests for the ContactBook logic

## Module 3: Modern C++ and the standard library

### 3.1 Move semantics in depth

Move semantics is C++'s biggest performance innovation. It lets you transfer resources instead of copying them.

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <utility>

// Before move semantics (C++03)
std::vector<std::string> create_names_old() {
    std::vector<std::string> names;
    names.push_back("Ada");
    names.push_back("Grace");
    return names;  // Might copy the entire vector (expensive)
}

// With move semantics (C++11+)
std::vector<std::string> create_names() {
    std::vector<std::string> names;
    names.push_back("Ada");
    names.push_back("Grace");
    return names;  // Moves the vector (cheap - just pointer swap)
}

// std::move: signals "this object can be moved from"
void move_example() {
    std::string s1 = "Hello, this is a very long string";

    // s1 is "moved from" - its contents are transferred to s2
    std::string s2 = std::move(s1);

    std::cout << "s2: " << s2 << '\n';
    // s1 is in a "valid but unspecified" state
    // Don't use s1 without reassigning it first
    s1 = "New value";  // OK
    std::cout << "s1: " << s1 << '\n';
}

// Move constructor example
class Buffer {
    char* data_;
    size_t size_;

public:
    explicit Buffer(size_t size) : size_{size} {
        data_ = new char[size];
        std::cout << "Buffer constructed (" << size_ << " bytes)\n";
    }

    ~Buffer() {
        delete[] data_;
    }

    // Move constructor
    Buffer(Buffer&& other) noexcept
        : data_{other.data_}, size_{other.size_} {
        other.data_ = nullptr;
        other.size_ = 0;
        std::cout << "Buffer moved\n";
    }

    // Move assignment
    Buffer& operator=(Buffer&& other) noexcept {
        if (this != &other) {
            delete[] data_;
            data_ = other.data_;
            size_ = other.size_;
            other.data_ = nullptr;
            other.size_ = 0;
        }
        return *this;
    }

    // No copy
    Buffer(const Buffer&) = delete;
    Buffer& operator=(const Buffer&) = delete;
};

// When to use std::move:
// 1. Returning a local variable - don't move. The compiler does it automatically.
// 2. Passing ownership into a function
void take_ownership(std::unique_ptr<int> ptr) {
    std::cout << *ptr << '\n';
}

void ownership_example() {
    auto ptr = std::make_unique<int>(42);
    take_ownership(std::move(ptr));
    // ptr is now nullptr
}

// 3. Inserting into a container when you no longer need the original
void container_example() {
    std::vector<std::string> names;
    std::string name = "Temporary Name";
    names.push_back(std::move(name));  // name moved into vector
    // Don't use name here unless you reassign it
}

int main() {
    create_names();
    move_example();

    Buffer b1{1024};
    Buffer b2{std::move(b1)};  // b1's data moved to b2

    ownership_example();
    container_example();

    return 0;
}
```

**Rules:**

- Don't `std::move` a return value - the compiler already moves it (NRVO/RVO).
- Don't `std::move` a `const` object - you get a copy.
- After moving from an object, it is in a "valid but unspecified" state. You can call methods without preconditions (`size()`, `empty()`, assignment) but nothing else unless you reinitialize it.
- Mark move constructors and move assignments `noexcept` - containers use this to decide between copying and moving during reallocation.

### 3.2 Range-based standard library

C++20 introduced ranges, which compose algorithms without iterator pairs:

```cpp
#include <iostream>
#include <vector>
#include <ranges>
#include <algorithm>

namespace rng = std::ranges;
namespace views = std::views;

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

    // Traditional: begin/end pairs
    std::sort(numbers.begin(), numbers.end());

    // Ranges: pass the container directly
    rng::sort(numbers);

    // Pipeline with views (lazy, no allocations)
    auto result = numbers
        | views::filter([](int n) { return n % 2 == 0; })   // keep evens
        | views::transform([](int n) { return n * n; })      // square them
        | views::take(3)                                     // first 3
        | views::reverse;                                    // reverse order

    for (int n : result) {
        std::cout << n << ' ';  // 100 36 4 (10², 6², 2²)
    }
    std::cout << '\n';

    // Common views
    // views::iota: sequence
    for (int n : views::iota(1, 6)) {
        std::cout << n << ' ';  // 1 2 3 4 5
    }
    std::cout << '\n';

    // views::enumerate: index + value (C++23)
    std::vector<std::string> names{"Ada", "Grace", "Alan"};
    for (auto [index, name] : views::enumerate(names)) {
        std::cout << index << ": " << name << '\n';
    }

    // views::zip: iterate multiple ranges together (C++23)
    std::vector<int> ids{1, 2, 3};
    for (auto [id, name] : views::zip(ids, names)) {
        std::cout << id << ": " << name << '\n';
    }

    // Ranges algorithms
    auto even = rng::count_if(numbers, [](int n) { return n % 2 == 0; });

    // Projections (apply a function before comparison)
    struct Person { std::string name; int age; };
    std::vector<Person> people{{"Ada", 28}, {"Grace", 30}, {"Alan", 25}};

    rng::sort(people, {}, &Person::age);  // sort by age
    // Projection {} means "use the default comparison"
    // Third argument is the projection: extract age from each Person

    for (const auto& p : people) {
        std::cout << p.name << ": " << p.age << '\n';
    }

    return 0;
}
```

Ranges reduce boilerplate and make intent clearer. Use `-std=c++20` or `-std=c++23` to access these features.

### 3.3 constexpr and compile-time computation

```cpp
#include <iostream>
#include <array>

// constexpr function: can run at compile time or runtime
constexpr int factorial(int n) {
    int result = 1;
    for (int i = 2; i <= n; ++i) {
        result *= i;
    }
    return result;
}

// Guaranteed compile-time evaluation
constexpr int fact5 = factorial(5);  // 120, computed at compile time
static_assert(fact5 == 120);

// constexpr class
class Point {
public:
    double x{};
    double y{};

    constexpr Point(double x, double y) : x{x}, y{y} {}
    constexpr double distance_from_origin() const {
        return std::sqrt(x*x + y*y);
    }
};

constexpr Point origin{0.0, 0.0};
constexpr Point p{3.0, 4.0};
constexpr double dist = p.distance_from_origin();  // 5.0
static_assert(dist == 5.0);

// constexpr containers (C++20)
constexpr auto make_array() {
    std::array<int, 5> arr{};
    for (size_t i = 0; i < arr.size(); ++i) {
        arr[i] = static_cast<int>(i * i);
    }
    return arr;
}

constexpr auto squares = make_array();
static_assert(squares[3] == 9);

// consteval: must run at compile time (C++20)
consteval int compile_time_only(int n) {
    return n * n;
}

constexpr int x = compile_time_only(10);  // OK
// int y = compile_time_only(some_runtime_value);  // Error

int main() {
    std::cout << "Factorial of 5: " << factorial(5) << '\n';     // runtime
    std::cout << "Factorial of 5: " << fact5 << '\n';            // compile time
    std::cout << "Distance: " << dist << '\n';
    return 0;
}
```

`constexpr` is a contract: this function or variable can be evaluated at compile time if all inputs are compile-time constants. `consteval` is stronger: it must be evaluated at compile time.

### 3.4 Error handling in modern C++

```cpp
#include <iostream>
#include <optional>
#include <expected>
#include <system_error>
#include <variant>
#include <string>

// std::optional: value or nothing
std::optional<int> divide(int a, int b) {
    if (b == 0) {
        return std::nullopt;
    }
    return a / b;
}

void optional_example() {
    auto result = divide(10, 2);
    if (result.has_value()) {
        std::cout << "Result: " << result.value() << '\n';
    }

    auto bad = divide(10, 0);
    std::cout << "Value or default: " << bad.value_or(-1) << '\n';

    // Chaining
    auto final = divide(10, 2)
        .and_then([](int n) { return divide(n, 2); })
        .value_or(-1);
    std::cout << "Chained result: " << final << '\n';  // (10/2)/2 = 2
}

// std::expected: value or error (C++23)
enum class MathError {
    DivisionByZero,
    Overflow,
    NegativeRoot,
};

std::expected<double, MathError> safe_sqrt(double x) {
    if (x < 0) {
        return std::unexpected(MathError::NegativeRoot);
    }
    return std::sqrt(x);
}

// std::variant: one of several types
using ApiResult = std::variant<std::string, int, std::error_code>;

void variant_example() {
    ApiResult result = "Hello";
    result = 42;
    result = std::error_code{};

    // Visit: handle each possible type
    std::visit([](const auto& value) {
        using T = std::decay_t<decltype(value)>;
        if constexpr (std::is_same_v<T, std::string>) {
            std::cout << "String: " << value << '\n';
        } else if constexpr (std::is_same_v<T, int>) {
            std::cout << "Int: " << value << '\n';
        } else {
            std::cout << "Error: " << value.message() << '\n';
        }
    }, result);
}

// Exceptions (still appropriate for truly exceptional cases)
class DatabaseError : public std::runtime_error {
public:
    explicit DatabaseError(const std::string& msg)
        : std::runtime_error(msg) {}
};

void might_throw() {
    throw DatabaseError("Connection lost");
}

int main() {
    optional_example();

    auto sqrt_result = safe_sqrt(-4.0);
    if (!sqrt_result) {
        std::cout << "Error: " << static_cast<int>(sqrt_result.error()) << '\n';
    }

    variant_example();

    try {
        might_throw();
    } catch (const DatabaseError& e) {
        std::cerr << "Database error: " << e.what() << '\n';
    } catch (const std::exception& e) {
        std::cerr << "Generic error: " << e.what() << '\n';
    }

    return 0;
}
```

**Modern error handling strategy:**

- `std::optional` when "no result" is a normal outcome.
- `std::expected` when you need to communicate *why* something failed.
- Exceptions for truly exceptional, non-recoverable conditions.
- `std::variant` when a function can return fundamentally different types of values.

### 3.5 Chrono: time and dates

```cpp
#include <iostream>
#include <chrono>
#include <thread>
#include <format>

using namespace std::chrono;

int main() {
    // Current time
    auto now = system_clock::now();

    // Durations
    auto two_hours = 2h;             // C++20 literal
    auto thirty_min = 30min;
    auto five_seconds = 5s;
    auto hundred_ms = 100ms;
    auto ten_micro = 10us;
    auto one_nano = 1ns;

    // Duration arithmetic
    auto later = now + 2h + 30min;
    auto duration = later - now;     // duration type

    // Cast durations
    auto in_seconds = duration_cast<seconds>(duration);
    std::cout << "Duration: " << in_seconds.count() << " seconds\n";

    // Time points
    auto start = steady_clock::now();
    // ... do work ...
    std::this_thread::sleep_for(500ms);
    auto end = steady_clock::now();

    auto elapsed = duration_cast<milliseconds>(end - start);
    std::cout << "Elapsed: " << elapsed.count() << " ms\n";

    // Measuring function time
    auto measure = [](auto&& func) {
        auto t1 = steady_clock::now();
        func();
        auto t2 = steady_clock::now();
        return duration_cast<microseconds>(t2 - t1);
    };

    auto time_taken = measure([]() {
        std::this_thread::sleep_for(100ms);
    });
    std::cout << "Lambda took " << time_taken.count() << " us\n";

    // Calendar types (C++20)
    auto date = year_month_day{floor<days>(now)};
    std::cout << "Year: " << static_cast<int>(date.year()) << '\n';
    std::cout << "Month: " << static_cast<unsigned>(date.month()) << '\n';
    std::cout << "Day: " << static_cast<unsigned>(date.day()) << '\n';

    // Formatting with std::format (C++20)
    std::cout << std::format("{:%Y-%m-%d %H:%M:%S}\n", now);

    return 0;
}
```

### 3.6 Filesystem

```cpp
#include <iostream>
#include <filesystem>
#include <fstream>

namespace fs = std::filesystem;

int main() {
    fs::path project_dir = "my_project";

    // Create directory
    fs::create_directory(project_dir);

    // Create subdirectories
    fs::create_directories(project_dir / "src" / "core");

    // Path operations
    fs::path file_path = project_dir / "src" / "main.cpp";
    std::cout << "Filename: " << file_path.filename() << '\n';
    std::cout << "Extension: " << file_path.extension() << '\n';
    std::cout << "Parent: " << file_path.parent_path() << '\n';

    // Write file
    std::ofstream{file_path} << "int main() { return 0; }\n";

    // Check existence
    if (fs::exists(file_path)) {
        std::cout << "File exists, size: "
                  << fs::file_size(file_path) << " bytes\n";
    }

    // Iterate directory
    for (const auto& entry : fs::recursive_directory_iterator(project_dir)) {
        std::cout << (entry.is_directory() ? "[DIR] " : "      ")
                  << entry.path() << '\n';
    }

    // Permissions
    fs::permissions(file_path,
        fs::perms::owner_read | fs::perms::owner_write);

    // Copy file
    fs::copy_file(file_path, project_dir / "main_copy.cpp",
                  fs::copy_options::overwrite_existing);

    // Rename
    fs::rename(project_dir / "main_copy.cpp",
               project_dir / "backup.cpp");

    // Remove
    fs::remove(project_dir / "backup.cpp");
    fs::remove_all(project_dir);  // recursive

    return 0;
}
```

### 3.7 std::format (C++20)

`std::format` replaces `printf`, `stringstream`, and most uses of `std::cout` formatting:

```cpp
#include <iostream>
#include <format>
#include <string>
#include <vector>

struct Point {
    double x, y;
};

// Custom formatter (specialization)
template<>
struct std::formatter<Point> {
    constexpr auto parse(std::format_parse_context& ctx) {
        return ctx.begin();  // accept any format spec
    }

    auto format(const Point& p, std::format_context& ctx) const {
        return std::format_to(ctx.out(), "({}, {})", p.x, p.y);
    }
};

int main() {
    // Basic formatting
    std::cout << std::format("Hello, {}\n", "world");
    std::cout << std::format("{} + {} = {}\n", 2, 3, 5);

    // Positional arguments
    std::cout << std::format("{1} comes after {0}\n", "A", "B");

    // Number formatting
    std::cout << std::format("Hex: {:#x}\n", 255);      // 0xff
    std::cout << std::format("Binary: {:#b}\n", 42);    // 0b101010
    std::cout << std::format("Fixed: {:.2f}\n", 3.14159); // 3.14
    std::cout << std::format("Scientific: {:.2e}\n", 3.14159);
    std::cout << std::format("Padded: {:>10}\n", 42);   // right-aligned

    // User-defined types
    Point p{3.0, 4.0};
    std::cout << std::format("Point: {}\n", p);

    // Format to string
    std::string message = std::format("User {} logged in at {}", "Ada", "14:30");

    // Format to buffer
    char buffer[256];
    std::format_to_n(buffer, sizeof(buffer), "Error code: {}", 404);

    return 0;
}
```

### Exercise 3: Build a build system analyzer

Build a tool that analyzes a C++ project directory.

**Requirements:**

- Use `std::filesystem` to recursively scan a directory
- Count: total files, lines of code, header files, source files
- Find: largest files, most included headers
- Use `std::chrono` to measure and report scan time
- Use `std::format` for all output formatting
- Use ranges and views for data transformations
- `constexpr` where possible (constants, utility functions)
- Output a formatted report to the console and optionally to JSON

**Example output:**

```
Project Analysis: /path/to/project
====================================
Scan time: 23ms
Total files: 847
Source files: 312 (.cpp, .cxx, .cc)
Header files: 298 (.h, .hpp, .hxx)
Total lines: 142,893
Code lines: 98,234
Comment lines: 21,034
Blank lines: 23,625
Largest file: src/core/engine.cpp (4,283 lines)
```

### Project 3: Task scheduler engine

Build a task scheduling engine (no UI yet - the foundation for the Qt app in later modules).

**Core classes:**

- `Task`: id, title, description, priority (enum), status (enum), deadline (`std::chrono::time_point`), tags (vector of strings), estimated minutes
- `Project`: name, description, vector of tasks
- `Scheduler`: manages projects and tasks, handles filtering and sorting

**Features:**

- CRUD operations for tasks and projects
- Filter tasks by status, priority, project, tags (use ranges and views)
- Sort by deadline, priority, creation date (use projections)
- Recurring tasks (daily, weekly, monthly - generates next occurrence)
- Search by text (title and description)
- Calculate statistics: tasks per project, completion rate, overdue count
- Export to JSON (`std::format` for formatting, `std::filesystem` for file I/O)

**Technical requirements:**

- Modern C++ throughout: `std::optional`, `std::expected` for error handling
- Ranges and views for all filtering/sorting operations
- `std::chrono` for all time operations
- `std::format` for string formatting
- Smart pointers for any dynamic allocation
- Move semantics where appropriate
- Unit tests for core logic

## Module 4: Qt core

Qt is a cross-platform application framework. It provides GUI widgets, networking, database access, and much more. Qt's core module contains the event loop, signals and slots, strings, containers, and other non-GUI fundamentals.

### 4.1 Qt fundamentals

Every Qt application needs a `QApplication` (or `QCoreApplication` for non-GUI apps) that manages the event loop:

```cpp
#include <QApplication>
#include <QLabel>

int main(int argc, char* argv[]) {
    QApplication app{argc, argv};

    QLabel label{"Hello, Qt!"};
    label.resize(300, 200);
    label.show();

    return app.exec();  // starts the event loop
}
```

**Key concepts:**

- `QApplication::exec()` starts the event loop. The program stays alive and processes events (mouse clicks, timers, network responses) until `quit()` is called.
- Qt objects typically take a `QObject* parent` parameter. When a parent is destroyed, all its children are destroyed automatically. This is Qt's memory management model.
- Qt uses its own string class (`QString`) and container classes alongside the STL.

### 4.2 Signals and slots

Signals and slots are Qt's mechanism for communication between objects. A signal is emitted when an event occurs. A slot is a function that responds to the signal.

```cpp
#include <QApplication>
#include <QPushButton>
#include <QSlider>
#include <QSpinBox>
#include <QVBoxLayout>
#include <QWidget>
#include <QLabel>
#include <iostream>

// Custom QObject with signal and slot
class Counter : public QObject {
    Q_OBJECT  // REQUIRED macro for signals/slots

    int value_ = 0;

public:
    explicit Counter(QObject* parent = nullptr) : QObject{parent} {}

    int value() const { return value_; }

public slots:
    void increment() {
        ++value_;
        emit valueChanged(value_);
    }

    void decrement() {
        --value_;
        emit valueChanged(value_);
    }

    void setValue(int v) {
        if (v != value_) {
            value_ = v;
            emit valueChanged(value_);
        }
    }

signals:
    void valueChanged(int newValue);
};

int main(int argc, char* argv[]) {
    QApplication app{argc, argv};

    Counter counter;

    // Connect signal to slot
    QObject::connect(
        &counter, &Counter::valueChanged,
        [](int value) {
            std::cout << "Counter changed to: " << value << '\n';
        }
    );

    // Create a simple UI
    QWidget window;
    window.setWindowTitle("Signals and Slots Demo");

    auto* layout = new QVBoxLayout{&window};

    auto* spinBox = new QSpinBox{};
    spinBox->setRange(0, 100);
    layout->addWidget(spinBox);

    auto* slider = new QSlider{Qt::Horizontal};
    slider->setRange(0, 100);
    layout->addWidget(slider);

    auto* label = new QLabel{"0"};
    layout->addWidget(label);

    auto* button = new QPushButton{"Increment Counter"};
    layout->addWidget(button);

    // Connect spinbox <-> slider (bidirectional sync)
    QObject::connect(spinBox, QOverload<int>::of(&QSpinBox::valueChanged),
                     slider, &QSlider::setValue);
    QObject::connect(slider, &QSlider::valueChanged,
                     spinBox, &QSpinBox::setValue);

    // Update label when either changes
    auto updateLabel = [label](int value) {
        label->setText(QString::number(value));
    };
    QObject::connect(spinBox, QOverload<int>::of(&QSpinBox::valueChanged),
                     updateLabel);

    // Button increments the custom counter
    QObject::connect(button, &QPushButton::clicked, &counter, &Counter::increment);

    // Counter changes update the spinbox
    QObject::connect(&counter, &Counter::valueChanged,
                     spinBox, &QSpinBox::setValue);

    window.resize(400, 200);
    window.show();

    counter.setValue(42);  // triggers everything

    return app.exec();
}

// Required: include the .moc file for Q_OBJECT classes
// If using Qt Creator or CMake with AUTOMOC, this is automatic
```

**Connection syntax:**

- **Old style** (avoid): `connect(sender, SIGNAL(clicked()), receiver, SLOT(handleClick()));` - errors caught at runtime only.
- **New style** (use this): `connect(sender, &Sender::signal, receiver, &Receiver::slot);` - compile-time type checking.
- **Lambda**: `connect(sender, &Sender::signal, [](args) { ... });` - most flexible, no separate slot function needed.

### 4.3 The meta-object system

The `Q_OBJECT` macro enables Qt's meta-object system, which provides:

- Signals and slots
- Runtime type information (`qobject_cast`)
- Dynamic properties
- Internationalization

```cpp
#include <QObject>
#include <QDebug>

class MyObject : public QObject {
    Q_OBJECT
    Q_PROPERTY(int value READ value WRITE setValue NOTIFY valueChanged)

public:
    explicit MyObject(QObject* parent = nullptr) : QObject(parent) {}

    int value() const { return value_; }
    void setValue(int v) {
        if (v != value_) {
            value_ = v;
            emit valueChanged(v);
        }
    }

signals:
    void valueChanged(int newValue);

private:
    int value_ = 0;
};
```

Properties can be inspected and modified at runtime through the meta-object system:

```cpp
MyObject obj;
obj.setProperty("value", 42);
QVariant val = obj.property("value");  // 42
```

### 4.4 Qt strings

`QString` is Qt's Unicode string class. It is more feature-rich than `std::string`:

```cpp
#include <QString>
#include <QDebug>
#include <iostream>

int main() {
    // Construction
    QString s1 = "Hello";
    QString s2{"World"};
    QString s3 = QString::fromStdString(std::string{"C++ string"});

    // Concatenation
    QString combined = s1 + ", " + s2 + "!";
    qDebug() << combined;  // "Hello, World!"

    // Formatting
    QString formatted = QString("User %1 logged in at %2")
        .arg("Ada")
        .arg(QDateTime::currentDateTime().toString("hh:mm"));
    qDebug() << formatted;

    // Numeric conversion
    int value = 42;
    QString numStr = QString::number(value);
    bool ok;
    int back = numStr.toInt(&ok);

    // Splitting and joining
    QString csv = "apple,banana,orange";
    QStringList items = csv.split(',');
    QString joined = items.join(" | ");

    // String operations
    QString upper = s1.toUpper();
    QString trimmed = s1.trimmed();
    bool starts = s1.startsWith("Hel");
    bool contains = s1.contains("ll");

    // UTF-8 conversion
    QByteArray utf8 = s1.toUtf8();
    QString back_again = QString::fromUtf8(utf8);

    // std::string conversion
    std::string std_str = s1.toStdString();

    return 0;
}
```

Use `QString` in Qt code. Convert to `std::string` only at boundaries with non-Qt code. `QString` uses UTF-16 internally and handles Unicode correctly.

### 4.5 Qt containers

Qt provides container classes that work with the meta-object system and use implicit sharing (copy-on-write):

```cpp
#include <QList>
#include <QVector>
#include <QMap>
#include <QHash>
#include <QSet>
#include <QDebug>

struct User {
    QString name;
    int age;
};

int main() {
    // QVector: contiguous array (similar to std::vector)
    QVector<int> numbers{1, 2, 3, 4, 5};
    numbers.append(6);
    numbers.prepend(0);
    qDebug() << numbers;  // (0, 1, 2, 3, 4, 5, 6)

    // QList (QVector in Qt 6 - they are the same now)
    QList<QString> names{"Ada", "Grace", "Alan"};
    names << "Barbara";
    qDebug() << names;

    // QMap: sorted by key (like std::map)
    QMap<QString, int> scores;
    scores["Ada"] = 95;
    scores["Grace"] = 87;
    scores["Alan"] = 92;

    for (auto it = scores.begin(); it != scores.end(); ++it) {
        qDebug() << it.key() << it.value();
    }

    // QHash: hash table (faster than QMap, unsorted)
    QHash<QString, int> ages;
    ages["Ada"] = 28;
    ages["Grace"] = 30;

    // QSet: unique elements
    QSet<QString> tags{"cpp", "qt", "gui"};
    tags.insert("cpp");  // duplicate, ignored
    qDebug() << tags.contains("qt");  // true

    // Iteration with range-based for
    for (const auto& [name, age] : ages.asKeyValueRange()) {
        qDebug() << name << "is" << age;
    }

    return 0;
}
```

**Qt vs STL containers:**

- Use STL containers (`std::vector`, `std::map`, `std::string`) for pure C++ logic.
- Use Qt containers (`QVector`, `QMap`, `QString`) when interfacing with Qt APIs.
- Qt containers support implicit sharing (copy-on-write), which reduces unnecessary copying.
- Qt containers work with Qt's foreach macro and range-based for loops.
- In Qt 6, `QList` and `QVector` are the same type (both are `QList`, a contiguous array).

### 4.6 QVariant

`QVariant` is a union type that can hold any Qt-compatible value:

```cpp
#include <QVariant>
#include <QDebug>
#include <QColor>
#include <QDateTime>

int main() {
    QVariant v;

    v = 42;
    qDebug() << v.toInt();

    v = QString("Hello");
    qDebug() << v.toString();

    v = QColor(255, 0, 0);
    qDebug() << v.value<QColor>();

    v = QDateTime::currentDateTime();
    qDebug() << v.toDateTime();

    // Check type
    qDebug() << "Is string:" << (v.typeId() == QMetaType::QString);

    // Store in containers (QVariant can hold lists and maps)
    QVariantMap map;
    map["name"] = "Ada";
    map["age"] = 28;
    map["active"] = true;
    v = map;

    QVariantList list;
    list << 1 << 2 << 3;
    v = list;

    // Convert back
    QVariantMap extracted = v.toMap();
    qDebug() << extracted["name"].toString();

    return 0;
}
```

`QVariant` is used extensively in Qt's model/view framework, property system, and settings API.

### 4.7 QSettings

`QSettings` provides persistent platform-independent application settings:

```cpp
#include <QSettings>
#include <QDebug>

int main() {
    QSettings settings{"MyCompany", "MyApp"};

    // Write settings
    settings.setValue("window/geometry", QByteArray{});
    settings.setValue("window/state", QByteArray{});
    settings.setValue("user/name", "Ada");
    settings.setValue("user/lastLogin", QDateTime::currentDateTime());
    settings.setValue("theme", "dark");
    settings.setValue("recentFiles", QStringList{"/home/user/doc1.txt", "/home/user/doc2.txt"});

    // Read settings
    QString name = settings.value("user/name", "Unknown").toString();
    QString theme = settings.value("theme", "light").toString();
    int fontSize = settings.value("editor/fontSize", 12).toInt();

    // Groups
    settings.beginGroup("editor");
    QString font = settings.value("font", "Monospace").toString();
    int tabWidth = settings.value("tabWidth", 4).toInt();
    settings.endGroup();

    // Check if key exists
    if (settings.contains("user/name")) {
        qDebug() << "User name is set";
    }

    // Remove
    settings.remove("user/name");

    // Clear all
    // settings.clear();

    return 0;
}
```

On Windows, settings are stored in the registry. On macOS, in plist files. On Linux, in INI files (`~/.config/MyCompany/MyApp.conf`).

### Exercise 4: CLI task manager with Qt Core

Build a non-GUI application using Qt Core that implements the task scheduling engine from Project 3 with persistent settings.

**Requirements:**

- Use `QCoreApplication` (no widgets)
- Implement the task scheduler using Qt containers (`QList`, `QMap`, `QHash`)
- Use `QSettings` for persistent configuration (window sizes, recent projects, preferences)
- Use signals and slots for communication between components
- Use `QString` throughout the core logic
- Store tasks in JSON format using `QJsonDocument`/`QJsonObject`
- Support command-line arguments via `QCommandLineParser`
- Add unit tests using Qt Test (`QTest`)

**Commands:**

```
taskcli add "Finish report" --priority=high --deadline=2025-02-01 --project=Work
taskcli list --filter=overdue
taskcli complete 42
taskcli stats
```

### Project 4: Network download manager (CLI)

Build a CLI download manager using Qt Core's networking module.

**Features:**

- Download files from HTTP/HTTPS URLs
- Concurrent downloads with configurable parallelism
- Progress reporting (bytes downloaded, percentage, speed, ETA)
- Resume interrupted downloads
- Download queue with priority
- Configurable via `QSettings`

**Technical requirements:**

- `QNetworkAccessManager` for HTTP requests
- Signals and slots for progress updates
- `QFile` for writing downloaded data
- `QCommandLineParser` for CLI interface
- Proper error handling for network errors
- Save metadata (URL, filename, progress) to resume later

## Module 5: Qt widgets

Qt Widgets is the traditional UI toolkit. It provides native-looking controls on each platform.

### 5.1 Creating windows

Every widget can be a window. The `QMainWindow` class provides a standard application window with menu bar, toolbars, status bar, and central widget:

```cpp
#include <QApplication>
#include <QMainWindow>
#include <QMenuBar>
#include <QToolBar>
#include <QStatusBar>
#include <QAction>
#include <QFileDialog>
#include <QMessageBox>
#include <QTextEdit>
#include <QLabel>

class MainWindow : public QMainWindow {
    Q_OBJECT

public:
    explicit MainWindow(QWidget* parent = nullptr)
        : QMainWindow(parent)
    {
        setWindowTitle("My Application");
        resize(800, 600);

        setupMenuBar();
        setupToolBar();
        setupStatusBar();
        setupCentralWidget();
    }

private:
    void setupMenuBar() {
        // File menu
        QMenu* fileMenu = menuBar()->addMenu(tr("&File"));

        QAction* newAction = fileMenu->addAction(tr("&New"));
        newAction->setShortcut(QKeySequence::New);
        connect(newAction, &QAction::triggered, this, &MainWindow::newFile);

        QAction* openAction = fileMenu->addAction(tr("&Open..."));
        openAction->setShortcut(QKeySequence::Open);
        connect(openAction, &QAction::triggered, this, &MainWindow::openFile);

        fileMenu->addSeparator();

        QAction* exitAction = fileMenu->addAction(tr("E&xit"));
        exitAction->setShortcut(QKeySequence::Quit);
        connect(exitAction, &QAction::triggered, this, &QWidget::close);

        // Edit menu
        QMenu* editMenu = menuBar()->addMenu(tr("&Edit"));
        editMenu->addAction(tr("&Undo"), QKeySequence::Undo);
        editMenu->addAction(tr("&Redo"), QKeySequence::Redo);
    }

    void setupToolBar() {
        QToolBar* toolbar = addToolBar(tr("Main Toolbar"));
        toolbar->addAction(tr("New"));
        toolbar->addAction(tr("Open"));
        toolbar->addAction(tr("Save"));
    }

    void setupStatusBar() {
        statusBar()->showMessage(tr("Ready"));
    }

    void setupCentralWidget() {
        auto* textEdit = new QTextEdit{this};
        setCentralWidget(textEdit);
    }

    void newFile() {
        QMessageBox::information(this, tr("New"), tr("New file created"));
    }

    void openFile() {
        QString filename = QFileDialog::getOpenFileName(
            this, tr("Open File"), QString(),
            tr("Text Files (*.txt);;All Files (*)")
        );
        if (!filename.isEmpty()) {
            statusBar()->showMessage(tr("Opened: %1").arg(filename));
        }
    }
};

int main(int argc, char* argv[]) {
    QApplication app{argc, argv};
    MainWindow window;
    window.show();
    return app.exec();
}
```

### 5.2 Layouts

Layouts manage widget positioning and resizing. Never use absolute positioning.

```cpp
#include <QApplication>
#include <QWidget>
#include <QVBoxLayout>
#include <QHBoxLayout>
#include <QGridLayout>
#include <QFormLayout>
#include <QPushButton>
#include <QLineEdit>
#include <QLabel>
#include <QTextEdit>

class LayoutDemo : public QWidget {
public:
    explicit LayoutDemo(QWidget* parent = nullptr) : QWidget(parent) {
        // Main vertical layout
        auto* mainLayout = new QVBoxLayout{this};

        // Form layout for input fields
        auto* formLayout = new QFormLayout{};
        formLayout->addRow(tr("&Name:"), new QLineEdit{});
        formLayout->addRow(tr("&Email:"), new QLineEdit{});
        mainLayout->addLayout(formLayout);

        // Grid layout for options
        auto* gridLayout = new QGridLayout{};
        gridLayout->addWidget(new QLabel{tr("Grid Layout")}, 0, 0, 1, 2);
        gridLayout->addWidget(new QPushButton{tr("(0,1)")}, 0, 1);
        gridLayout->addWidget(new QPushButton{tr("(1,0)")}, 1, 0);
        gridLayout->addWidget(new QPushButton{tr("(1,1)")}, 1, 1);
        mainLayout->addLayout(gridLayout);

        // Horizontal layout for buttons
        auto* buttonLayout = new QHBoxLayout{};
        buttonLayout->addStretch();  // push buttons to the right
        buttonLayout->addWidget(new QPushButton{tr("OK")});
        buttonLayout->addWidget(new QPushButton{tr("Cancel")});
        mainLayout->addLayout(buttonLayout);

        setWindowTitle(tr("Layout Demo"));
    }
};

int main(int argc, char* argv[]) {
    QApplication app{argc, argv};
    LayoutDemo demo;
    demo.show();
    return app.exec();
}
```

**Layout types:**

- `QVBoxLayout`: vertical stack
- `QHBoxLayout`: horizontal row
- `QGridLayout`: rows and columns (cells can span)
- `QFormLayout`: label-field pairs (uses platform conventions)
- `QStackedLayout`: one visible widget at a time (wizard, tab-like)

**Layout tips:**

- Use `addStretch()` to push widgets apart.
- Set spacing with `layout->setSpacing()` or `layout->setContentsMargins()`.
- Use `QSizePolicy` to control how widgets resize.
- Nest layouts freely.

### 5.3 Common widgets

```cpp
#include <QApplication>
#include <QMainWindow>
#include <QVBoxLayout>
#include <QWidget>
#include <QPushButton>
#include <QLineEdit>
#include <QTextEdit>
#include <QLabel>
#include <QCheckBox>
#include <QRadioButton>
#include <QComboBox>
#include <QSpinBox>
#include <QDoubleSpinBox>
#include <QSlider>
#include <QProgressBar>
#include <QListWidget>
#include <QTableWidget>
#include <QTreeWidget>
#include <QTabWidget>
#include <QGroupBox>
#include <QDateEdit>
#include <QTimeEdit>
#include <QDateTimeEdit>
#include <QButtonGroup>

class WidgetGallery : public QMainWindow {
public:
    explicit WidgetGallery(QWidget* parent = nullptr) : QMainWindow(parent) {
        auto* central = new QWidget{this};
        auto* layout = new QVBoxLayout{central};

        // Buttons
        auto* btnGroup = new QGroupBox{tr("Buttons")};
        auto* btnLayout = new QHBoxLayout{btnGroup};
        btnLayout->addWidget(new QPushButton{tr("Normal")});
        auto* checkBtn = new QPushButton{tr("Checkable")};
        checkBtn->setCheckable(true);
        btnLayout->addWidget(checkBtn);
        btnLayout->addWidget(new QPushButton{tr("Disabled")})->setEnabled(false);
        layout->addWidget(btnGroup);

        // Check boxes and radio buttons
        auto* optionsGroup = new QGroupBox{tr("Options")};
        auto* optionsLayout = new QVBoxLayout{optionsGroup};
        optionsLayout->addWidget(new QCheckBox{tr("Enable feature")});
        optionsLayout->addWidget(new QCheckBox{tr("Send notifications")});

        auto* radioLayout = new QHBoxLayout{};
        auto* radioGroup = new QButtonGroup{this};
        auto* r1 = new QRadioButton{tr("Option A")};
        auto* r2 = new QRadioButton{tr("Option B")};
        auto* r3 = new QRadioButton{tr("Option C")};
        radioGroup->addButton(r1);
        radioGroup->addButton(r2);
        radioGroup->addButton(r3);
        r1->setChecked(true);
        radioLayout->addWidget(r1);
        radioLayout->addWidget(r2);
        radioLayout->addWidget(r3);
        optionsLayout->addLayout(radioLayout);
        layout->addWidget(optionsGroup);

        // Combo box and spin boxes
        auto* inputGroup = new QGroupBox{tr("Input")};
        auto* inputLayout = new QVBoxLayout{inputGroup};

        auto* combo = new QComboBox{};
        combo->addItems({tr("Apple"), tr("Banana"), tr("Cherry")});
        inputLayout->addWidget(combo);

        auto* spin = new QSpinBox{};
        spin->setRange(0, 100);
        spin->setValue(42);
        inputLayout->addWidget(spin);

        auto* dspin = new QDoubleSpinBox{};
        dspin->setRange(0.0, 100.0);
        dspin->setDecimals(2);
        dspin->setValue(3.14);
        inputLayout->addWidget(dspin);

        layout->addWidget(inputGroup);

        // Slider and progress
        auto* sliderGroup = new QGroupBox{tr("Slider and Progress")};
        auto* sliderLayout = new QVBoxLayout{sliderGroup};

        auto* slider = new QSlider{Qt::Horizontal};
        slider->setRange(0, 100);
        auto* progress = new QProgressBar{};
        progress->setRange(0, 100);

        QObject::connect(slider, &QSlider::valueChanged,
                         progress, &QProgressBar::setValue);

        sliderLayout->addWidget(slider);
        sliderLayout->addWidget(progress);
        layout->addWidget(sliderGroup);

        setCentralWidget(central);
        setWindowTitle(tr("Widget Gallery"));
        resize(500, 700);
    }
};
```

### 5.4 Model/View architecture

Qt separates data (model) from presentation (view) using the model/view pattern:

```cpp
#include <QApplication>
#include <QMainWindow>
#include <QVBoxLayout>
#include <QListView>
#include <QTreeView>
#include <QTableView>
#include <QStandardItemModel>
#include <QSplitter>

int main(int argc, char* argv[]) {
    QApplication app{argc, argv};

    // Create a model
    auto* model = new QStandardItemModel{4, 3};  // 4 rows, 3 columns

    model->setHeaderData(0, Qt::Horizontal, QObject::tr("Name"));
    model->setHeaderData(1, Qt::Horizontal, QObject::tr("Age"));
    model->setHeaderData(2, Qt::Horizontal, QObject::tr("Role"));

    // Add data
    struct Person { QString name; int age; QString role; };
    QList<Person> people{
        {"Ada", 28, "Admin"},
        {"Grace", 30, "User"},
        {"Alan", 25, "User"},
        {"Barbara", 35, "Manager"},
    };

    for (int row = 0; row < people.size(); ++row) {
        model->setItem(row, 0, new QStandardItem{people[row].name});
        model->setItem(row, 1, new QStandardItem{QString::number(people[row].age)});
        model->setItem(row, 2, new QStandardItem{people[row].role});
    }

    // Create views (all showing the same model)
    QMainWindow window;

    auto* splitter = new QSplitter{Qt::Horizontal, &window};

    auto* tableView = new QTableView{};
    tableView->setModel(model);
    tableView->setSelectionBehavior(QAbstractItemView::SelectRows);
    tableView->setSortingEnabled(true);
    splitter->addWidget(tableView);

    auto* treeView = new QTreeView{};
    treeView->setModel(model);
    splitter->addWidget(treeView);

    auto* listView = new QListView{};
    listView->setModel(model);
    splitter->addWidget(listView);

    window.setCentralWidget(splitter);
    window.resize(800, 500);
    window.show();

    return app.exec();
}
```

**Custom model:**

```cpp
#include <QAbstractTableModel>
#include <QString>
#include <vector>

struct Contact {
    QString name;
    QString email;
    QString phone;
};

class ContactModel : public QAbstractTableModel {
    Q_OBJECT

    std::vector<Contact> contacts_;

public:
    explicit ContactModel(QObject* parent = nullptr)
        : QAbstractTableModel(parent) {}

    // Required overrides
    int rowCount(const QModelIndex& parent = QModelIndex()) const override {
        if (parent.isValid()) return 0;
        return static_cast<int>(contacts_.size());
    }

    int columnCount(const QModelIndex& parent = QModelIndex()) const override {
        if (parent.isValid()) return 0;
        return 3;  // name, email, phone
    }

    QVariant data(const QModelIndex& index, int role = Qt::DisplayRole) const override {
        if (!index.isValid() || role != Qt::DisplayRole) {
            return {};
        }

        const auto& contact = contacts_[index.row()];
        switch (index.column()) {
            case 0: return contact.name;
            case 1: return contact.email;
            case 2: return contact.phone;
            default: return {};
        }
    }

    QVariant headerData(int section, Qt::Orientation orientation,
                        int role = Qt::DisplayRole) const override {
        if (orientation != Qt::Horizontal || role != Qt::DisplayRole) {
            return {};
        }
        switch (section) {
            case 0: return tr("Name");
            case 1: return tr("Email");
            case 2: return tr("Phone");
            default: return {};
        }
    }

    // Editable model
    bool setData(const QModelIndex& index, const QVariant& value,
                 int role = Qt::EditRole) override {
        if (!index.isValid() || role != Qt::EditRole) return false;

        auto& contact = contacts_[index.row()];
        switch (index.column()) {
            case 0: contact.name = value.toString(); break;
            case 1: contact.email = value.toString(); break;
            case 2: contact.phone = value.toString(); break;
            default: return false;
        }
        emit dataChanged(index, index);
        return true;
    }

    Qt::ItemFlags flags(const QModelIndex& index) const override {
        if (!index.isValid()) return Qt::NoItemFlags;
        return Qt::ItemIsEnabled | Qt::ItemIsSelectable | Qt::ItemIsEditable;
    }

    // Modify data
    void addContact(const Contact& contact) {
        beginInsertRows(QModelIndex(), rowCount(), rowCount());
        contacts_.push_back(contact);
        endInsertRows();
    }

    void removeContact(int row) {
        if (row < 0 || row >= static_cast<int>(contacts_.size())) return;
        beginRemoveRows(QModelIndex(), row, row);
        contacts_.erase(contacts_.begin() + row);
        endRemoveRows();
    }
};
```

### 5.5 Dialogs

```cpp
#include <QApplication>
#include <QMainWindow>
#include <QPushButton>
#include <QVBoxLayout>
#include <QMessageBox>
#include <QInputDialog>
#include <QFileDialog>
#include <QColorDialog>
#include <QFontDialog>
#include <QProgressDialog>

class DialogDemo : public QMainWindow {
public:
    explicit DialogDemo(QWidget* parent = nullptr) : QMainWindow(parent) {
        auto* central = new QWidget{};
        auto* layout = new QVBoxLayout{central};

        auto addButton = [&](const QString& text, auto slot) {
            auto* button = new QPushButton{text};
            connect(button, &QPushButton::clicked, this, slot);
            layout->addWidget(button);
        };

        addButton(tr("Message"), &DialogDemo::showMessage);
        addButton(tr("Question"), &DialogDemo::showQuestion);
        addButton(tr("Input"), &DialogDemo::showInput);
        addButton(tr("File"), &DialogDemo::showFileDialog);
        addButton(tr("Color"), &DialogDemo::showColorDialog);
        addButton(tr("Font"), &DialogDemo::showFontDialog);

        setCentralWidget(central);
        resize(400, 300);
    }

private:
    void showMessage() {
        QMessageBox::information(this, tr("Info"), tr("Operation completed"));
    }

    void showQuestion() {
        auto reply = QMessageBox::question(
            this, tr("Confirm"),
            tr("Are you sure?"),
            QMessageBox::Yes | QMessageBox::No
        );
        if (reply == QMessageBox::Yes) {
            // user confirmed
        }
    }

    void showInput() {
        bool ok;
        QString text = QInputDialog::getText(
            this, tr("Input"), tr("Name:"), QLineEdit::Normal,
            QString{}, &ok
        );
        if (ok && !text.isEmpty()) {
            qDebug() << "Entered:" << text;
        }
    }

    void showFileDialog() {
        QString filename = QFileDialog::getOpenFileName(
            this, tr("Open File"), QDir::homePath(),
            tr("All Files (*)")
        );
    }

    void showColorDialog() {
        QColor color = QColorDialog::getColor(Qt::white, this);
    }

    void showFontDialog() {
        bool ok;
        QFont font = QFontDialog::getFont(&ok, QFont{}, this);
    }
};
```

### 5.6 Resource system

Qt's resource system embeds files (icons, images, stylesheets) into the executable:

**1. Create a resource file (`resources.qrc`):**

```xml
<!DOCTYPE RCC>
<RCC version="1.0">
    <qresource prefix="/">
        <file>icons/new.png</file>
        <file>icons/open.png</file>
        <file>icons/save.png</file>
        <file>styles/main.qss</file>
    </qresource>
</RCC>
```

**2. Add to CMakeLists.txt:**

```cmake
qt_add_resources(MyApp_RESOURCES resources.qrc)
target_sources(MyApp PRIVATE ${MyApp_RESOURCES})
```

**3. Use in code:**

```cpp
QIcon icon{":/icons/new.png"};
QFile styleFile{":/styles/main.qss"};
styleFile.open(QFile::ReadOnly);
app.setStyleSheet(styleFile.readAll());
```

### 5.7 Styling with Qt Style Sheets

Qt Style Sheets are similar to CSS:

```cpp
app.setStyleSheet(R"(
    QMainWindow {
        background-color: #f5f5f5;
    }

    QPushButton {
        background-color: #0066cc;
        color: white;
        border: none;
        padding: 8px 16px;
        border-radius: 4px;
        font-size: 13px;
    }

    QPushButton:hover {
        background-color: #0052a3;
    }

    QPushButton:pressed {
        background-color: #003d7a;
    }

    QPushButton:disabled {
        background-color: #cccccc;
    }

    QLineEdit {
        border: 1px solid #ddd;
        border-radius: 4px;
        padding: 6px;
    }

    QLineEdit:focus {
        border-color: #0066cc;
    }

    QGroupBox {
        border: 1px solid #ddd;
        border-radius: 4px;
        margin-top: 12px;
        padding-top: 12px;
    }

    QGroupBox::title {
        subcontrol-origin: margin;
        left: 10px;
        padding: 0 5px;
    }

    QTableWidget {
        gridline-color: #e0e0e0;
        selection-background-color: #0066cc;
    }

    QHeaderView::section {
        background-color: #f0f0f0;
        padding: 6px;
        border: none;
        border-bottom: 2px solid #ddd;
    }

    QScrollBar:vertical {
        border: none;
        background: #f0f0f0;
        width: 10px;
    }

    QScrollBar::handle:vertical {
        background: #c0c0c0;
        border-radius: 5px;
        min-height: 20px;
    }
)");
```

### Exercise 5: Task manager desktop app

Build the GUI version of the task scheduler.

**Requirements:**

- `QMainWindow` with menu bar (File, Edit, View), toolbar, and status bar
- Task list in a `QTableView` with a custom `QAbstractTableModel`
- Add/Edit task dialog (`QDialog` with `QFormLayout`)
- Filter toolbar (combo boxes for status, priority, project)
- Search box with real-time filtering (use `QSortFilterProxyModel`)
- Task details panel (splitter with table on left, details on right)
- Persist data using JSON (`QJsonDocument`)
- Save window geometry and state in `QSettings`
- Keyboard shortcuts for common actions
- Context menu on tasks (right-click)

**Technical requirements:**

- Custom model derived from `QAbstractTableModel`
- Signals and slots for all interactions
- Proper layout management (resizable, works at different window sizes)
- Style sheet for polished appearance
- Resource file for icons

### Project 5: Code snippet manager

Build a desktop application for managing code snippets.

**Features:**

- Snippet list with search and filter by language/tags
- Add/edit dialog with syntax highlighting (`QSyntaxHighlighter`)
- Code editor widget with line numbers
- Copy to clipboard button
- Categories and tags
- Import/export snippets as JSON
- Favorite/bookmark snippets
- Syntax highlighting for common languages (C++, Python, JavaScript)

**Technical requirements:**

- Custom `QSyntaxHighlighter` subclass
- Custom `QAbstractTableModel`
- `QTreeView` for category hierarchy
- `QSplitter` for resizable panels
- `QSettings` for persistence of window state and preferences
- `QShortcut` for keyboard shortcuts
- Style sheets for theming

## Module 6: Advanced Qt

### 6.1 Threading and concurrency

Qt provides several threading primitives. The rule: never touch GUI from a non-main thread.

```cpp
#include <QApplication>
#include <QMainWindow>
#include <QPushButton>
#include <QVBoxLayout>
#include <QLabel>
#include <QProgressBar>
#include <QThread>
#include <QtConcurrent>
#include <QFutureWatcher>
#include <QMutex>
#include <QWaitCondition>
#include <iostream>

// Worker object (QObject-based threading)
class Worker : public QObject {
    Q_OBJECT

public:
    explicit Worker(QObject* parent = nullptr) : QObject(parent) {}

public slots:
    void doWork() {
        for (int i = 0; i <= 100; ++i) {
            QThread::msleep(50);  // simulate work
            emit progressChanged(i);
        }
        emit workFinished();
    }

signals:
    void progressChanged(int value);
    void workFinished();
};

class ThreadingDemo : public QMainWindow {
    Q_OBJECT

public:
    explicit ThreadingDemo(QWidget* parent = nullptr) : QMainWindow(parent) {
        auto* central = new QWidget{};
        auto* layout = new QVBoxLayout{central};

        progressBar = new QProgressBar{};
        progressBar->setRange(0, 100);
        layout->addWidget(progressBar);

        statusLabel = new QLabel{tr("Ready")};
        layout->addWidget(statusLabel);

        auto* startButton = new QPushButton{tr("Start Worker Thread")};
        connect(startButton, &QPushButton::clicked, this, &ThreadingDemo::startWorker);
        layout->addWidget(startButton);

        auto* concurrentButton = new QPushButton{tr("Run Concurrent")};
        connect(concurrentButton, &QPushButton::clicked, this, &ThreadingDemo::runConcurrent);
        layout->addWidget(concurrentButton);

        setCentralWidget(central);
        resize(400, 200);
    }

private:
    QProgressBar* progressBar;
    QLabel* statusLabel;

    void startWorker() {
        auto* thread = new QThread{this};
        auto* worker = new Worker{};  // no parent (will be moved)

        worker->moveToThread(thread);

        connect(thread, &QThread::started, worker, &Worker::doWork);
        connect(worker, &Worker::progressChanged, progressBar, &QProgressBar::setValue);
        connect(worker, &Worker::workFinished, this, [this, thread, worker]() {
            statusLabel->setText(tr("Completed"));
            thread->quit();
            worker->deleteLater();
            thread->deleteLater();
        });

        thread->start();
        statusLabel->setText(tr("Working..."));
    }

    void runConcurrent() {
        // QtConcurrent runs a function in a thread pool
        auto* watcher = new QFutureWatcher<int>{this};

        connect(watcher, &QFutureWatcher<int>::finished, this, [this, watcher]() {
            statusLabel->setText(tr("Result: %1").arg(watcher->result()));
            watcher->deleteLater();
        });

        QFuture<int> future = QtConcurrent::run([]() -> int {
            // This runs in a thread pool thread
            int sum = 0;
            for (int i = 1; i <= 100; ++i) {
                sum += i;
                QThread::msleep(10);
            }
            return sum;
        });

        watcher->setFuture(future);
        statusLabel->setText(tr("Computing..."));
    }
};
```

**Threading rules:**

- GUI updates only from the main thread. Use signals and slots (connections are thread-safe when using queued connections, which is the default for cross-thread connections).
- `QObject::moveToThread()` moves an object to a different thread. The object's slots will execute in that thread.
- `QtConcurrent::run()` for simple one-off background work.
- `QMutex`, `QReadWriteLock`, `QSemaphore` for synchronization when accessing shared data.

### 6.2 Networking

```cpp
#include <QApplication>
#include <QMainWindow>
#include <QPushButton>
#include <QVBoxLayout>
#include <QTextEdit>
#include <QNetworkAccessManager>
#include <QNetworkReply>
#include <QJsonDocument>
#include <QJsonObject>
#include <QJsonArray>
#include <QUrl>
#include <QUrlQuery>

class NetworkDemo : public QMainWindow {
    Q_OBJECT

public:
    explicit NetworkDemo(QWidget* parent = nullptr) : QMainWindow(parent) {
        manager = new QNetworkAccessManager{this};

        auto* central = new QWidget{};
        auto* layout = new QVBoxLayout{central};

        auto* fetchButton = new QPushButton{tr("Fetch Users")};
        connect(fetchButton, &QPushButton::clicked, this, &NetworkDemo::fetchUsers);
        layout->addWidget(fetchButton);

        output = new QTextEdit{};
        output->setReadOnly(true);
        layout->addWidget(output);

        setCentralWidget(central);
        resize(500, 400);
    }

private:
    QNetworkAccessManager* manager;
    QTextEdit* output;

    void fetchUsers() {
        QUrl url{"https://jsonplaceholder.typicode.com/users"};
        QNetworkRequest request{url};
        request.setHeader(QNetworkRequest::ContentTypeHeader, "application/json");

        QNetworkReply* reply = manager->get(request);

        connect(reply, &QNetworkReply::finished, this, [this, reply]() {
            reply->deleteLater();

            if (reply->error() != QNetworkReply::NoError) {
                output->setText(tr("Error: %1").arg(reply->errorString()));
                return;
            }

            QByteArray data = reply->readAll();
            QJsonDocument doc = QJsonDocument::fromJson(data);
            QJsonArray users = doc.array();

            QString text;
            for (const QJsonValue& value : users) {
                QJsonObject user = value.toObject();
                text += tr("%1 (%2)\n")
                    .arg(user["name"].toString())
                    .arg(user["email"].toString());
            }
            output->setText(text);
        });
    }

    void postData() {
        QUrl url{"https://jsonplaceholder.typicode.com/posts"};
        QNetworkRequest request{url};
        request.setHeader(QNetworkRequest::ContentTypeHeader, "application/json");

        QJsonObject body;
        body["title"] = "Test Post";
        body["body"] = "This is a test post from Qt";
        body["userId"] = 1;

        QJsonDocument doc{body};
        QNetworkReply* reply = manager->post(request, doc.toJson());

        connect(reply, &QNetworkReply::finished, this, [reply]() {
            reply->deleteLater();
            qDebug() << "Response:" << reply->readAll();
        });
    }
};
```

### 6.3 Database access with Qt SQL

```cpp
#include <QApplication>
#include <QMainWindow>
#include <QTableView>
#include <QSqlDatabase>
#include <QSqlQuery>
#include <QSqlTableModel>
#include <QSqlError>
#include <QPushButton>
#include <QVBoxLayout>
#include <QDebug>

class DatabaseDemo : public QMainWindow {
    Q_OBJECT

public:
    explicit DatabaseDemo(QWidget* parent = nullptr) : QMainWindow(parent) {
        // Open database
        QSqlDatabase db = QSqlDatabase::addDatabase("QSQLITE");
        db.setDatabaseName("contacts.db");

        if (!db.open()) {
            qCritical() << "Failed to open database:" << db.lastError().text();
            return;
        }

        // Create table
        QSqlQuery query;
        query.exec(R"(
            CREATE TABLE IF NOT EXISTS contacts (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                email TEXT,
                phone TEXT
            )
        )");

        // Insert sample data
        query.exec("DELETE FROM contacts");  // clean start
        query.prepare("INSERT INTO contacts (name, email, phone) VALUES (?, ?, ?)");
        query.addBindValue("Ada");
        query.addBindValue("ada@example.com");
        query.addBindValue("555-0100");
        query.exec();

        query.addBindValue("Grace");
        query.addBindValue("grace@example.com");
        query.addBindValue("555-0200");
        query.exec();

        // Set up view
        auto* central = new QWidget{};
        auto* layout = new QVBoxLayout{central};

        auto* tableView = new QTableView{};

        // QSqlTableModel: editable model backed by a database table
        auto* model = new QSqlTableModel{this, db};
        model->setTable("contacts");
        model->setEditStrategy(QSqlTableModel::OnFieldChange);
        model->select();

        model->setHeaderData(0, Qt::Horizontal, tr("ID"));
        model->setHeaderData(1, Qt::Horizontal, tr("Name"));
        model->setHeaderData(2, Qt::Horizontal, tr("Email"));
        model->setHeaderData(3, Qt::Horizontal, tr("Phone"));

        tableView->setModel(model);
        tableView->hideColumn(0);  // hide ID column

        auto* addButton = new QPushButton{tr("Add Contact")};
        connect(addButton, &QPushButton::clicked, this, [model]() {
            int row = model->rowCount();
            model->insertRow(row);
            model->setData(model->index(row, 1), tr("New Contact"));
        });

        layout->addWidget(tableView);
        layout->addWidget(addButton);

        setCentralWidget(central);
        resize(600, 400);
    }
};
```

### 6.4 Internationalization

Qt's translation system marks user-visible strings with `tr()`:

```cpp
// All user-visible strings wrapped in tr()
label->setText(tr("Hello, world"));
action->setToolTip(tr("Save the current document"));
QMessageBox::information(this, tr("Success"), tr("File saved"));
```

**Workflow:**

1. Mark all strings with `tr()`.
2. Add to `.pro` or `CMakeLists.txt`:

```cmake
qt_add_translations(MyApp
    TS_FILES
        translations/MyApp_de.ts
        translations/MyApp_fr.ts
)
```

1. Generate translation files:

```bash
lupdate main.cpp mainwindow.cpp -ts translations/MyApp_de.ts
```

1. Edit `.ts` files with Qt Linguist.
2. Compile `.ts` to `.qm`:

```bash
lrelease translations/MyApp_de.ts
```

1. Load translation at runtime:

```cpp
QTranslator translator;
if (translator.load("MyApp_de", ":/translations")) {
    app.installTranslator(&translator);
}
```

### 6.5 Drag and drop

```cpp
#include <QApplication>
#include <QMainWindow>
#include <QListWidget>
#include <QMimeData>
#include <QDragEnterEvent>
#include <QDropEvent>

class DragListWidget : public QListWidget {
public:
    explicit DragListWidget(QWidget* parent = nullptr)
        : QListWidget(parent)
    {
        setAcceptDrops(true);
        setDragEnabled(true);
        setDropIndicatorShown(true);
        setDefaultDropAction(Qt::MoveAction);
    }

protected:
    void dragEnterEvent(QDragEnterEvent* event) override {
        if (event->mimeData()->hasFormat("application/x-list-item")) {
            event->acceptProposedAction();
        }
    }

    void dragMoveEvent(QDragMoveEvent* event) override {
        event->acceptProposedAction();
    }

    void startDrag(Qt::DropActions supportedActions) override {
        auto* item = currentItem();
        if (!item) return;

        auto* mimeData = new QMimeData{};
        mimeData->setData("application/x-list-item", item->text().toUtf8());

        auto* drag = new QDrag{this};
        drag->setMimeData(mimeData);
        drag->exec(supportedActions);
    }
};
```

### 6.6 Unit testing with Qt Test

```cpp
#include <QtTest>
#include <QString>

class TestStringOperations : public QObject {
    Q_OBJECT

private slots:
    void test_toUpper() {
        QString str = "hello";
        QCOMPARE(str.toUpper(), QString("HELLO"));
    }

    void test_split() {
        QString str = "a,b,c";
        QStringList parts = str.split(',');
        QCOMPARE(parts.size(), 3);
        QCOMPARE(parts[0], QString("a"));
    }

    void test_number_conversion() {
        bool ok;
        int value = QString("42").toInt(&ok);
        QVERIFY(ok);
        QCOMPARE(value, 42);
    }

    void test_empty_string() {
        QString empty;
        QVERIFY(empty.isEmpty());
        QVERIFY(empty.isNull());
    }

    // Data-driven test
    void test_palindrome_data() {
        QTest::addColumn<QString>("string");
        QTest::addColumn<bool>("expected");

        QTest::newRow("empty") << QString("") << true;
        QTest::newRow("single") << QString("a") << true;
        QTest::newRow("radar") << QString("radar") << true;
        QTest::newRow("hello") << QString("hello") << false;
    }

    void test_palindrome() {
        QFETCH(QString, string);
        QFETCH(bool, expected);

        QString reversed = string;
        std::reverse(reversed.begin(), reversed.end());
        QCOMPARE(string == reversed, expected);
    }
};

QTEST_MAIN(TestStringOperations)
#include "test_string_operations.moc"
```

Run tests:

```bash
qmake -project "QT += testlib"
qmake
make
./test_string_operations
```

### Exercise 6: Multi-threaded file indexer

Build a desktop application that indexes files in a directory tree using background threads.

**Requirements:**

- Worker threads scan directories and collect file metadata (name, size, modified date)
- Main thread displays results in a `QTableView` with a custom model
- Progress bar showing scan progress
- Cancel button to stop scanning
- Results filterable by file extension and size
- Index persists to SQLite database via `QSqlTableModel`
- Status updates via signals from worker to main thread

### Project 6: Music player

Build a feature-complete desktop music player.

**Features:**

- Library view with `QTreeView` (artist → album → tracks)
- Playlist (drag and drop reordering)
- Playback controls (play, pause, stop, next, previous, shuffle, repeat)
- Seek slider and volume control
- Metadata display (album art, artist, title, album)
- Search and filter
- Save/load playlists
- Last.fm scrobbling (optional)
- System tray integration

**Technical requirements:**

- `QMediaPlayer` for audio playback
- Custom model/view for library
- SQLite database for library metadata
- Background threads for library scanning
- `QSettings` for preferences
- Resource files for icons
- Style sheets for custom appearance

## Capstone project

Build a complete **project management desktop application** combining everything from this course.

**Core features:**

- **Project management**: Create, edit, delete projects. Each project has a name, description, start date, deadline.
- **Task board**: Kanban-style view with columns (Backlog, To Do, In Progress, Review, Done). Cards can be dragged between columns.
- **Task details**: Title, description, assignee, priority (enum), due date, estimated hours, tags, dependencies.
- **Gantt chart view**: Timeline visualization of tasks with dependencies (use custom `QWidget` painting).
- **Calendar view**: Tasks displayed on a calendar by due date.
- **Reporting**: Burndown chart, tasks per project, completion rate (custom painted charts).
- **Data persistence**: SQLite database with proper schema and migrations.
- **Search and filter**: Full-text search across all tasks, filter by any field.
- **Import/Export**: CSV and JSON import/export.
- **User preferences**: Theme (light/dark), default view, keyboard shortcuts.

**Technical requirements:**

1. **Architecture**:
   - Layered design: models, services, UI
   - Signals and slots for cross-component communication
   - Worker threads for long operations (file I/O, export)

2. **Models**:
   - Custom `QAbstractTableModel` for task list
   - Custom `QAbstractListModel` for kanban columns
   - `QSqlTableModel` for database-backed views

3. **Views**:
   - `QTableView` with custom delegates (priority colors, due date formatting)
   - Custom `QWidget` for Gantt chart (manual painting with `QPainter`)
   - `QCalendarWidget` subclass for calendar view
   - `QTreeView` for project hierarchy

4. **Database**:
   - SQLite with `QSqlDatabase`
   - Proper schema with foreign keys
   - Repository pattern for data access

5. **UI**:
   - `QMainWindow` with menus, toolbars, status bar
   - `QSplitter` for resizable panels
   - `QTabWidget` or `QStackedWidget` for switching views
   - Style sheets for polished appearance
   - Keyboard shortcuts and context menus

6. **Quality**:
   - Unit tests with Qt Test
   - Proper error handling
   - Internationalization-ready (`tr()` on all strings)

## Tools and resources

**Development tools:**

- Qt Creator - the official Qt IDE
- Qt Designer - visual UI layout tool (built into Qt Creator)
- Qt Linguist - translation tool
- CMake - build system (preferred for Qt 6)
- Git - version control

**Debugging tools:**

- Qt Creator's integrated debugger
- GammaRay - runtime introspection for Qt applications
- Qt Inspector - inspect widget trees at runtime

**Documentation:**

- doc.qt.io - official Qt documentation (excellent, comprehensive)
- cppreference.com - definitive C++ reference
- qt-book.com - Qt documentation and tutorials

**Books:**

- "C++ Primer" (5th Edition) - Lippman, Lajoie, Moo
- "Effective Modern C++" - Scott Meyers
- "C++ Software Design" - Klaus Iglberger
- "Qt 6 C++ GUI Programming Cookbook" - Lee Zhi Eng

**Build commands:**

CMakeLists.txt template:

```cmake
cmake_minimum_required(VERSION 3.16)
project(MyApp VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

find_package(Qt6 REQUIRED COMPONENTS Widgets Sql Network)

qt_add_executable(MyApp
    main.cpp
    mainwindow.cpp
    mainwindow.h
    resources.qrc
)

target_link_libraries(MyApp PRIVATE
    Qt6::Widgets
    Qt6::Sql
    Qt6::Network
)
```

Build:

```bash
mkdir build && cd build
cmake ..
cmake --build .
```

## What comes next

**Deeper Qt:**

- QML and Qt Quick - declarative UI, modern alternative to widgets
- Qt for WebAssembly - run Qt apps in the browser
- Qt for Android/iOS - mobile deployment
- Qt Charts, Qt Data Visualization - built-in charting
- Qt WebEngine - embed Chromium browser

**Deeper C++:**

- Template metaprogramming - compile-time computation with templates
- Concepts (C++20) - constraints on template parameters
- Coroutines (C++20) - async/await for C++
- Low-latency and embedded C++ - real-time constraints
- C++ Core Guidelines - best practices by Bjarne Stroustrup and Herb Sutter

**Architecture:**

- Design patterns in C++ (MVC, Observer, Factory, Command)
- Plugin systems with Qt
- IPC (inter-process communication) with Qt or native APIs
- Testing strategies: unit, integration, GUI testing (Squish, TestComplete)

**Deployment:**

- Static vs dynamic linking
- Packaging for Windows (NSIS, WiX), macOS (DMG, notarization), Linux (AppImage, Flatpak)
- Qt Installer Framework
- CI/CD for Qt applications (GitHub Actions, Jenkins)
