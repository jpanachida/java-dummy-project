![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## General Documentation for example package  
The **example** package contains two core Java classes—`Client` and `Service`—that demonstrate simple dependency injection, input validation, and conditional logic. `Client` relies on a `Service` implementation to determine whether the length of a supplied name is even. Depending on that result, it formats a greeting string, converting it to uppercase when the length is even, and otherwise leaving it unchanged. The class performs strict input validation, throwing an `IllegalArgumentException` if the name is `null` or blank.  

`Service` provides two utility methods. The first, `isEven(int)`, returns a boolean indicating whether a given integer is divisible by two, using the modulo operator. The second, `highComplexityMethod(int, int, int)`, contains a deliberately verbose three‑level nested `if‑else` structure that evaluates the sign of each of its three parameters and prints diagnostic messages to the console. This method has no return value and serves purely as an illustration of complex branching logic.  

Both classes are part of the `org.example` package, depend only on the standard Java runtime, and are explicitly marked as non‑security‑sensitive. Together, they provide a concise yet complete example of how to structure simple service‑client interactions, enforce input contracts, and implement conditional behavior in Java.

## Table of Contents
- [Client.md](Client.md)  
  - **Description:** This file documents the `Client` class, which delegates numeric checks to a `Service` implementation and uses the result to format a greeting string. It includes a constructor that stores a `Service` reference, a `greeting(String)` method that validates input, determines evenness via `Service.isEven(int)`, and conditionally transforms the greeting to uppercase. The documentation covers method signatures, parameters, return values, key variables, assumptions, and a detailed pseudo‑code outline of the logic.

- [Service.md](Service.md)  
  - **Description:** This file explains the `Service` class, which offers two public methods: `isEven(int)` that returns true if the input is even, and `highComplexityMethod(int, int, int)` that performs a deeply nested series of conditional checks on three integers, printing diagnostic messages for each variable’s sign. The documentation details method signatures, parameters, return values, important logic, key variables, assumptions, and a comprehensive pseudo‑code representation of the nested branching structure.