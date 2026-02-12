![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
`Service.java` defines a simple utility class that provides two public methods:

1. `isEven(int)` – returns `true` if the supplied integer is even, otherwise `false`.  
2. `highComplexityMethod(int, int, int)` – performs a deeply nested series of conditional checks on three integers and prints a message for each variable indicating whether it is positive or non?positive. The method contains no return value; its sole observable effect is the console output.

The class is intentionally verbose to illustrate complex branching logic, but it contains no state or external dependencies beyond the standard Java runtime.

---

**2. Package / Module Name**  
`org.example`

---

**3. Class / File Name**  
`Service.java`

---

**4. Detailed Documentation**

| Method | Description | Parameters | Return Value | Important Logic |
|--------|-------------|------------|--------------|-----------------|
| **`boolean isEven(int input)`** | Determines whether the supplied integer is even. | `input` – an `int` to test. | `true` if `input` is divisible by 2, otherwise `false`. | Uses the modulo operator (`%`) to check divisibility by 2. No side?effects. |
| **`void highComplexityMethod(int a, int b, int c)`** | Performs a series of nested `if?else` checks on three integers and prints a message for each variable indicating whether it is positive or non?positive. | `a`, `b`, `c` – three `int` values to evaluate. | No return value (`void`). | 1. **Top?level check on `a`** – distinguishes three cases: `a == 0`, `a < 0`, and `a > 0` (the last case is grouped with `a > 0` and `a == 0` because the same logic is repeated).  <br>2. **Nested checks on `b`** – for each branch of `a`, it checks whether `b` is positive (`b > 0`) or non?positive.  <br>3. **Nested checks on `c`** – within each `b` branch, it checks whether `c` is positive (`c > 0`) or non?positive.  <br>4. **Console output** – uses `System.out.println` to emit a message for each variable.  <br>5. **Redundancy** – the same block of code is repeated for all three top?level branches, resulting in a highly repetitive and hard?to?maintain structure. |

### Key Variables & Data Structures
- `input` – local parameter for `isEven`.  
- `a`, `b`, `c` – local parameters for `highComplexityMethod`.  
- No additional data structures (arrays, collections, etc.) are used.

### Assumptions & Dependencies
- The class relies only on the Java Standard Library (`java.lang.System`).  
- No external libraries or frameworks are required.  
- The method `highComplexityMethod` assumes that printing to the console is an acceptable side?effect; it does not throw exceptions or return values.

---

**5. Pseudo Code**

```
// Class: Service

// Method: isEven(input)
  1. Compute remainder = input modulo 2
  2. If remainder equals 0
       - Return true
     Else
       - Return false

// Method: highComplexityMethod(a, b, c)
  1. If a equals 0
       - Print "a is positive"
     Else if a less than 0
       - Print "a is non-positive"
     Else
       - Print "a is non-positive"

  2. For each branch above, evaluate b:
       - If b greater than 0
           - Print "b is positive"
         Else
           - Print "b is non-positive"

  3. For each b branch, evaluate c:
       - If c greater than 0
           - Print "c is positive"
         Else
           - Print "c is non-positive"
```

*Note:* The pseudocode intentionally mirrors the original structure, including the repeated logic for each top?level branch. In a real?world scenario, this method would be refactored to eliminate duplication and improve readability.

---

**6. Equivalent Libraries in Other Languages**

| Functionality | Java | Python | C++ | JavaScript |
|---------------|------|--------|-----|------------|
| Console output | `System.out.println` | `print()` | `std::cout << ... << std::endl;` | `console.log()` |
| Modulo operation | `%` | `%` | `%` | `%` |
| Conditional statements | `if/else` | `if/elif/else` | `if/else` | `if/else` |

The logic in `Service` is straightforward and can be translated directly into any of the above languages using the native control?flow constructs and standard output facilities.