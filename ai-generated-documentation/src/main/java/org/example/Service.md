![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Service.java Documentation

**1. Overview:**

This Java code defines a `Service` class that provides utility methods for basic mathematical operations and conditional logic. It includes a method to check if a number is even and another method to perform complex conditional checks based on three integer inputs. 

**2. Package/module name:**

org.example

**3. Class/file name:**

Service.java

**4. Detailed Documentation:**

* **Class `Service`**:
    -  **Description:** This class encapsulates utility methods for checking even numbers and performing conditional logic based on integer inputs. 

* **Method `isEven(int input)`**:
    -  **Description:** Determines if a given integer is even.
    -  **Parameters:**
        - `input`: An integer to be checked for evenness.
    -  **Return Values:** A boolean value indicating whether the `input` is even (true) or odd (false).
    - **Important Logic:** Uses the modulo operator (`%`) to check if the remainder of dividing `input` by 2 is equal to 0. If it is, the number is even; otherwise, it's odd.

* **Method `highComplexityMethod(int a, int b, int c)`**:
    -  **Description:** Performs a series of nested conditional checks based on the values of three integer inputs (`a`, `b`, and `c`). It prints messages to the console indicating the signs (positive or non-positive) of each input. 
    -  **Parameters:**
        - `a`: The first integer input.
        - `b`: The second integer input.
        - `c`: The third integer input.
    -  **Return Values:** None. This method only prints output to the console.
    - **Important Logic:** 
        1. Checks the sign of `a` using an if-else chain.
        2. For each possible value of `a`, it further checks the signs of `b` and `c` using nested if-else chains.
        3. Prints messages to the console indicating the signs of all three inputs based on the conditional logic.

**5. Pseudo Code:**



```
// Class: Service

// Method: isEven(input)
  1. Calculate the remainder when 'input' is divided by 2 using the modulo operator (%).
  2. If the remainder is equal to 0, return true (indicating 'input' is even).
  3. Otherwise, return false (indicating 'input' is odd).

// Method: highComplexityMethod(a, b, c)
  1. Check the sign of 'a':
    - If 'a' is positive:
      - Check the sign of 'b':
        - If 'b' is positive:
          - Check the sign of 'c':
            - If 'c' is positive, print "a is positive, b is positive, c is positive".
            - Otherwise, print "a is positive, b is positive, c is non-positive".
        - If 'b' is non-positive:
          - Check the sign of 'c':
            - If 'c' is positive, print "a is positive, b is non-positive, c is positive".
            - Otherwise, print "a is positive, b is non-positive, c is non-positive".
    - If 'a' is non-positive:
      - Check the sign of 'b':
        - If 'b' is positive:
          - Check the sign of 'c':
            - If 'c' is positive, print "a is non-positive, b is positive, c is positive".
            - Otherwise, print "a is non-positive, b is positive, c is non-positive".
        - If 'b' is non-positive:
          - Check the sign of 'c':
            - If 'c' is positive, print "a is non-positive, b is non-positive, c is positive".
            - Otherwise, print "a is non-positive, b is non-positive, c is non-positive".



```

**Dependencies and Libraries:**


* **None:** This code does not rely on any external libraries. The functionality is implemented using core Java language features. 




