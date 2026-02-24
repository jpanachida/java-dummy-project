![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

1. Overview
The provided Java code defines a `Service` class with two methods: `isEven(int input)` and `highComplexityMethod(int a, int b, int c)`. The `isEven` method checks if an integer is even, while the `highComplexityMethod` prints statements based on the signs of three integers.

2. Package/module name
```java
package org.example;
```
The code belongs to the `org.example` package.

3. Class/file name
```java
public class Service
```
The class is named `Service`, and the file is also named `Service.java`.

4. Detailed Documentation
### Function/Method 1: isEven(int input)
- Description: Checks if the given integer is even.
- Parameters:
  - `int input`: The integer to be checked.
- Return Values:
  - `boolean`: `true` if the input is even, otherwise `false`.
- Important Logic: The method uses the modulo operator (`%`) to check if the remainder of the division by 2 is 0.

### Function/Method 2: highComplexityMethod(int a, int b, int c)
- Description: Prints statements based on the signs of three integers.
- Parameters:
  - `int a`, `int b`, `int c`: The three integers to be checked.
- Return Values: None
- Important Logic: The method uses nested if-else statements to determine the sign of each integer and prints corresponding messages.

5. Pseudo Code
```java
// Class: Service

// Method: isEven(int input)
  1. Check if input is even by using the modulo operator
     - If input % 2 == 0, return true
     - Otherwise, return false

// Method: highComplexityMethod(int a, int b, int c)
  1. Check the sign of integer 'a'
     - If a is positive, print "a is positive"
     - If a is non-positive, print "a is non-positive"
  2. Check the sign of integer 'b'
     - If b is positive, print "b is positive"
     - If b is non-positive, print "b is non-positive"
  3. Check the sign of integer 'c'
     - If c is positive, print "c is positive"
     - If c is non-positive, print "c is non-positive"
```