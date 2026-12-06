# C++ Overnight Revision Notes

*(Chp 1–9, exam-pattern. Skim tables first; code only where syntax is easy to forget.)*

---

## Chp 1: Basics & I/O

| Topic | Key Points |
|---|---|
| Paradigm | Procedural = functions act on free data. OOP = data+functions bundled (class), access-controlled. |
| Identifiers | Letters/digits/_ only, can't start with digit, no keywords, case-sensitive. `_x`✓ `3x`✗ `my-x`✗ `float`✗(keyword) |
| Data types | Built-in: int, float, char, double, bool. Derived: array, pointer, function. `sizeof()` to check. |
| ASCII | `char c='A'; int i=c;` → 65. `cout<<(char)65` → A |
| Operators | `<<` on int = left shift (×2 per shift): `21<<1 = 42`. `&&`/`||` short-circuit. Ternary: `a>b?a:b` |
| Scope `::` | `::var` forces global scope when local shadows it. |
| Type casting | Implicit: silent, truncates (float→int drops decimal). Explicit: `static_cast<int>(x)` — same result, safer/clearer. |

---

## Chp 2: Control Flow

| Topic | Key Points |
|---|---|
| Loops | `for`(known count), `while`(entry-controlled, 0+ times), `do-while`(exit-controlled, **always ≥1 time**) |
| switch | Only int/char/enum (NOT float). **No `break` → fall-through** into next cases + default. |
| break/continue/return | break=exit loop; continue=skip to next iteration; return=exit whole function |
| Classic bug | Missing `{}` after `while`: only first statement loops, rest runs once — always check indentation vs actual scope. |
| Common programs | Prime check, Fibonacci, GCD (recursive: `gcd(a,b)=b==0?a:gcd(b,a%b)`), palindrome, leap year `((y%4==0&&y%100!=0)||y%400==0)`, reverse digits, pattern printing (nested loops) |

**GCD trace (Euclid):** gcd(48,18)→gcd(18,48%18=12)→gcd(12,18%12=6)→gcd(6,12%6=0)→**6**

---

## Chp 3: Functions

| Topic | Key Points |
|---|---|
| Call types | **By value**: copy, original unchanged. **By reference** `f(int &a)`: alias, original changes. **By pointer** `f(int *a)`: pass address, `*a` changes original — technically still "by value" (copy of address) but *is* a form of call-by-reference since it accesses the original via address. |
| Default args | Must be **trailing/rightmost** params only. `void f(int a, int b=0,int c=1)` ✓; `void f(int a=0,int b)` ✗ |
| Overloading | Same name, different param list (number/type). **Cannot** overload on return type alone. Ambiguous call = compile error. |
| Inline | Request to compiler to paste function body (no call overhead). Compiler **ignores** it for: recursion, loops, virtual functions, large/complex bodies, address-taken functions. |
| Recursion | Needs a base case or infinite recursion → stack overflow. |
| Static local var | Keeps value between calls (initialized once only). Different from global: scope limited to function. |
| Command-line args | `int main(int argc, char* argv[])` — argc=count (incl. program name), argv[0]=program name, argv[1..] = actual args (as strings). |

---

## Chp 4: Arrays & Strings

| Topic | Key Points |
|---|---|
| Arrays | `arr[size]` fixed; out-of-bounds access = undefined behavior (no auto error). Always pass size separately to functions — array decays to pointer, `sizeof` trick won't work inside function. |
| Algorithms | Linear search O(n) any order; Binary search O(log n) — **array must be sorted**. |
| 2D arrays | `arr[row][col]`, nested loops to traverse. |
| Strings | C-style: char array + `\0` terminator. `string` class: `.length()`, `.substr()`, `.find()`, `+` concatenation. |

---

## Chp 5: Pointers & References

| Topic | Key Points |
|---|---|
| Pointer vs Reference | Pointer: stores address, reassignable, can be NULL, needs `*` to deref. Reference: alias, **must init at declaration**, cannot rebind, used directly (no `*`). |
| Syntax | `int *p = &x;` (p holds address of x) `*p` = value at that address. |
| Pointer arithmetic | `p+1` moves by `sizeof(type)` bytes, not 1 byte. `*(p+2)` = `arr[2]`. Note: `*p+2` = `(*p)+2` (deref binds tighter, but + applies after). |
| void* | Generic pointer, can't dereference directly without cast. |
| new/delete | `int *p = new int;` ... `delete p;` — forgetting delete = memory leak. Deleting twice/uninitialized pointer = undefined behavior. |
| this pointer | Implicit pointer to current object, inside non-static member functions only. |

---

## Chp 6: OOP (biggest weightage)

| Topic | Key Points |
|---|---|
| Pillars | Abstraction (what's shown), Encapsulation (how it's protected — via access specifiers), Inheritance (reuse), Polymorphism (many forms). |
| Access specifiers | private (same class only) < protected (class+derived) < public (anywhere). `struct` default public; `class` default private — **only structural difference**. |
| Constructors | Default (no args), Parameterized, Copy `ClassName(const ClassName &obj)`. Can be overloaded; **cannot** be virtual directly... but destructors often should be virtual in base classes. |
| Destructors | `~ClassName()` — no args, cannot overload, cannot take params, runs on scope exit/delete. |
| Ctor/Dtor order | Construction: declared order (base before derived). Destruction: **reverse order** (derived before base). |
| Copy ctor vs `=` | Copy ctor: new object from existing (`A b(a)` or `A b=a` at declaration). Assignment: both already exist (`b=a;` after declared). Default = shallow copy (danger with raw pointers → write deep copy manually). |
| Static members | Shared across all objects; defined **outside class**: `int Class::x=0;`. Static functions can't access non-static members (no `this`). |
| Friend function | Non-member, but declared `friend` inside class → can access private members. Not inherited, not transitive. |
| Inheritance types | Single, Multilevel (A→B→C), Multiple (2+ bases), Hierarchical (1 base, many derived). |
| Inheritance access table | public inh: public→public, protected→protected. protected inh: public→protected, protected→protected. private inh: all→private. private members of base are **never** directly accessible in derived regardless. |
| Diamond problem | Fixed via `virtual` inheritance: `class B1: virtual public Base{};` |
| Polymorphism | Compile-time (overloading) = early binding, faster. Run-time (virtual functions) = late binding, resolved via vtable at runtime. **Without `virtual`**, base pointer calling overridden function uses static (pointer) type — base version runs, NOT derived. |
| Pure virtual / abstract | `virtual double area()=0;` → class is abstract, **cannot instantiate**. Derived must override to be concrete. |
| final | `void f() final;` → can't override. `class X final{};` → can't inherit. |
| Templates | `template<class T> T f(T a,T b){...}` — one definition, multiple types. Class template similarly; derived template classes need `this->` or `Base<T>::` to access base members. |

**Quick ctor/dtor trace trick:** objects destroy in reverse order of creation; block-scoped objects destroy at `}` before outer-scope ones.

---

## Chp 8: File Handling & Exceptions (exam-relevant)

| Topic | Key Points |
|---|---|
| Streams | `ifstream`(read), `ofstream`(write), `fstream`(both). Always check `.is_open()` and `.close()`. |
| File modes | `ios::out`(write/truncate), `ios::app`(append), `ios::ate`(open at end, can seek back), `ios::binary` |
| Exceptions | `try{ throw x; } catch(type v){...}` — type of thrown value must match catch type (or use `catch(...)` for any). |
| throw forms | `throw;` inside a catch = re-throw same exception to outer handler. `void f() throw()` = (old syntax) promises not to throw. |
| Multiple catch | Order matters — more specific catch blocks before generic `catch(...)`. |
| Common program | Divide-by-zero: `if(b==0) throw "msg";` caught by `catch(const char* msg)`. |

---

## Universal Exam Traps (check every "spot the error" question against these)

- Missing `{}` in multi-statement loop body → only first line loops.
- `if(x=10)` — assignment not comparison (always true); should be `==`.
- Accessing private member directly from `main()` — must go through public function.
- Dereferencing/using an uninitialized pointer.
- Array initialized with more values than declared size (too many initializers).
- `do-while` missing trailing `;`.
- Destructor given parameters or explicitly called a second time (double destruction).
- Default argument before non-default param.
- Two functions differing **only** in return type — not valid overloading.
- Switch without `break` → unintended fall-through.
- Forgetting `virtual` keyword when run-time polymorphism is expected.

## Fast Differentiate-Between Pairs (very commonly asked)

- **Abstraction vs Encapsulation** — abstraction=hide complexity/what's shown; encapsulation=bundle+restrict access (how).
- **Overloading vs Overriding** — overloading=same scope, different signature, compile-time; overriding=base/derived, same signature, `virtual`, run-time.
- **Early vs Late binding** — compile-time resolved vs run-time (vtable) resolved.
- **Call by value/reference/pointer** — copy / alias (auto-deref) / address (manual deref via `*`).
- **struct vs class** — default access public vs private; otherwise identical.
- **Pointer vs Reference** — reassignable+nullable+needs `*` vs fixed-alias+must-init+no `*`.
