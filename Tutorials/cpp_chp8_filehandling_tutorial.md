# Chapter 8: File Handling & Exceptions in C++

> Exam-relevant extra chapter (DU B.Sc. CS — Programming Using C++)

---

## Table of Contents

1. [Introduction to Streams](#1-introduction-to-streams)
2. [Opening & Closing Files](#2-opening--closing-files)
3. [Reading & Writing Text Files](#3-reading--writing-text-files)
4. [File Pointers](#4-file-pointers)
5. [Binary File Handling](#5-binary-file-handling)
6. [Practical File Programs](#6-practical-file-programs)
7. [Exception Handling Basics](#7-exception-handling-basics)
8. [Multiple Catch Blocks & catch(...)](#8-multiple-catch-blocks--catch)
9. [Re-throwing Exceptions & throw()](#9-re-throwing-exceptions--throw)
10. [User-Defined Exceptions](#10-user-defined-exceptions)
11. [Practical Programs — Exceptions](#11-practical-programs--exceptions)

---

## 1. Introduction to Streams

C++ file handling is built on the `<fstream>` header, which provides three stream classes:

| Class | Purpose | Inherits from |
|---|---|---|
| `ifstream` | Input file stream (reading) | `istream` |
| `ofstream` | Output file stream (writing) | `ostream` |
| `fstream` | Both input and output | `iostream` |

```cpp
#include <fstream>
using namespace std;

ifstream fin;    // for reading
ofstream fout;   // for writing
fstream  fio;    // for both
```

### Key Points
- All three are part of the C++ Standard Library's stream hierarchy (same family as `cin`/`cout`).
- A stream object acts as an interface between the program and a file on disk.
- Always `#include <fstream>` (and `<iostream>` if also using `cin`/`cout`).

---

## 2. Opening & Closing Files

A file can be opened either via the constructor or via the `open()` member function.

```cpp
ofstream fout("data.txt");          // open at declaration
// or
ofstream fout;
fout.open("data.txt");              // open later
```

### File Modes

| Mode flag | Meaning |
|---|---|
| `ios::in` | Open for reading |
| `ios::out` | Open for writing (truncates existing content by default) |
| `ios::app` | Append — writes are always added at the end |
| `ios::ate` | Open and seek to end immediately (but writes can occur anywhere) |
| `ios::trunc` | Truncate file to zero length if it exists |
| `ios::binary` | Open in binary mode (no text translation) |

Modes can be combined with the bitwise OR `|`:

```cpp
fstream file("records.dat", ios::in | ios::out | ios::binary);
```

### Checking & Closing

```cpp
ofstream fout("data.txt");
if (!fout) {
    cout << "Error opening file!" << endl;
}
// ... use file ...
fout.close();
```

### Key Points
- `ios::app` vs `ios::ate`: `app` forces every write to the end of the file; `ate` only positions the pointer at the end once, after which the pointer can move.
- Always check if the file opened successfully (`if (!file)` or `file.fail()`) before using it.
- Always call `close()` when done — resources are released, and some data may not flush to disk otherwise.

---

## 3. Reading & Writing Text Files

### Writing with `<<`

```cpp
ofstream fout("data.txt");
fout << "Hello, file!" << endl;
fout << 42 << " " << 3.14 << endl;
fout.close();
```

### Reading with `>>`

```cpp
ifstream fin("data.txt");
string word;
int n; double d;
fin >> word >> n >> d;
fin.close();
```

> `>>` stops at whitespace — not suitable for reading full lines with spaces.

### Reading full lines with `getline()`

```cpp
ifstream fin("data.txt");
string line;
while (getline(fin, line)) {
    cout << line << endl;
}
fin.close();
```

### Character-by-character with `get()` / `put()`

```cpp
ofstream fout("out.txt");
fout.put('A');            // write a single char

ifstream fin("out.txt");
char ch;
while (fin.get(ch)) {     // read a single char, returns false at EOF
    cout << ch;
}
```

### Key Points
- `>>` is token-based (stops at whitespace); `getline()` reads an entire line including spaces.
- `fin.get(ch)` returns the stream itself, which converts to `false` on failure/EOF — this makes it usable directly as a loop condition.
- `eof()` should be checked **after** a failed read, not used as the loop condition directly (a common bug: `while (!fin.eof())` often processes the last line twice).

---

## 4. File Pointers

Every file stream maintains two internal position pointers:

| Pointer | Used for | Get position | Set position |
|---|---|---|---|
| **get pointer** | reading | `tellg()` | `seekg(pos)` |
| **put pointer** | writing | `tellp()` | `seekp(pos)` |

```cpp
fstream file("data.txt", ios::in | ios::out);

file.seekg(0, ios::end);        // move get-pointer to end
long size = file.tellg();       // size of file in bytes

file.seekg(0, ios::beg);        // move back to start
file.seekp(10, ios::cur);       // move put-pointer 10 bytes forward from current position
```

`seekg`/`seekp` take an offset and an optional reference point:

| Reference | Meaning |
|---|---|
| `ios::beg` | from beginning of file (default) |
| `ios::cur` | from current position |
| `ios::end` | from end of file |

### Key Points
- `tellg()`/`tellp()` return the current byte offset — useful for computing file size.
- `seekg`/`seekp` allow random access to any byte in the file, not just sequential reading.
- For an `fstream` opened with both `in` and `out`, the get and put pointers are often the same position unless moved independently.

---

## 5. Binary File Handling

Binary mode writes/reads raw bytes (no newline translation, no text formatting) — used for structs/objects, and is faster for large structured data.

```cpp
struct Student {
    int roll;
    char name[20];
    float marks;
};

// Writing
ofstream fout("students.dat", ios::binary);
Student s1 = {1, "Ankith", 88.5};
fout.write(reinterpret_cast<char*>(&s1), sizeof(Student));
fout.close();

// Reading
ifstream fin("students.dat", ios::binary);
Student s2;
fin.read(reinterpret_cast<char*>(&s2), sizeof(Student));
fin.close();
cout << s2.roll << " " << s2.name << " " << s2.marks;
```

### Reading multiple records

```cpp
ifstream fin("students.dat", ios::binary);
Student s;
while (fin.read(reinterpret_cast<char*>(&s), sizeof(Student))) {
    cout << s.roll << " " << s.name << " " << s.marks << endl;
}
```

### Key Points
- `write()`/`read()` operate on raw memory — the exact struct/class layout must match between write and read.
- `reinterpret_cast<char*>` is required because `write()`/`read()` expect a `char*` buffer.
- Binary mode avoids precision loss (e.g., for floats) and is more compact than text mode.
- A class with pointers or dynamic members should **not** be written this way directly — only the pointer value would be stored, not the pointed-to data.

---

## 6. Practical File Programs

### (a) Count words, vowels, and spaces in a file

```cpp
#include <iostream>
#include <fstream>
#include <cctype>
using namespace std;

int main() {
    ifstream fin("input.txt");
    char ch;
    int words = 0, vowels = 0, spaces = 0;
    bool inWord = false;

    while (fin.get(ch)) {
        if (isspace(ch)) {
            spaces++;
            inWord = false;
        } else {
            if (!inWord) { words++; inWord = true; }
            char lower = tolower(ch);
            if (lower=='a'||lower=='e'||lower=='i'||lower=='o'||lower=='u') vowels++;
        }
    }
    fin.close();
    cout << "Words: " << words << ", Vowels: " << vowels << ", Spaces: " << spaces << endl;
    return 0;
}
```

### (b) Copy a file, replacing consecutive blank spaces with a single space

```cpp
#include <iostream>
#include <fstream>
#include <cctype>
using namespace std;

int main() {
    ifstream fin("input.txt");
    ofstream fout("out.dat");
    char ch;
    bool lastWasSpace = false;

    while (fin.get(ch)) {
        if (ch == ' ') {
            if (!lastWasSpace) fout.put(ch);
            lastWasSpace = true;
        } else {
            fout.put(ch);
            lastWasSpace = false;
        }
    }
    fin.close();
    fout.close();
    return 0;
}
```

### (c) Copy a text file with every line's words in reverse order

```cpp
#include <iostream>
#include <fstream>
#include <sstream>
#include <vector>
using namespace std;

int main() {
    ifstream fin("A.txt");
    ofstream fout("B.txt");
    string line;

    while (getline(fin, line)) {
        stringstream ss(line);
        vector<string> words;
        string w;
        while (ss >> w) words.push_back(w);

        for (int i = words.size() - 1; i >= 0; i--) {
            fout << words[i];
            if (i != 0) fout << " ";
        }
        fout << endl;
    }
    fin.close();
    fout.close();
    return 0;
}
```

---

## 7. Exception Handling Basics

Exceptions let a program detect and handle run-time errors (divide-by-zero, invalid input, out-of-range access) without crashing.

```cpp
#include <iostream>
using namespace std;

double divide(double a, double b) {
    if (b == 0)
        throw "Division by zero!";   // throw a value
    return a / b;
}

int main() {
    try {
        cout << divide(10, 2) << endl;
        cout << divide(5, 0) << endl;   // throws
    }
    catch (const char* msg) {
        cout << "Error: " << msg << endl;
    }
    cout << "Program continues..." << endl;
    return 0;
}
```

### Flow

1. Code that might fail is placed inside a `try` block.
2. `throw` raises an exception (any type — `int`, `string`, `const char*`, or a custom class object).
3. Control jumps to the matching `catch` block based on the thrown type.
4. Execution resumes after the `try`/`catch` construct (the program does **not** crash).

### Key Points
- If no matching `catch` is found, `std::terminate()` is called and the program aborts.
- Only code *after* the point of `throw` inside the `try` block is skipped — code after the `try`/`catch` block runs normally.
- The thrown object's type must match the catch parameter type (or be convertible to it / a base class of it).

---

## 8. Multiple Catch Blocks & catch(...)

A single `try` block can be followed by several `catch` blocks, each handling a different exception type. They are checked **in order**, top to bottom.

```cpp
#include <iostream>
using namespace std;

void process(int code) {
    if (code == 1) throw 10;                       // int
    if (code == 2) throw 3.14;                      // double
    if (code == 3) throw string("custom error");    // string
}

int main() {
    for (int i = 1; i <= 3; i++) {
        try {
            process(i);
        }
        catch (int e) {
            cout << "Caught int: " << e << endl;
        }
        catch (double e) {
            cout << "Caught double: " << e << endl;
        }
        catch (string& e) {
            cout << "Caught string: " << e << endl;
        }
    }
    return 0;
}
```

### `catch(...)` — catch-all handler

```cpp
try {
    process(99);
}
catch (int e) {
    cout << "int error";
}
catch (...) {                 // matches ANY exception type
    cout << "Unknown exception occurred";
}
```

### Key Points
- `catch(...)` must be placed **last** — it matches everything, so any catch block after it would be unreachable (compiler error in some compilers, dead code in others).
- Order matters for class hierarchies too: a derived-class `catch` must come before a base-class `catch`, otherwise the base version catches it first.
- `catch(...)` does not give access to the exception's value/type — only that *something* was thrown.

---

## 9. Re-throwing Exceptions & throw()

### Re-throwing with `throw;`

A `catch` block can pass the same exception further up the call stack using a bare `throw;` (no operand).

```cpp
#include <iostream>
using namespace std;

void innerFunction() {
    try {
        throw "y";
    }
    catch (const char*) {
        cout << "Exception inside innerFunction\n";
        throw;    // re-throw the SAME exception to the caller
    }
}

int main() {
    cout << "Now main starts\n";
    try {
        innerFunction();
    }
    catch (const char*) {
        cout << "Exception inside main\n";
    }
    cout << "Now main ends\n";
    return 0;
}
```
**Output:**
```
Now main starts
Exception inside innerFunction
Exception inside main
Now main ends
```

### `throw()` — exception specification (legacy)

```cpp
void fun(float x) throw();      // promises NOT to throw any exception
```

- This is a pre-C++11 **dynamic exception specification**. `throw()` meant "this function throws nothing."
- If the function *did* throw, `std::unexpected()` was called, typically terminating the program.
- **Deprecated** in modern C++; replaced by the `noexcept` specifier:

```cpp
void fun(float x) noexcept;     // modern equivalent
```

### Key Points
- `throw;` (no operand) only works correctly **inside a catch block** — it rethrows whatever was just caught, preserving its original type.
- `throw;` is different from `throw e;` — the latter re-throws a *copy* of `e`, which can slice a derived-type exception down to the base type if `e` was caught by base-class reference.
- Exception specifications (`throw()`) are a legacy feature; prefer `noexcept` in new code.

---

## 10. User-Defined Exceptions

Custom exception classes allow richer error information than a plain string or int. By convention they derive from `std::exception` and override `what()`.

```cpp
#include <iostream>
#include <exception>
using namespace std;

class InvalidAgeException : public exception {
    string message;
public:
    InvalidAgeException(string msg) : message(msg) {}
    const char* what() const noexcept override {
        return message.c_str();
    }
};

void setAge(int age) {
    if (age < 0 || age > 120)
        throw InvalidAgeException("Age must be between 0 and 120");
    cout << "Age set to " << age << endl;
}

int main() {
    try {
        setAge(150);
    }
    catch (const InvalidAgeException& e) {
        cout << "Caught: " << e.what() << endl;
    }
    return 0;
}
```

### Key Points
- Deriving from `std::exception` lets a single `catch (const exception& e)` catch any standard **or** user-defined exception type consistently.
- `what()` should be declared `const noexcept` to match the base class signature.
- Custom exception classes can carry extra data (error codes, context) beyond just a message string.
- Always catch user-defined/standard exceptions **by reference** (`const MyException&`) to avoid slicing and unnecessary copying.

---

## 11. Practical Programs — Exceptions

### (a) Division-by-zero handling

```cpp
#include <iostream>
using namespace std;

int main() {
    int x, y;
    cout << "Enter numerator and denominator: ";
    cin >> x >> y;
    try {
        if (y == 0) throw runtime_error("Cannot divide by zero");
        cout << "Result: " << (double)x / y << endl;
    }
    catch (const runtime_error& e) {
        cout << "Error: " << e.what() << endl;
    }
    return 0;
}
```

### (b) Invalid triangle sides (user-defined exception)

```cpp
#include <iostream>
#include <exception>
using namespace std;

class InvalidTriangleException : public exception {
public:
    const char* what() const noexcept override {
        return "Invalid triangle: sides do not satisfy the triangle inequality";
    }
};

class Triangle {
    double a, b, c;
public:
    Triangle(double x, double y, double z) : a(x), b(y), c(z) {
        if (a + b <= c || b + c <= a || a + c <= b)
            throw InvalidTriangleException();
    }
    double area() {
        double s = (a + b + c) / 2;
        return sqrt(s * (s-a) * (s-b) * (s-c));
    }
};

int main() {
    try {
        Triangle t(1, 2, 10);   // invalid
    }
    catch (const InvalidTriangleException& e) {
        cout << e.what() << endl;
    }
    return 0;
}
```

### (c) Handling a file that fails to open

```cpp
#include <iostream>
#include <fstream>
#include <stdexcept>
using namespace std;

void readFile(const string& filename) {
    ifstream fin(filename);
    if (!fin)
        throw runtime_error("Could not open file: " + filename);

    string line;
    while (getline(fin, line))
        cout << line << endl;
}

int main() {
    try {
        readFile("missing.txt");
    }
    catch (const runtime_error& e) {
        cout << "Error: " << e.what() << endl;
    }
    return 0;
}
```
