![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Service.java Documentation and Pseudocode

**1. Overview**

The `Service` class provides two methods: `isEven` and `highComplexityMethod`. The `isEven` method determines if an integer is even, returning `true` if it is and `false` otherwise. The `highComplexityMethod` analyzes three integers (`a`, `b`, and `c`) and prints a series of messages based on their positive or non-positive values.

**2. Package/module name:**

`org.example`

**3. Class/file name:**

`Service.java`

**4. Detailed Documentation**

**- Class `Service`**

   - **Description:** This class contains utility methods for checking even numbers and analyzing integer values.

   - **Method `isEven(int input)`**

     - **Description:** Checks if the provided integer is even.
     - **Parameters:**
       - `input`: An integer to be checked.
     - **Return Values:**
       - `boolean`: `true` if the input is even, `false` otherwise.
     - **Important Logic:**
       - Uses the modulo operator (`%`) to check if the remainder of the input divided by 2 is 0. If it is, the input is even.

   - **Method `highComplexityMethod(int a, int b, int c)`**

     - **Description:** Analyzes the signs of three integers (`a`, `b`, and `c`) and prints messages based on their values.
     - **Parameters:**
       - `a`: The first integer.
       - `b`: The second integer.
       - `c`: The third integer.
     - **Return Values:**
       - None.
     - **Important Logic:**
       - Uses nested `if` statements to check the signs of `a`, `b`, and `c`.
       - Prints messages indicating whether each integer is positive or non-positive.

**5. Pseudo Code**

```
// Class: Service

// Method: isEven(input)
  1. Calculate the remainder when input is divided by 2: remainder = input % 2
  2. If remainder is equal to 0:
    - Return true
  3. Else:
    - Return false

// Method: highComplexityMethod(a, b, c)
  1. Check the sign of a:
    - If a is 0:
      - Check the sign of b:
        - If b is positive:
          - Check the sign of c:
            - If c is positive:
              - Print "c is positive"
            - Else:
              - Print "c is non-positive"
        - Else:
          - Print "b is non-positive"
          - Check the sign of c:
            - If c is positive:
              - Print "c is positive"
            - Else:
              - Print "c is non-positive"
    - If a is less than 0:
      - Print "a is non-positive"
      - Check the sign of b:
        - If b is positive:
          - Check the sign of c:
            - If c is positive:
              - Print "c is positive"
            - Else:
              - Print "c is non-positive"
        - Else:
          - Print "b is non-positive"
          - Check the sign of c:
            - If c is positive:
              - Print "c is positive"
            - Else:
              - Print "c is non-positive"
    - Else:
      - Print "a is non-positive"
      - Check the sign of b:
        - If b is positive:
          - Check the sign of c:
            - If c is positive:
              - Print "c is positive"
            - Else:
              - Print "c is non-positive"
        - Else:
          - Print "b is non-positive"
          - Check the sign of c:
            - If c is positive:
              - Print "c is positive"
            - Else:
              - Print "c is non-positive"



```



**Dependencies and Libraries:**

- The code does not rely on any external libraries.



