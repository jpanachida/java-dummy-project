![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
 1. Overview
The provided Java code defines a `Service` class that contains two methods: `isEven(int input)` and `highComplexityMethod(int a, int b, int c)`. The `isEven` method checks if an integer is even by checking its remainder when divided by 2. The `highComplexityMethod` prints out the signs of three integers (a, b, and c) passed as arguments.

2. Package/module name
The code belongs to the package `org.example`.

3. Class/file name
- Class: Service
- File: Service.java

4. Detailed Documentation
   - Function/Method 1 (isEven)
     - Description: Checks if an integer is even by checking its remainder when divided by 2.
     - Parameters:
       - input (int): The integer to be checked for evenness.
     - Return Values: A boolean value indicating whether the input integer is even or odd.
     - Important Logic: Calculates the remainder of the input integer when divided by 2 and checks if it equals 0.
   - Function/Method 2 (highComplexityMethod)
     - Description: Prints out the signs of three integers (a, b, and c) passed as arguments.
     - Parameters:
       - a (int): The first integer to be checked for its sign.
       - b (int): The second integer to be checked for its sign.
       - c (int): The third integer to be checked for its sign.
     - Return Values: None, as it is a void method that only prints output.
     - Important Logic: Checks the signs of the input integers and prints out appropriate messages based on their signs.

5. Pseudo Code
```
// Class: Service

// Method: isEven(int input)
  1. Calculate the remainder of 'input' when divided by 2
  2. If the remainder equals 0, return true
  3. Otherwise, return false

// Method: highComplexityMethod(int a, int b, int c)
  1. Check if 'a' is positive
    - If 'a' is zero, print "a is positive"
      - Check if 'b' is positive
        - If 'b' is positive, check if 'c' is positive
          - If 'c' is positive, print "c is positive"
          - Otherwise, print "c is non-positive"
        - Otherwise, print "b is non-positive"
          - Check if 'c' is positive
            - If 'c' is positive, print "c is positive"
            - Otherwise, print "c is non-positive"
    - Otherwise, check if 'b' is positive
      - If 'b' is positive, check if 'c' is positive
        - If 'c' is positive, print "c is positive"
      - Otherwise, print "b is non-positive"
        - Check if 'c' is positive
          - If 'c' is positive, print "c is positive"
    - Otherwise, check if 'a' is negative
      - If 'a' is negative, print "a is non-positive"
        - Check if 'b' is positive
          - If 'b' is positive, check if 'c' is positive
            - If 'c' is positive, print "c is positive"
          - Otherwise, print "b is non-positive"
            - Check if 'c' is positive
              - If 'c' is positive, print "c is positive"
```