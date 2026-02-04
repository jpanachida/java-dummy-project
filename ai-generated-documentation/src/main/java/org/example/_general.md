![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
 ## General Documentation for example package
This documentation provides an overview of the example Java-based application, which demonstrates basic object-oriented programming concepts. The package includes two main classes: `Client` and `Service`. It showcases simple object-oriented programming concepts such as inheritance, encapsulation, polymorphism, and interfaces.

## Table of Contents
- [Client.md](Client.md)
  - **Description:** This file contains the documentation for the Client class, which takes a Service object as a constructor argument and provides a method called greeting(String name). The greeting method checks if the input string `name` is not null or empty, then determines whether the length of the name is even using the Service object's `isEven` method. If the length of the name is even, it returns the greeting in uppercase; otherwise, it returns the greeting as is.
- [Service.md](Service.md)
  - **Description:** This document contains the documentation for the Service class, which includes two methods: `isEven(int input)` and `highComplexityMethod(int a, int b, int c)`. The `isEven` method checks if an integer is even by determining whether it has a remainder of 0 when divided by 2. The `highComplexityMethod` prints out the signs of three integers (a, b, and c) to indicate their relationship with zero.