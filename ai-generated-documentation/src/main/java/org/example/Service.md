![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Service.java Documentation

**1. Overview:**

The `Service` class provides utility methods for basic calculations and string manipulation. It includes a method to check if a given integer is even and another method (`highComplexityMethod`) that performs a series of conditional checks based on the signs of three input integers. 

**2. Package/module name:**

org.example

**3. Class/file name:**

Service.java

**4. Detailed Documentation:**

   - **Class `Service`**:
     - **Description:** This class encapsulates utility methods for common operations. It currently provides functionality for checking even numbers and performing conditional checks based on integer signs. 
     - **Method `isEven(int input)`**:
       - **Description:** Determines if a given integer is even.
       - **Parameters:**
         - `input`: An integer value to be checked.
       - **Return Values:**
         - A boolean value (`true` if the input is even, `false` otherwise).
       - **Important Logic:** 
         - Uses the modulo operator (`%`) to check the remainder when the input is divided by 2. If the remainder is 0, the number is even and the method returns `true`; otherwise, it returns `false`.

     - **Method `highComplexityMethod(int a, int b, int c)`**:
       - **Description:** This method performs a series of nested conditional checks based on the signs of three input integers (`a`, `b`, and `c`). It prints messages to the console indicating the sign of each integer. 
       - **Parameters:**
         - `a`: An integer value.
         - `b`: An integer value.
         - `c`: An integer value.
       - **Return Values:**
         - This method does not return any value (void).
       - **Important Logic:**
         - The method uses a series of `if` and `else if` statements to check the sign of `a`. 
         - For each possible sign of `a`, it further checks the signs of `b` and `c` using nested `if` and `else if` statements.
         - Based on the combination of signs, different messages are printed to the console.

**5. Pseudo Code:**


```
// Class: Service

// Method: isEven(input)
  1. Calculate the remainder when 'input' is divided by 2 using the modulo operator (%).
  2. If the remainder is equal to 0, return true (indicating an even number).
  3. Otherwise, return false (indicating an odd number).

// Method: highComplexityMethod(a, b, c)
  1. Check the sign of 'a':
     - If 'a' is positive:
        - Check the sign of 'b':
           - If 'b' is positive:
              - Check the sign of 'c':
                 - If 'c' is positive, print "a, b, and c are positive".
                 - Otherwise, print "a and b are positive, but c is non-positive".
           - Otherwise (if 'b' is non-positive):
              - Check the sign of 'c':
                 - If 'c' is positive, print "a is positive, but b and c are non-positive".
                 - Otherwise, print "a is positive, and b and c are non-positive".
     - If 'a' is non-positive:
        - Check the sign of 'b':
           - If 'b' is positive:
              - Check the sign of 'c':
                 - If 'c' is positive, print "a and b are non-positive, but c is positive".
                 - Otherwise, print "a and b are non-positive, and c is non-positive".
           - Otherwise (if 'b' is non-positive):
              - Check the sign of 'c':
                 - If 'c' is positive, print "a and b are non-positive, but c is positive".
                 - Otherwise, print "a and b are non-positive, and c is non-positive".



```

**Dependencies and Libraries:**


* This code does not rely on any external libraries. It uses built-in functionalities of the Java language for calculations and string manipulation. 




