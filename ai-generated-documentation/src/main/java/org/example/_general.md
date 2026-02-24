![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

## General Documentation for example package
The `example` package consists of two main classes, `Client` and `Service`, which work together to generate personalized greetings based on the length of an input name. The `Client` class interacts with the `Service` object to determine if the name length is even or odd and formats the greeting accordingly.
### File: Client.md
The provided Java code defines a `Client` class that interacts with a `Service` object to generate personalized greetings. The `Client` class ensures the input name is not null or empty and delegates the check for an even-length name to the `Service` object. Depending on the result, it formats and returns the greeting in uppercase if the name length is even or as is if the name length is odd.
### File: Service.md
The provided Java code defines a `Service` class with two methods: `isEven(int input)` and `highComplexityMethod(int a, int b, int c)`. The `isEven` method checks if the given integer is even, while the `highComplexityMethod` prints statements based on the signs of three integers.

## Table of Contents
- [Client.md](Client.md)
  - **Description:** The `Client` class interacts with a `Service` object to generate personalized greetings based on the length of the input name. It ensures the input name is not null or empty and delegates the check for an even-length name to the `Service` object. Depending on the result, it formats and returns the greeting in uppercase if the name length is even or as is if the name length is odd.
- [Service.md](Service.md)
  - **Description:** The `Service` class provides two methods: `isEven(int input)` to check if a given integer is even, and `highComplexityMethod(int a, int b, int c)` to print statements based on the signs of three integers.