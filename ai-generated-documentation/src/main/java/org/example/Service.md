![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
`Service` is a small utility class that provides two public operations:

1. **`isEven(int)`** – Determines whether an integer is even.  
2. **`highComplexityMethod(int, int, int)`** – Prints a series of diagnostic messages that describe the sign (positive or non‑positive) of each of the three input integers. The method contains a deeply nested `if‑else` structure that repeats the same logic for every combination of signs.

The class has no state and relies only on the standard Java runtime (`System.out.println`). It is intentionally simple but demonstrates how verbose, repetitive code can become when the same logic is duplicated across many branches.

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
| **`boolean isEven(int input)`** | Checks whether the supplied integer is even. | `input` – an `int` value to test. | `true` if `input` is divisible by 2, otherwise `false`. | Uses the modulo operator (`%`) to determine evenness: `input % 2 == 0`. |
| **`void highComplexityMethod(int a, int b, int c)`** | Prints diagnostic messages that describe the sign of each argument (`a`, `b`, `c`). The method contains a three‑level nested `if‑else` tree that repeats the same set of prints for every combination of signs. | `a`, `b`, `c` – three `int` values whose signs are examined. | None (the method returns `void`). | *Sign determination:* <br>• `a` is first examined: `a == 0`, `a < 0`, or `a > 0` (the last case is handled by the final `else`). <br>• For each branch of `a`, `b` is examined (`b > 0` vs. `b <= 0`). <br>• For each branch of `b`, `c` is examined (`c > 0` vs. `c <= 0`). <br>• In every leaf node a message is printed using `System.out.println`. <br>• The logic is **redundant** – the same three prints appear in every branch – and could be refactored into a helper method. |
| **Key Variables** | `input` – used only in `isEven`. <br>`a`, `b`, `c` – parameters of `highComplexityMethod`. No instance fields are present. | | | |

### Assumptions & Dependencies
- **Java Runtime**: Requires Java 8+ (the code uses only language features available since Java 1.0).  
- **No external libraries**: The class depends solely on `java.lang.System`.  
- **Thread‑Safety**: The class is stateless; it is safe to call from multiple threads concurrently.  
- **Error Handling**: The method does **not** perform any validation or throw exceptions; it assumes all integer arguments are valid.  
- **Security**: No sensitive data or security‑critical operations are present.  

### Equivalent Libraries in Other Languages
| Functionality | Java | Python | C++ | JavaScript |
|---------------|------|--------|------|------------|
| Console output | `System.out.println` | `print()` | `std::cout << ... << std::endl;` | `console.log()` |
| Modulo operator | `%` | `%` | `%` | `%` |
| Integer type | `int` | `int` | `int` | `Number` (but typically `Number` is used) |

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
  1. Determine sign of a
     - If a equals 0
         - Print "a is positive"
       Else if a less than 0
         - Print "a is non-positive"
       Else
         - Print "a is non-positive"   // (same message as the <0 case)

  2. For the chosen branch of a, determine sign of b
     - If b greater than 0
         - Print "b is positive"
       Else
         - Print "b is non-positive"

  3. For the chosen branch of b, determine sign of c
     - If c greater than 0
         - Print "c is positive"
       Else
         - Print "c is non-positive"

  4. End of method (no return value)
```

*Notes on the pseudocode:*  
- The logic for printing the sign of `a` is duplicated for the `a < 0` and `a > 0` cases; the pseudocode reflects this redundancy.  
- The method performs no validation or exception handling; it simply prints messages based on the sign of each argument.  
- The structure is intentionally verbose to mirror the original nested `if‑else` tree.