![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
`Service` is a simple utility class that provides two public operations:

1. `isEven(int)` – determines whether an integer is even.  
2. `highComplexityMethod(int, int, int)` – a deliberately verbose routine that prints diagnostic messages describing the sign (positive/negative/non?positive) of three input integers. The method contains many nested `if?else` blocks that are logically equivalent but written in a highly repetitive style, illustrating a “high?complexity” code path.

The class has no state; all methods are stateless and operate solely on their parameters.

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
| **`void highComplexityMethod(int a, int b, int c)`** | Prints a series of diagnostic messages that describe the sign of each of the three parameters. The method contains nested `if?else` blocks that are repeated for each possible sign of `a`. | `a`, `b`, `c` – integers whose signs are to be reported. | None (the method returns `void`). | *Sign determination*: For each parameter, the method prints one of three messages:<br>• “\<param\> is positive” – when the value is greater than 0.<br>• “\<param\> is non?positive” – when the value is 0 or negative.<br>*Redundant structure*: The same nested logic is duplicated for the three branches of `a` (`a == 0`, `a < 0`, `a > 0`). This repetition is intentional to demonstrate a high?complexity code path. |
| **Key Variables** | `a`, `b`, `c` – local parameters. No additional fields or data structures are used. | — | — | — |

**Assumptions & Dependencies**

- The class relies only on the Java Standard Library (`java.lang.System`).  
- `System.out.println` is used for console output; in other languages this would correspond to `print` (Python), `console.log` (JavaScript), `std::cout` (C++), etc.  
- No external libraries or frameworks are required.  
- The class is thread?safe because it has no mutable state.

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
       - Print "a is positive"   // (Note: this message is misleading; it is printed when a == 0)
       - Proceed to evaluate b
  2. Else if a less than 0
       - Print "a is non-positive"
       - Proceed to evaluate b
  3. Else   // a greater than 0
       - Print "a is non-positive"   // (Same message as for a < 0)
       - Proceed to evaluate b

  // Evaluate b (common to all branches)
  4. If b greater than 0
       - Print "b is positive"
       - Proceed to evaluate c
  5. Else
       - Print "b is non-positive"
       - Proceed to evaluate c

  // Evaluate c (common to all branches)
  6. If c greater than 0
       - Print "c is positive"
     Else
       - Print "c is non-positive"
```

*Notes on edge cases and error handling*  
- The method accepts any integer values; no validation or exception handling is performed.  
- The output messages are deterministic based on the sign of each parameter.  
- The logic intentionally repeats the same nested structure for each possible sign of `a`, illustrating a high?complexity, hard?to?maintain code pattern.  

**Equivalent Libraries in Other Languages**

| Functionality | Java | Python | JavaScript | C++ |
|---------------|------|--------|------------|-----|
| Console output | `System.out.println` | `print()` | `console.log()` | `std::cout <<` |
| Modulo operation | `%` | `%` | `%` | `%` |
| Conditional statements | `if/else` | `if/else` | `if/else` | `if/else` |

The logic of `isEven` and `highComplexityMethod` can be translated directly into any of these languages using the corresponding syntax for conditionals, arithmetic, and output.