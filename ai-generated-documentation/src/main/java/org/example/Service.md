![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Service.java Documentation

**1. Overview:**

The `Service` class provides two methods: `isEven()` and `highComplexityMethod()`. 

* `isEven()` determines if a given integer is even by checking its remainder when divided by 2.
* `highComplexityMethod()` analyzes three integers (`a`, `b`, and `c`) and prints various messages based on their positive or non-positive values. It uses nested conditional statements to cover all possible combinations of signs for the input integers.

**2. Package/module name:**

org.example

**3. Class/file name:**

Service.java

**4. Detailed Documentation:**

   - **Method `isEven(int input)`:**
     - **Description:** Checks if an integer is even.
     - **Parameters:**
       - `input`: An integer to be checked for evenness.
     - **Return Values:**
       - A boolean value: `true` if the input is even, `false` otherwise.
     - **Important Logic:** 
       - Uses the modulo operator (`%`) to calculate the remainder when `input` is divided by 2.
       - Returns `true` if the remainder is 0 (indicating an even number), and `false` otherwise.

   - **Method `highComplexityMethod(int a, int b, int c)`:**
     - **Description:** Prints messages based on the signs of three integers (`a`, `b`, and `c`). It analyzes all possible combinations of positive and non-positive values for these integers.
     - **Parameters:**
       - `a`: An integer.
       - `b`: An integer.
       - `c`: An integer.
     - **Return Values:** None.
     - **Important Logic:**
       - Uses nested conditional statements (`if`, `else if`, `else`) to check the sign of `a` first. 
       - Based on the sign of `a`, it further checks the signs of `b` and `c` using additional nested conditions.
       - Prints messages indicating whether each integer is positive or non-positive based on these comparisons.

**5. Pseudo Code:**



```
// Class: Service

// Method: isEven(input)
  1. Calculate the remainder when 'input' is divided by 2 (input % 2).
  2. If the remainder is 0, return true; otherwise, return false.

// Method: highComplexityMethod(a, b, c)
  1. Check the sign of 'a':
    - If 'a' is 0:
      - Check the sign of 'b':
        - If 'b' is positive:
          - Check the sign of 'c':
            - If 'c' is positive, print "a is positive, b is positive, c is positive".
            - Else, print "a is positive, b is positive, c is non-positive".
        - Else (b is non-positive):
          - Check the sign of 'c':
            - If 'c' is positive, print "a is positive, b is non-positive, c is positive".
            - Else, print "a is positive, b is non-positive, c is non-positive".
    - Else (a is non-positive):
      - Check the sign of 'b':
        - If 'b' is positive:
          - Check the sign of 'c':
            - If 'c' is positive, print "a is non-positive, b is positive, c is positive".
            - Else, print "a is non-positive, b is positive, c is non-positive".
        - Else (b is non-positive):
          - Check the sign of 'c':
            - If 'c' is positive, print "a is non-positive, b is non-positive, c is positive".
            - Else, print "a is non-positive, b is non-positive, c is non-positive".



```

**Dependencies and Libraries:**

* The code does not explicitly rely on any external libraries. It utilizes basic Java language constructs for arithmetic operations (`%`) and conditional statements (`if`, `else if`, `else`). 


