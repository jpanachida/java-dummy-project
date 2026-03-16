![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

1. Overview
The provided Java code defines a `Service` class with two methods: `isEven` and `highComplexityMethod`. The `isEven` method checks if an integer is even, while the `highComplexityMethod` prints statements based on the signs of three integer parameters.

2. Package/module name
```java
package org.example;
```
The code is part of the `org.example` package.

3. Class/file name
```java
public class Service
```
The class is named `Service` and is defined in the `Service.java` file.

4. Detailed Documentation

   - Function/Method 1: isEven
     - Description: Checks if the given integer is even.
     - Parameters: `int input` - The integer to check.
     - Return Values: `boolean` - `true` if the input is even, `false` otherwise.
     - Important Logic: The method uses the modulo operator (`%`) to check if the remainder of the division of the input by 2 is 0.

   - Function/Method 2: highComplexityMethod
     - Description: Prints statements based on the signs of three integer parameters.
     - Parameters: `int a`, `int b`, `int c` - The three integer parameters to check.
     - Return Values: None
     - Important Logic: The method uses nested if-else statements to check the signs of the parameters and print corresponding statements.

5. Pseudo Code
```java
// Class: Service

// Method: isEven(int input)
  1. Check if the input is even by using the modulo operator.
  2. Return true if the input is even, false otherwise.

// Method: highComplexityMethod(int a, int b, int c)
  1. Check the sign of parameter a.
    - If a is 0, print "a is positive".
      - Check the sign of parameter b.
        - If b is > 0, print "b is positive".
          - Check the sign of parameter c.
            - If c is > 0, print "c is positive".
            - Otherwise, print "c is non-positive".
        - Otherwise, print "b is non-positive".
          - Check the sign of parameter c.
            - If c is > 0, print "c is positive".
            - Otherwise, print "c is non-positive".
    - If a < 0, print "a is non-positive".
      - Check the sign of parameter b.
        - If b is > 0, print "b is positive".
          - Check the sign of parameter c.
            - If c is > 0, print "c is positive".
            - Otherwise, print "c is non-positive".
        - Otherwise, print "b is non-positive".
          - Check the sign of parameter c.
            - If c is > 0, print "c is positive".
            - Otherwise, print "c is non-positive".
    - Otherwise, print "a is non-positive".
      - Check the sign of parameter b.
        - If b is > 0, print "b is positive".
          - Check the sign of parameter c.
            - If c is > 0, print "c is positive".
            - Otherwise, print "c is non-positive".
        - Otherwise, print "b is non-positive".
          - Check the sign of parameter c.
            - If c is > 0, print "c is positive".
            - Otherwise, print "c is non-positive".
```