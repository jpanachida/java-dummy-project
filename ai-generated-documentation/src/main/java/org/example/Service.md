![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

1. Overview
The provided Java code defines a `Service` class with two methods: `isEven(int input)` and `highComplexityMethod(int a, int b, int c)`. The `isEven` method checks if the given integer is even, while the `highComplexityMethod` prints statements based on the signs of three integers.

2. Package/module name
org.example

3. Class/file name
Service.java

4. Detailed Documentation
   - Function/Method 1: isEven(int input)
     - Description: Checks if the given integer is even.
     - Parameters: 
       - input: An integer to be checked for evenness.
     - Return Values: 
       - boolean: True if the input is even, False otherwise.
     - Important Logic: The method uses the modulo operator (`%`) to determine if the input is divisible by 2.
   - Function/Method 2: highComplexityMethod(int a, int b, int c)
     - Description: Prints statements based on the signs of three integers.
     - Parameters: 
       - a, b, c: Integers to be checked for their signs.
     - Return Values: None
     - Important Logic: The method uses nested if-else statements to print different messages depending on the signs of the input integers.

5. Pseudo Code
```python
// Class: Service

// Method: isEven(int input)
  1. Check if input is even by using modulo operator
     - If input % 2 == 0, return True
     - Otherwise, return False

// Method: highComplexityMethod(int a, int b, int c)
  1. Check the sign of 'a'
     - If a == 0, print "a is positive"
       - Check the sign of 'b'
         - If b > 0, print "b is positive"
           - Check the sign of 'c'
             - If c > 0, print "c is positive"
             - Otherwise, print "c is non-positive"
         - Otherwise, print "b is non-positive"
           - Check the sign of 'c'
             - If c > 0, print "c is positive"
             - Otherwise, print "c is non-positive"
     - Else if a < 0, print "a is non-positive"
       - Check the sign of 'b'
         - If b > 0, print "b is positive"
           - Check the sign of 'c'
             - If c > 0, print "c is positive"
             - Otherwise, print "c is non-positive"
         - Otherwise, print "b is non-positive"
           - Check the sign of 'c'
             - If c > 0, print "c is positive"
             - Otherwise, print "c is non-positive"
     - Otherwise, print "a is non-positive"
       - Check the sign of 'b'
         - If b > 0, print "b is positive"
           - Check the sign of 'c'
             - If c > 0, print "c is positive"
             - Otherwise, print "c is non-positive"
         - Otherwise, print "b is non-positive"
           - Check the sign of 'c'
             - If c > 0, print "c is positive"
             - Otherwise, print "c is non-positive"
```