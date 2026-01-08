## Service.java Documentation

**1. Overview:**

The `Service` class provides utility methods for basic calculations and string manipulation. It includes a method to check if a given integer is even and another method (`highComplexityMethod`) that performs a series of conditional checks based on the signs of three input integers. 

**2. Package/module name:**

org.example

**3. Class/file name:**

Service.java

**4. Detailed Documentation:**

   - **Class `Service`**:
     - **Description:** This class encapsulates utility methods for common tasks like even number checking and conditional logic evaluation. 
     - **Method `isEven(int input)`**:
       - **Description:** Determines if a given integer is even.
       - **Parameters:**
         - `input`: An integer value to be checked.
       - **Return Values:**
         - A boolean value (`true` if the input is even, `false` otherwise).
       - **Important Logic:** Uses the modulo operator (`%`) to check if the remainder of dividing the input by 2 is zero. If it is, the number is even and `true` is returned; otherwise, `false` is returned.

     - **Method `highComplexityMethod(int a, int b, int c)`**:
       - **Description:** This method performs a series of nested conditional checks based on the signs of three input integers (`a`, `b`, and `c`). It prints messages to the console indicating the sign of each integer. 
       - **Parameters:**
         - `a`: An integer value.
         - `b`: An integer value.
         - `c`: An integer value.
       - **Return Values:**
         - This method does not return any value (void).
       - **Important Logic:**
         - The method first checks the sign of `a`. 
         - Based on the sign of `a`, it enters different branches and further checks the signs of `b` and `c`.
         - For each combination of signs, a specific message is printed to the console.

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
                 - If 'c' is positive: Print "a, b, and c are positive".
                 - Otherwise (if 'c' is non-positive): Print "a and b are positive, but c is non-positive".
           - Otherwise (if 'b' is non-positive):
              - Check the sign of 'c':
                 - If 'c' is positive: Print "a is positive, but b and c are non-positive".
                 - Otherwise (if 'c' is non-positive): Print "a, b, and c are non-positive".
     - If 'a' is non-positive:
        - Check the sign of 'b':
           - If 'b' is positive:
              - Check the sign of 'c':
                 - If 'c' is positive: Print "a is non-positive, but b and c are positive".
                 - Otherwise (if 'c' is non-positive): Print "a is non-positive, but b is positive, and c is non-positive".
           - Otherwise (if 'b' is non-positive):
              - Check the sign of 'c':
                 - If 'c' is positive: Print "a and b are non-positive, but c is positive".
                 - Otherwise (if 'c' is non-positive): Print "a, b, and c are non-positive".



```

**Dependencies and Libraries:**


* The code does not rely on any external libraries. It uses built-in language features for arithmetic operations and string manipulation. 




