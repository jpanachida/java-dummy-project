![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## General Documentation for example package

This package provides a simple example of interaction between a client and a service. The `Client` class demonstrates how to utilize a `Service` object to generate personalized greetings based on a given name. The `Service` class contains utility methods for checking even numbers and analyzing integer values. 

The `Client` class takes a `Service` object as a dependency in its constructor and provides a `greeting` method that generates a personalized greeting based on a given name. The greeting is formatted differently depending on whether the length of the name is even or odd. The `Service` class provides two methods: `isEven` and `highComplexityMethod`. The `isEven` method determines if an integer is even, returning `true` if it is and `false` otherwise. The `highComplexityMethod` analyzes three integers (`a`, `b`, and `c`) and prints a series of messages based on their positive or non-positive values.

This package aims to illustrate basic object-oriented programming concepts such as dependency injection and method abstraction.


## Table of Contents

- [Client.md](Client.md)
  - **Description:** This file documents the `Client` class, explaining its purpose, constructor, and `greeting` method. It also includes pseudocode illustrating the logic behind the `greeting` method.
- [Service.md](Service.md)
  - **Description:** This file documents the `Service` class, explaining its methods `isEven` and `highComplexityMethod`. It also includes pseudocode illustrating the logic behind both methods.



