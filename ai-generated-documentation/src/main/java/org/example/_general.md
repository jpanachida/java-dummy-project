![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

## General Documentation for example package
The `example` package consists of two main classes, `Client` and `Service`, which work together to generate personalized greetings based on the length of an input name. The `Client` class interacts with the `Service` object to perform the necessary checks and formatting.

### Client Class
The `Client` class is responsible for generating personalized greetings. It takes a `Service` object in its constructor, which is used to delegate the check for an even-length name. The `greeting` method validates the input name and formats the greeting accordingly. If the name length is even, the greeting is returned in uppercase; otherwise, it is returned as is.

### Service Class
The `Service` class provides two methods: `isEven(int input)` and `highComplexityMethod(int a, int b, int c)`. The `isEven` method checks if an integer is even, while the `highComplexityMethod` prints statements based on the signs of three integers.

## Table of Contents
- [Client.md](Client.md)
  - **Description:** The `Client` class interacts with a `Service` object to generate personalized greetings based on the length of the input name. It ensures the input name is not null or empty and delegates the check for an even-length name to the `Service` object. Depending on the result, it formats and returns the greeting in uppercase if the name length is even or as is if the name length is odd.
- [Service.md](Service.md)
  - **Description:** The `Service` class provides methods for checking if an integer is even and printing statements based on the signs of three integers. It is used by the `Client` class to delegate the check for an even-length name.