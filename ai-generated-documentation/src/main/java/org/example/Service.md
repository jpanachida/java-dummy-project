![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Service.java Documentation

**1. Overview:**

This Java code defines a simple class named `Service` that contains two methods: `isEven` and `highComplexityMethod`. 

* The `isEven` method checks if an integer input is even.
* The `highComplexityMethod` takes three integers as input and prints various messages based on the signs of the inputs. This method demonstrates a complex decision-making structure with nested conditional statements.


**2. Package/module name:**

org.example

**3. Class/file name:**

Service.java

**4. Detailed Documentation:**

   - **Function/Method: `isEven(int input)`**
     - **Description:** This method determines if a given integer is even. 
     - **Parameters:**
       - `input`: An integer value to be checked for evenness.
     - **Return Values:**
       - `true`: If the input integer is even (divisible by 2 with no remainder).
       - `false`: If the input integer is odd.
     - **Important Logic:** The method uses the modulo operator (`%`) to calculate the remainder when the input is divided by 2. If the remainder is 0, the number is even and the method returns `true`; otherwise, it returns `false`.

   - **Function/Method: `highComplexityMethod(int a, int b, int c)`**
     - **Description:** This method analyzes the signs of three integer inputs (`a`, `b`, and `c`) and prints messages based on their combinations. 
     - **Parameters:**
       - `a`: The first integer input.
       - `b`: The second integer input.
       - `c`: The third integer input.
     - **Return Values:** This method does not return any value (void).
     - **Important Logic:** The method uses a series of nested `if` and `else if` statements to evaluate the signs of `a`, `b`, and `c`. It prints messages indicating whether each variable is positive or non-positive, creating a complex decision tree.

**5. Pseudo Code:**


```
// Class: Service

// Method: isEven(input)
  1. Calculate the remainder when input is divided by 2 (input % 2).
  2. If the remainder is 0:
    - Return true (input is even).
  3. Otherwise:
    - Return false (input is odd).

// Method: highComplexityMethod(a, b, c)
  1. Check the sign of 'a':
    - If a is 0:
      - Check the sign of 'b':
        - If b is positive:
          - Check the sign of 'c':
            - If c is positive: Print "a is positive, b is positive, c is positive"
            - Otherwise: Print "a is positive, b is positive, c is non-positive"
        - Otherwise: 
          - Print "a is positive, b is non-positive"
          - Check the sign of 'c':
            - If c is positive: Print "a is positive, b is non-positive, c is positive"
            - Otherwise: Print "a is positive, b is non-positive, c is non-positive"
    - If a is negative:
      - Check the sign of 'b':
        - If b is positive:
          - Check the sign of 'c':
            - If c is positive: Print "a is non-positive, b is positive, c is positive"
            - Otherwise: Print "a is non-positive, b is positive, c is non-positive"
        - Otherwise: 
          - Print "a is non-positive, b is non-positive"
          - Check the sign of 'c':
            - If c is positive: Print "a is non-positive, b is non-positive, c is positive"
            - Otherwise: Print "a is non-positive, b is non-positive, c is non-positive"
    - Otherwise (a is neither 0 nor negative):
      - Check the sign of 'b':
        - If b is positive:
          - Check the sign of 'c':
            - If c is positive: Print "a is non-positive, b is positive, c is positive"
            - Otherwise: Print "a is non-positive, b is positive, c is non-positive"
        - Otherwise: 
          - Print "a is non-positive, b is non-positive"
          - Check the sign of 'c':
            - If c is positive: Print "a is non-positive, b is non-positive, c is positive"
            - Otherwise: Print "a is non-positive, b is non-positive, c is non-positive"



```

**6. Dependencies and Libraries:**


This code does not rely on any external libraries or frameworks. It utilizes standard Java built-in functionalities. 




