## Service Class Documentation

**1. Overview:**

The `Service` class contains two methods: `isEven()` and `highComplexityMethod()`. 

*  `isEven()` checks if a given integer is even. It returns `true` if the number is divisible by 2, otherwise `false`.
* `highComplexityMethod()` takes three integers as input (a, b, c) and prints various messages based on their values. The logic involves nested conditional statements to evaluate all possible combinations of positive and non-positive values for a, b, and c.

**2. Package/module name:**

org.example

**3. Class/file name:**

Service.java

**4. Detailed Documentation:**

   - **Function: `isEven(int input)`**
     - **Description:** Determines if an integer is even.
     - **Parameters:**
       - `input`: An integer to be checked for evenness.
     - **Return Values:**
       - `true`: If the input number is divisible by 2 (even).
       - `false`: If the input number is not divisible by 2 (odd).
     - **Important Logic:** Uses the modulo operator (`%`) to check if the remainder of dividing the input by 2 is zero.

   - **Function: `highComplexityMethod(int a, int b, int c)`**
     - **Description:** Prints messages based on the signs (positive or non-positive) of three integers.
     - **Parameters:**
       - `a`: The first integer.
       - `b`: The second integer.
       - `c`: The third integer.
     - **Return Values:** None (void method).
     - **Important Logic:** Uses nested if-else statements to evaluate all possible combinations of positive and non-positive values for a, b, and c. Prints messages indicating the signs of each input and their combinations.

**5. Pseudo Code:**

```
// Class: Service

// Method: isEven(input)
  1. Calculate the remainder when input is divided by 2 (input % 2).
  2. If the remainder is 0, return true.
  3. Otherwise, return false.

// Method: highComplexityMethod(a, b, c)
  1. Check if a is positive:
    - If true, check if b is positive:
      - If true, check if c is positive:
        - Print "a is positive", "b is positive", and "c is positive".
      - Otherwise (c is non-positive):
        - Print "a is positive" and "c is non-positive".
    - Otherwise (b is non-positive):
      - Check if c is positive:
        - If true, print "a is positive" and "c is positive".
      - Otherwise (c is non-positive):
        - Print "a is positive" and "c is non-positive".
  2. Check if a is negative:
    - If true, check if b is positive:
      - If true, check if c is positive:
        - Print "a is non-positive", "b is positive", and "c is positive".
      - Otherwise (c is non-positive):
        - Print "a is non-positive" and "c is non-positive".
    - Otherwise (b is non-positive):
      - Check if c is positive:
        - If true, print "a is non-positive" and "c is positive".
      - Otherwise (c is non-positive):
        - Print "a is non-positive" and "c is non-positive".
  3. Check if a is zero:
    - If true, check if b is positive:
      - If true, check if c is positive:
        - Print "a is positive", "b is positive", and "c is positive".
      - Otherwise (c is non-positive):
        - Print "a is positive" and "c is non-positive".
    - Otherwise (b is non-positive):
      - Check if c is positive:
        - If true, print "a is positive" and "c is positive".
      - Otherwise (c is non-positive):
        - Print "a is positive" and "c is non-positive".



```

**6. Dependencies and Libraries:**


The `Service` class does not explicitly depend on any external libraries. It utilizes basic Java functionalities for arithmetic operations, input/output, and conditional statements. 



