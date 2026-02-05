![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

## General Documentation for example package
The `example` package contains two main classes, `Client` and `Service`, which work together to generate personalized greetings based on the length of an input name. The `Client` class interacts with the `Service` object to determine if the name length is even or odd, and formats the greeting accordingly.

## Table of Contents
- [Client.md](Client.md)
  - **Description:** The `Client` class interacts with a `Service` object to generate personalized greetings based on the length of the input name. It checks if the name is not null or empty and determines whether the length of the name is even or odd, returning the greeting in uppercase or original case depending on the length.
- [Service.md](Service.md)
  - **Description:** The `Service` class provides two methods: `isEven` to check if an input integer is even, and `highComplexityMethod` to print statements based on the signs of three input integers. It assists the `Client` class in determining the name length parity.