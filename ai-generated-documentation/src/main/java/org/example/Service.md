![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Service.java Documentation

**1. Overview:**

This Java code defines a `Service` class that provides utility methods for basic mathematical operations and conditional logic. It includes a method to check if a number is even and another method with complex nested conditional statements. 

**2. Package/module name:**

org.example

**3. Class/file name:**

Service.java

**4. Detailed Documentation:**

   - **Class `Service`**:
     - **Description:** This class encapsulates utility methods for checking even numbers and performing complex conditional logic.

     - **Method `isEven(int input)`**:
       - **Description:** Determines if an integer is even.
       - **Parameters:**
         - `input`: An integer to be checked.
       - **Return Value:** A boolean value (`true` if the input is even, `false` otherwise).
       - **Important Logic:** Uses the modulo operator (`%`) to check if the remainder of dividing the input by 2 is zero. If it is, the number is even and `true` is returned; otherwise, `false` is returned.

     - **Method `highComplexityMethod(int a, int b, int c)`**:
       - **Description:** Performs complex conditional logic based on the signs of three input integers. It prints messages to the console indicating the sign of each integer and their combinations.
       - **Parameters:**
         - `a`: An integer.
         - `b`: An integer.
         - `c`: An integer.
       - **Return Value:** None (void method).
       - **Important Logic:** 
         - Uses nested if-else statements to check the signs of `a`, `b`, and `c`.
         - Prints messages based on the combinations of positive and non-positive values for `a`, `b`, and `c`.

**5. Pseudo Code:**



```
// Class: Service
// Method: isEven(int input)
  1. Calculate the remainder when 'input' is divided by 2 using the modulo operator (%).
  2. If the remainder is equal to 0, return true (the number is even).
  3. Otherwise, return false (the number is odd).

// Method: highComplexityMethod(int a, int b, int c)
  1. Check the sign of 'a':
    - If 'a' is positive:
      - Check the sign of 'b':
        - If 'b' is positive:
          - Check the sign of 'c':
            - If 'c' is positive: Print "a, b, and c are positive".
            - Else: Print "c is non-positive".
        - Else: Print "b is non-positive".
    - If 'a' is non-positive:
      - Check the sign of 'b':
        - If 'b' is positive:
          - Check the sign of 'c':
            - If 'c' is positive: Print "a, b, and c are positive".
            - Else: Print "c is non-positive".
        - Else: Print "b is non-positive".



```

**Dependencies and Libraries:**


* **None**: This code does not rely on any external libraries. The functionality is implemented using built-in Java language features. 




