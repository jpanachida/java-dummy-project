![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## General Documentation for example package
The **example** package provides a minimal yet illustrative Java example that demonstrates dependency injection, input validation, and simple business logic. At its core are two classes, `Client` and `Service`, both residing in the `org.example` namespace.  

`Client` acts as a façade: it receives a user‑supplied name, validates that the name is neither `null` nor blank, and then delegates to a `Service` instance to determine whether the length of the name is even. Depending on that result, it constructs a greeting string—either in normal case or fully upper‑cased—and returns it. The class is intentionally lightweight, with no external dependencies beyond the JDK, and showcases how a simple service can be injected and used to drive conditional logic.

`Service` is a stateless utility that offers two operations. The first, `isEven(int)`, simply checks if a given integer is divisible by two using the modulo operator. The second, `highComplexityMethod(int, int, int)`, demonstrates a verbose, deeply nested `if‑else` structure that prints diagnostic messages describing the sign (positive, zero, or non‑positive) of each of its three integer parameters. Although the nested logic is intentionally redundant for illustrative purposes, it highlights how complex branching can become unwieldy and suggests opportunities for refactoring.

Together, these classes illustrate common patterns in small Java applications: clear separation of concerns, straightforward validation, and the use of simple helper methods to encapsulate logic. The package is fully documented, with detailed method tables, pseudo‑code, and language‑agnostic equivalents, making it a useful reference for developers learning about clean code practices and basic Java features.

## Table of Contents
- [Client.md](Client.md)
  - **Description:** This file documents the `Client` class, a façade that validates a user’s name, delegates an even‑length check to a `Service` implementation, and returns a greeting string that is either normal‑case or all‑caps based on the result. It includes a constructor, a `greeting(String)` method, detailed parameter and return descriptions, edge‑case handling, and pseudo‑code illustrating the flow of validation, service delegation, and string formatting. The documentation also covers assumptions, dependencies, and equivalent implementations in other programming languages.

- [Service.md](Service.md)
  - **Description:** This file describes the `Service` class, a stateless utility providing two public methods: `isEven(int)` for checking integer parity, and `highComplexityMethod(int, int, int)` which prints diagnostic messages about the sign of each input parameter. The documentation details the deeply nested `if‑else` logic, the lack of state or external dependencies, and the method’s side‑effect of writing to `System.out`. It also includes pseudo‑code, edge‑case considerations, and language‑agnostic equivalents for developers seeking to understand or port the logic to other environments.