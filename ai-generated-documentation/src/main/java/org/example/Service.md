![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Service.java Documentation

**1. Overview:**

This Java code defines a `Service` class that provides two methods: `isEven()` and `highComplexityMethod()`. The `isEven()` method checks if an integer is even, while `highComplexityMethod()` performs a series of conditional statements based on the signs of three input integers. 

**2. Package/module name:**

org.example

**3. Class/file name:**

Service.java

**4. Detailed Documentation:**

   - **Class: Service**
     - Description: This class encapsulates utility methods for checking even numbers and performing conditional logic based on integer signs. 

   - **Method: isEven(int input)**
     - Description: Determines if a given integer is even.
     - Parameters:
       - `input`: The integer to be checked.
     - Return Values: A boolean value (`true` if the input is even, `false` otherwise).
     - Important Logic: Uses the modulo operator (`%`) to check if the remainder of dividing the input by 2 is zero. If it is, the number is even and `true` is returned; otherwise, `false` is returned.

   - **Method: highComplexityMethod(int a, int b, int c)**
     - Description: Prints messages based on the signs of three integers (`a`, `b`, and `c`). It uses nested if-else statements to analyze all possible combinations of positive and non-positive values for the inputs.
     - Parameters:
       - `a`: The first integer.
       - `b`: The second integer.
       - `c`: The third integer.
     - Return Values: None (void method).
     - Important Logic: 
        - Checks the sign of 'a' first.
        - If 'a' is positive, it checks the signs of 'b' and 'c'.
        - If 'a' is non-positive, it also checks the signs of 'b' and 'c'.
        - For each combination of signs, it prints a message indicating the sign of each integer.

**5. Pseudo Code:**



```
// Class: Service

// Method: isEven(input)
  1. Calculate the remainder when 'input' is divided by 2 using the modulo operator (%).
  2. If the remainder is equal to 0, return true (the number is even).
  3. Otherwise, return false (the number is odd).

// Method: highComplexityMethod(a, b, c)
  1. Check the sign of 'a':
    - If 'a' is positive:
      - Check the sign of 'b':
        - If 'b' is positive:
          - Check the sign of 'c':
            - If 'c' is positive, print "a is positive, b is positive, c is positive".
            - Otherwise, print "a is positive, b is positive, c is non-positive".
        - Otherwise (b is non-positive):
          - Check the sign of 'c':
            - If 'c' is positive, print "a is positive, b is non-positive, c is positive".
            - Otherwise, print "a is positive, b is non-positive, c is non-positive".
    - If 'a' is non-positive:
      - Check the sign of 'b':
        - If 'b' is positive:
          - Check the sign of 'c':
            - If 'c' is positive, print "a is non-positive, b is positive, c is positive".
            - Otherwise, print "a is non-positive, b is positive, c is non-positive".
        - Otherwise (b is non-positive):
          - Check the sign of 'c':
            - If 'c' is positive, print "a is non-positive, b is non-positive, c is positive".
            - Otherwise, print "a is non-positive, b is non-positive, c is non-positive".



```

**Dependencies and Libraries:**

* **None:** This code does not explicitly depend on any external libraries. It utilizes built-in Java functionalities for arithmetic operations (`%`) and printing to the console (`System.out.println()`). 


