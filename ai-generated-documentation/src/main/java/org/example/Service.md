![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
`Service` is a tiny utility class that offers two public operations:

1. **`isEven(int)`** – returns `true` if the supplied integer is even, otherwise `false`.  
2. **`highComplexityMethod(int, int, int)`** – prints a series of diagnostic messages describing the sign (positive or non‑positive) of each of the three input integers. The method contains a deeply nested `if‑else` structure that repeats the same logic for every combination of signs, resulting in a very verbose and hard‑to‑maintain implementation.

The class has no state and does not depend on any external libraries beyond the JDK.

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
| **`boolean isEven(int input)`** | Determines whether the supplied integer is even. | `input` – the integer to test. | `true` if `input` is divisible by 2, otherwise `false`. | Uses the modulo operator (`%`) to check divisibility by 2. No side‑effects. |
| **`void highComplexityMethod(int a, int b, int c)`** | Prints diagnostic messages that describe the sign of each of the three parameters. The method contains a three‑level nested `if‑else` tree that evaluates the sign of `a`, then `b`, then `c`. | `a`, `b`, `c` – integers whose signs are to be reported. | `void` – the method only writes to `System.out`. | *Sign checks* – `a == 0`, `a < 0`, otherwise `a > 0`. For each branch, the same pattern is repeated for `b` and `c`. <br>*Redundancy* – the same block of code is duplicated for every branch; this is intentional in the original source but would normally be refactored. <br>*No validation* – the method accepts any integers; there is no error handling or input validation. |

### Key Variables & Data Structures
- `input` – local parameter of `isEven`.  
- `a`, `b`, `c` – local parameters of `highComplexityMethod`.  
- No instance fields; the class is stateless.

### Assumptions & Dependencies
- The class relies only on the Java Standard Library (`java.lang`).  
- It is intended to be used in a console application where `System.out` is appropriate for diagnostics.  
- No external configuration or environment variables are required.

### Edge Cases & Error Handling
- **`isEven`** – Handles all integer values, including `Integer.MIN_VALUE` and `Integer.MAX_VALUE`. No exceptions are thrown.  
- **`highComplexityMethod`** – No explicit error handling; any `RuntimeException` that might arise from `System.out.println` (e.g., `NullPointerException` if `System.out` were null) would propagate. The method does not validate its inputs; negative, zero, or positive values are all accepted.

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
       - Proceed to evaluate b
  2. Else if a is less than 0
       - Print "a is non-positive"
       - Proceed to evaluate b
  3. Else   // a > 0
       - Print "a is non-positive"
       - Proceed to evaluate b

  // Evaluate b (same structure for all a branches)
  4. If b greater than 0
       - Print "b is positive"
       - Proceed to evaluate c
  5. Else
       - Print "b is non-positive"
       - Proceed to evaluate c

  // Evaluate c (same structure for all b branches)
  6. If c greater than 0
       - Print "c is positive"
     Else
       - Print "c is non-positive"
```

*Notes on the pseudocode:*  
- The three nested decision points (`a`, `b`, `c`) are evaluated sequentially.  
- The same set of messages is printed for each combination of signs; the only difference is the message for `a` when it is zero versus when it is positive.  
- No loops or recursion are involved.  
- The method has no return value; its sole effect is console output.

---

**6. Equivalent Libraries / Language Mappings**

| Language | Equivalent Functionality | Notes |
|----------|--------------------------|-------|
| **Python** | `input % 2 == 0` for even check; `print()` for diagnostics | Use a simple function; no external libraries needed. |
| **JavaScript / TypeScript** | `input % 2 === 0`; `console.log()` | Same logic; can be wrapped in a class or module. |
| **C#** | `input % 2 == 0`; `Console.WriteLine()` | Method signatures would be `bool IsEven(int input)` and `void HighComplexityMethod(int a, int b, int c)`. |
| **C++** | `input % 2 == 0`; `std::cout << ...` | Implemented as free functions or static class methods. |
| **Go** | `input%2 == 0`; `fmt.Println()` | Functions `isEven(input int) bool` and `highComplexityMethod(a, b, c int)`. |

These equivalents provide the same basic arithmetic and console‑output capabilities required by the `Service` class.