```
1. Overview
The `Service` class provides a simple interface for performing basic numerical operations, specifically checking if an integer is even and a more complex conditional logic based on the values of three integers.

2. Package/module name
org.example

3. Class/file name
Service.java

4. Detailed Documentation:
   - Function/Method 1: `isEven(int input)`
     - Description: This method checks if a given integer is even.
     - Parameters:
       - `input` (int): The integer to check for evenness.
     - Return Values:
       - `boolean`: `true` if the input is even, `false` otherwise.
     - Important Logic: The method uses the modulo operator (`%`) to determine if the remainder of the division by 2 is 0. If the remainder is 0, the number is even.
   - Function/Method 2: `highComplexityMethod(int a, int b, int c)`
     - Description: This method performs a series of conditional checks based on the values of three integers `a`, `b`, and `c`. It prints messages to the console indicating the sign of each integer.
     - Parameters:
       - `a` (int): The first integer.
       - `b` (int): The second integer.
       - `c` (int): The third integer.
     - Return Values:
       - None (void). The method performs actions and prints to the console.
     - Important Logic: The method uses a series of `if` and `else if` statements to check the signs of `a`, `b`, and `c`. Nested `if` statements are used to handle different combinations of positive and non-positive values.  This method demonstrates complex conditional logic with multiple nested conditions.

5. Pseudo Code:

```
// Class: Service

// Method: isEven(input)
  1.  Receive an integer input.
  2.  Calculate the remainder when input is divided by 2.
  3.  If the remainder is 0, then:
        1.  Return True (indicating the number is even).
  4.  Otherwise:
        1.  Return False (indicating the number is odd).

// Method: highComplexityMethod(a, b, c)
  1.  Receive three integers: a, b, and c.
  2.  Check if a is equal to 0:
        1.  If a is equal to 0:
            1.  Print "a is positive".
            2.  Check if b is greater than 0:
                1.  If b is greater than 0:
                    1.  Print "b is positive".
                    2.  Check if c is greater than 0:
                        1.  If c is greater than 0:
                            1.  Print "c is positive".
                        2.  Else:
                            1.  Print "c is non-positive".
                2.  Else:
                    1.  Print "b is non-positive".
                    2.  Check if c is greater than 0:
                        1.  If c is greater than 0:
                            1.  Print "c is positive".
                        2.  Else:
                            1.  Print "c is non-positive".
        2.  Else if a is less than 0:
            1.  Print "a is non-positive".
            2.  Check if b is greater than 0:
                1.  If b is greater than 0:
                    1.  Print "b is positive".
                    2.  Check if c is greater than 0:
                        1.  If c is greater than 0:
                            1.  Print "c is positive".
                        2.  Else:
                            1.  Print "c is non-positive".
                2.  Else:
                    1.  Print "b is non-positive".
                    2.  Check if c is greater than 0:
                        1.  If c is greater than 0:
                            1.  Print "c is positive".
                        2.  Else:
                            1.  Print "c is non-positive".
        3.  Else:
            1.  Print "a is non-positive".
            2.  Check if b is greater than 0:
                1.  If b is greater than 0:
                    1.  Print "b is positive".
                    2.  Check if c is greater than 0:
                        1.  If c is greater than 0:
                            1.  Print "c is positive".
                        2.  Else:
                            1.  Print "c is non-positive".
                2.  Else:
                    1.  Print "b is non-positive".
                    2.  Check if c is greater than 0:
                        1.  If c is greater than 0:
                            1.  Print "c is positive".
                        2.  Else:
                            1.  Print "c is non-positive".
```
