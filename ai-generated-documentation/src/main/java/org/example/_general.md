![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
 ## General Documentation for example package
The provided Java code defines two classes, `Client` and `Service`, demonstrating basic object-oriented programming concepts in Java. The `Client` class takes a `Service` object as a constructor argument and provides a method called `greeting(String name)`. The `Service` class contains two methods: `isEven(int input)` and `highComplexityMethod(int a, int b, int c)`.

## Table of Contents
- [Client.md](Client.md)
  - **Description:** This file explains the functionality of the Client class, which takes a Service object as a constructor argument and provides a method called greeting(String name). The greeting method checks if the input string name is not null or empty, then determines whether the length of the name is even using the Service object's isEven method. If the length of the name is even, it returns the greeting in uppercase; otherwise, it returns the greeting as is.
- [Service.md](Service.md)
  - **Description:** This document details the functionality of the Service class, which contains two methods: isEven(int input) and highComplexityMethod(int a, int b, int c). The isEven method checks if an integer is even by checking its remainder when divided by 2. The highComplexityMethod prints out the signs of three integers (a, b, and c) passed as arguments.