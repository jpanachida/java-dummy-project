![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

## General Documentation for example package
The `example` package contains two main classes, `Client` and `Service`, which work together to generate personalized greetings based on the length of an input name. The `Client` class interacts with a `Service` object to determine whether the name's length is even or odd and formats the greeting accordingly.

## Table of Contents
- [Client.md](Client.md)
  - **Description:** The `Client` class interacts with a `Service` object to generate personalized greetings based on the length of the input name. If the name's length is even, the greeting is returned in uppercase; otherwise, it is returned in the original case.
- [Service.md](Service.md)
  - **Description:** The `Service` class provides two methods: `isEven` to check if an integer is even and `highComplexityMethod` to print statements based on the signs of three integers (a, b, c). It is used by the `Client` class to determine the name length parity.
- [model/_general.md](model/_general.md)
  - **Description:** This general documentation file provides an overview of the child packages within the example package. It includes common information and shared functionalities that apply to all child packages.