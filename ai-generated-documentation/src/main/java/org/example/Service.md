![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Service.java Documentation

**1. Overview:**

The `Service` class provides two methods: `isEven()` and `highComplexityMethod()`. The `isEven()` method determines if a given integer is even, returning `true` if it is and `false` otherwise. The `highComplexityMethod()` method analyzes three integers (`a`, `b`, and `c`) and prints a series of messages based on their positive or non-positive values.

**2. Package/module name:**

`org.example`

**3. Class/file name:**

`Service.java`

**4. Detailed Documentation:**

**- Class `Service`:**

   - **Description:**  A utility class containing methods for determining even numbers and analyzing integer values.

   - **Method `isEven(int input)`:**

     - **Description:** Checks if a given integer is even.
     - **Parameters:**
       - `input`: An integer to be checked.
     - **Return Values:**
       - `true`: If the `input` is even.
       - `false`: If the `input` is odd.
     - **Important Logic:**
       - Uses the modulo operator (`%`) to calculate the remainder when `input` is divided by 2.
       - Returns `true` if the remainder is 0 (indicating an even number), otherwise `false`.

   - **Method `highComplexityMethod(int a, int b, int c)`:**

     - **Description:** Analyzes three integers (`a`, `b`, and `c`) and prints messages based on their positive or non-positive values.
     - **Parameters:**
       - `a`: The first integer.
       - `b`: The second integer.
       - `c`: The third integer.
     - **Return Values:** None.
     - **Important Logic:**
       - Uses nested `if` statements to check the values of `a`, `b`, and `c`.
       - Prints messages indicating whether each integer is positive or non-positive.
       - The logic is repetitive and could be simplified using a more structured approach.

**5. Pseudo Code:**

```
// Class: Service

// Method: isEven(input)
  1. Calculate the remainder when 'input' is divided by 2.
  2. If the remainder is 0:
    - Return true.
  3. Else:
    - Return false.

// Method: highComplexityMethod(a, b, c)
  1. Check the value of 'a':
    - If 'a' is 0:
      - Check the value of 'b':
        - If 'b' is positive:
          - Check the value of 'c':
            - If 'c' is positive:
              - Print "c is positive".
            - Else:
              - Print "c is non-positive".
        - Else:
          - Print "b is non-positive".
          - Check the value of 'c':
            - If 'c' is positive:
              - Print "c is positive".
            - Else:
              - Print "c is non-positive".
    - If 'a' is less than 0:
      - Print "a is non-positive".
      - Check the value of 'b':
        - If 'b' is positive:
          - Check the value of 'c':
            - If 'c' is positive:
              - Print "c is positive".
            - Else:
              - Print "c is non-positive".
        - Else:
          - Print "b is non-positive".
          - Check the value of 'c':
            - If 'c' is positive:
              - Print "c is positive".
            - Else:
              - Print "c is non-positive".
    - Else:
      - Print "a is non-positive".
      - Check the value of 'b':
        - If 'b' is positive:
          - Check the value of 'c':
            - If 'c' is positive:
              - Print "c is positive".
            - Else:
              - Print "c is non-positive".
        - Else:
          - Print "b is non-positive".
          - Check the value of 'c':
            - If 'c' is positive:
              - Print "c is positive".
            - Else:
              - Print "c is non-positive".



**Dependencies and Libraries:**

- The code does not rely on any external libraries.



