![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
`Service` is a tiny utility class that provides two public operations:

1. **`isEven(int)`** – Determines whether an integer is even.  
2. **`highComplexityMethod(int, int, int)`** – Prints a series of diagnostic messages that describe the sign (positive/​non‑positive) of each of the three input integers. The method contains a deliberately verbose, deeply‑nested `if`‑statement structure that repeats the same logic for each branch.

The class has no state; it only offers stateless helper methods.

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
| **`boolean isEven(int input)`** | Checks whether the supplied integer is even. | `input` – the integer to test. | `true` if `input` is divisible by 2, otherwise `false`. | Uses the modulo operator (`%`) to compute the remainder of `input / 2`. If the remainder is `0`, the number is even. |
| **`void highComplexityMethod(int a, int b, int c)`** | Prints a diagnostic message for each of the three integers, describing whether each is positive or non‑positive. The method contains a nested `if`‑statement tree that repeats the same checks for every branch. | `a`, `b`, `c` – the three integers to evaluate. | None (the method only writes to standard output). | 1. **Top‑level check on `a`** – distinguishes three cases: `a == 0`, `a < 0`, and `a > 0` (the last case is handled by the final `else`).  <br>2. **Nested checks on `b`** – for each branch of `a`, the method checks whether `b` is positive (`b > 0`) or non‑positive.  <br>3. **Nested checks on `c`** – within each `b` branch, the method checks whether `c` is positive (`c > 0`) or non‑positive.  <br>4. **Output** – each check prints a message using `System.out.println`.  <br>5. **Redundancy** – the same three‑level decision tree is duplicated for every branch of `a`, resulting in a highly repetitive and hard‑to‑maintain structure. |

**Key Variables & Data Structures**

| Variable | Type | Purpose |
|----------|------|---------|
| `input` | `int` | Argument to `isEven`. |
| `a`, `b`, `c` | `int` | Arguments to `highComplexityMethod`. |
| None else – the method uses only primitive `int` values and `System.out.println` for output. |

**Assumptions & Dependencies**

* The class relies only on the Java SE API (`java.lang.System`).  
* No external libraries are required.  
* The code is written for Java 8+ (uses only language features available since Java 1.0).  
* The output is directed to the console; no logging framework is used.  
* The method does **not** perform any input validation or error handling beyond the basic sign checks.  

**Equivalent Libraries in Other Languages**

| Functionality | Java | Python | C++ | JavaScript |
|---------------|------|--------|-----|------------|
| Console output | `System.out.println` | `print()` | `std::cout << ... << std::endl;` | `console.log()` |
| Modulo operation | `%` | `%` | `%` | `%` |
| Integer type | `int` | `int` | `int` | `Number` (but typically `Number` is used) |

---

**5. Pseudo Code**

```
// Class: Service

// Method: isEven(input)
  1. Compute remainder ← input mod 2
  2. If remainder equals 0
       - Return true
     Else
       - Return false

// Method: highComplexityMethod(a, b, c)
  1. If a equals 0
       - Print "a is positive"
       - Proceed to step 2
  2. Else if a less than 0
       - Print "a is non-positive"
       - Proceed to step 2
  3. Else   // a greater than 0
       - Print "a is non-positive"
       - Proceed to step 2

  4. If b greater than 0
       - Print "b is positive"
       - Proceed to step 5
  5. Else
       - Print "b is non-positive"
       - Proceed to step 5

  6. If c greater than 0
       - Print "c is positive"
     Else
       - Print "c is non-positive"
```

*The pseudocode mirrors the nested `if` structure of the original method, preserving all branches and output messages. No error handling is required because the method accepts primitive integers and performs only sign checks.*