![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## General Documentation for example package

The **example** package contains two core classes that demonstrate a simple façade pattern and a utility service.  
`Client` acts as a façade that accepts a user‑supplied name, validates it, and delegates a length‑based decision to a `Service` implementation. Depending on whether the name’s length is even, the greeting is returned in all‑caps or unchanged. The class is immutable, thread‑safe, and relies only on the `Service` interface, which must provide an `isEven(int)` method.  

`Service` is a stateless utility that offers two operations:  
1. `isEven(int)` – a straightforward modulo check that returns `true` if the integer is divisible by two.  
2. `highComplexityMethod(int, int, int)` – a deliberately verbose method that prints diagnostic messages describing the sign (positive or non‑positive) of each of its three arguments. The method contains a deeply nested `if‑else` structure that repeats the same logic for every combination of signs, illustrating how redundant code can become when duplicated across many branches.  

Both classes are designed for Java 11+ (Client) and Java 8+ (Service), require no external libraries, and are thread‑safe due to their stateless nature. No sensitive data or security‑critical operations are present. The package serves as a concise example of façade delegation, input validation, and the pitfalls of verbose conditional logic.

---

## Table of Contents

- [Client.md](Client.md)  
  - **Description:** This file documents the `Client` class, a façade that validates a non‑null, non‑blank name, delegates an even‑length check to a `Service` implementation, and returns a greeting in all‑caps if the length is even. It includes constructor details, method signatures, parameter descriptions, return values, and a thorough explanation of the input validation and case‑handling logic. The documentation also covers assumptions about the `Service` interface, Java version requirements, thread‑safety considerations, and the absence of security‑sensitive operations.

- [Service.md](Service.md)  
  - **Description:** This file provides a detailed overview of the `Service` class, a stateless utility that offers two public methods: `isEven(int)` for checking integer evenness using the modulo operator, and `highComplexityMethod(int, int, int)` which prints diagnostic messages about the sign of each argument through a deeply nested `if‑else` structure. The documentation explains the redundant logic, the lack of input validation, thread‑safety guarantees, Java version compatibility, and the absence of external dependencies or security concerns. It also includes a comparison table of equivalent functionality in other programming languages.