![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
`Service.java` defines a simple utility class that provides two public methods:

1. `isEven(int)` – returns `true` if the supplied integer is even, otherwise `false`.  
2. `highComplexityMethod(int, int, int)` – performs a deeply nested series of conditional checks on three integers and prints a message for each variable indicating whether it is positive or non‑positive. The method contains no return value; its sole observable effect is the console output.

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
| **`boolean isEven(int input)`** | Determines whether the supplied integer is even. | `input` – an `int` to test. | `true` if `input` is divisible by 2, otherwise `false`. | Uses the modulo operator (`%`) to check divisibility by 2. No side‑effects. |
| **`void highComplexityMethod(int a, int b, int c)`** | Prints diagnostic messages describing the sign (positive or non‑positive) of each of the three parameters. The method contains a three‑level nested `if‑else` structure that repeats the same logic for each branch of the outermost condition. | `a`, `b`, `c` – three `int` values to evaluate. | `void` – the method only writes to `System.out`. | 1. **Outer branch** – checks whether `a` is `0`, positive (`>0`), or negative (`<0`).  <br>2. **Middle branch** – for each outer case, checks whether `b` is positive or non‑positive.  <br>3. **Inner branch** – for each middle case, checks whether `c` is positive or non‑positive.  <br>4. **Output** – each check results in a `System.out.println` call that prints a message such as `"a is positive"` or `"c is non-positive"`.  <br>5. **Redundancy** – the same nested structure is repeated for all three outer cases, making the method intentionally verbose. |

### Key Variables & Data Structures
- `input` – local variable in `isEven`.  
- `a`, `b`, `c` – method parameters in `highComplexityMethod`.  
- No additional data structures (arrays, collections, etc.) are used.

### Assumptions & Dependencies
- The class relies only on the Java Standard Library (`java.lang.System`).  
- No external libraries or frameworks are required.  
- The method assumes that printing to the console is an acceptable side‑effect; no error handling is needed because `System.out.println` cannot throw checked exceptions.  
- The code is **not** security‑sensitive; it does not handle credentials, encryption, or sensitive data.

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
       - If b greater than 0
            - Print "b is positive"
            - If c greater than 0
                 - Print "c is positive"
              Else
                 - Print "c is non-positive"
         Else
            - Print "b is non-positive"
            - If c greater than 0
                 - Print "c is positive"
              Else
                 - Print "c is non-positive"
  2. Else if a less than 0
       - Print "a is non-positive"
       - If b greater than 0
            - Print "b is positive"
            - If c greater than 0
                 - Print "c is positive"
              Else
                 - Print "c is non-positive"
         Else
            - Print "b is non-positive"
            - If c greater than 0
                 - Print "c is positive"
              Else
                 - Print "c is non-positive"
  3. Else   // a greater than 0
       - Print "a is non-positive"
       - If b greater than 0
            - Print "b is positive"
            - If c greater than 0
                 - Print "c is positive"
              Else
                 - Print "c is non-positive"
         Else
            - Print "b is non-positive"
            - If c greater than 0
                 - Print "c is positive"
              Else
                 - Print "c is non-positive"
```

---

### Equivalent Libraries in Other Languages

| Functionality | Java | Python | C++ | JavaScript |
|---------------|------|--------|-----|------------|
| Console output | `System.out.println` | `print()` | `std::cout << ... << std::endl;` | `console.log()` |
| Modulo operation | `%` | `%` | `%` | `%` |
| Conditional statements | `if/else` | `if/elif/else` | `if/else` | `if/else` |

The logic in `highComplexityMethod` can be expressed in any of these languages using the same nested `if/else` structure and console output functions.