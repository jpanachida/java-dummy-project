![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## General Documentation for example package  
The **example** package contains two core utility classes that demonstrate simple yet illustrative Java programming concepts.  
`Client` is a stateless helper that generates a greeting message for a supplied name. It relies on an injected `Service` instance to determine whether the length of the name is even. If the length is even, the greeting is returned in all‑uppercase; otherwise it is returned unchanged. The class performs strict input validation, throwing an `IllegalArgumentException` when the name is `null` or blank, and it uses modern Java 11+ features such as `String.isBlank()` and `String.formatted()`.  
`Service` provides two stateless operations: `isEven(int)` checks whether a given integer is divisible by two, and `highComplexityMethod(int, int, int)` prints diagnostic messages describing the sign (positive or non‑positive) of each of three integers. The latter method contains a deliberately verbose, deeply‑nested `if`‑statement tree that repeats the same logic for each branch, illustrating how excessive nesting can reduce maintainability.  
Both classes are lightweight, depend only on the Java SE API, and are not security‑sensitive. They serve as educational examples for dependency injection, input validation, conditional logic, and code readability considerations.

## Table of Contents
- [Client.md](Client.md)  
  - **Description:** This file documents the `Client` class, a utility that produces greeting messages based on a supplied name. It explains how the class uses an injected `Service` to determine if the name’s length is even, the conditional formatting of the greeting, and the strict input validation that throws an `IllegalArgumentException` for `null` or blank names. The documentation also covers the class’s package, file name, detailed method signatures, key variables, and assumptions about Java version and dependencies.  
- [Service.md](Service.md)  
  - **Description:** This file provides a comprehensive overview of the `Service` class, which offers two public operations: `isEven(int)` for checking integer parity and `highComplexityMethod(int, int, int)` for printing diagnostic messages about the sign of three integers. It details the deeply nested `if`-statement structure, the method’s output behavior, and the lack of state or external dependencies. The documentation also discusses the class’s compatibility with Java 8+, its reliance on the standard `System.out.println` for output, and its non‑security‑sensitive nature.