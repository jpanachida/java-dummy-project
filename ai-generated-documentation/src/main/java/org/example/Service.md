![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
 1. Overview
The provided Java code defines a `Service` class that contains two methods: `isEven(int input)` and `highComplexityMethod(int a, int b, int c)`. The `isEven` method checks if an integer is even by determining whether it has a remainder of 0 when divided by 2. The `highComplexityMethod` prints out the signs of three integers (a, b, and c) to indicate their relationship with zero.

2. Package/module name
The code belongs to the package `org.example`.

3. Class/file name
- Class: Service
- File: Service.java

4. Detailed Documentation
   - Function/Method 1 (isEven)
     - Description: Checks if an integer is even by determining whether it has a remainder of 0 when divided by 2.
     - Parameters:
       - input (int): The integer to be checked for evenness.
     - Return Values: A boolean value indicating whether the input integer is even or odd.
     - Important Logic: Uses the modulus operator (%).
   - Function/Method 2 (highComplexityMethod)
     - Description: Prints out the signs of three integers (a, b, and c) to indicate their relationship with zero.
     - Parameters:
       - a (int): The first integer to be checked for its sign.
       - b (int): The second integer to be checked for its sign.
       - c (int): The third integer to be checked for its sign.
     - Return Values: None.
     - Important Logic: Checks the signs of a, b, and c using conditional statements.
   - Key Variables: None.
   - Assumptions or Dependencies: No external dependencies are assumed or required.

5. Pseudo Code
```
// Class: Service

// Method: isEven(int input)
  1. Check if the input integer is even
    - If the remainder of input divided by 2 is 0, return true
    - Otherwise, return false

// Method: highComplexityMethod(int a, int b, int c)
  1. Initialize variables to store the signs of a, b, and c
  2. Check the sign of a
    - If a is positive, print "a is positive"
      - If b is positive, print "b is positive"
        - If c is positive, print "c is positive"
          - Otherwise, print "c is non-positive"
      - Otherwise, print "b is non-positive"
        - If c is positive, print "c is positive"
          - Otherwise, print "c is non-positive"
    - Otherwise, a is non-positive
      - If b is positive, print "b is positive"
        - If c is positive, print "c is positive"
          - Otherwise, print "c is non-positive"
      - Otherwise, b is non-positive
        - If c is positive, print "c is positive"
          - Otherwise, print "c is non-positive"
```