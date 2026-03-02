![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Client.java Documentation

**1. Overview:**

This Java code defines a `Client` class that interacts with a `Service` object to generate greetings. The client receives a name as input and uses the service to determine if the length of the name is even. Based on this, it returns either a standard greeting or an uppercase version of the greeting. 

**2. Package/module name:**

org.example

**3. Class/file name:**

Client.java

**4. Detailed Documentation:**

   - **Class `Client`**:
     - **Description:** This class encapsulates the logic for generating greetings based on a provided name and interaction with a `Service` object.
     - **Fields:**
       - `service`: A private field of type `Service` that holds an instance of the service used for checking if a number is even.

     - **Constructor `Client(Service service)`**:
       - **Description:** Initializes a new `Client` object with the provided `Service` instance.
       - **Parameters:**
         - `service`: An instance of the `Service` class.
       - **Return Value:** None.

     - **Method `greeting(String name)`**:
       - **Description:** Generates a greeting string based on the input name and whether its length is even.
       - **Parameters:**
         - `name`: A String representing the name to be used in the greeting.
       - **Return Value:** A String containing the generated greeting, either standard or uppercase depending on the name's length.
       - **Important Logic:**
         - It first checks if the input `name` is null or empty. If so, it throws an `IllegalArgumentException`.
         - It calls the `isEven()` method of the `service` object to determine if the length of the `name` is even.
         - Based on the result, it formats a greeting string using string interpolation and returns either the standard greeting or its uppercase version.

**5. Pseudo Code:**


```
// Class: Client
// Method: greeting(String name)
  1. Check if 'name' is null or empty:
    - If true, throw an IllegalArgumentException with message "'name' must not be null or empty".
  2. Call the 'isEven()' method of the 'service' object, passing the length of 'name' as input. 
  3. Store the result (true/false) in a boolean variable called 'even'.
  4. Format a greeting string using string interpolation with the 'name' variable: "Hello, %s".formatted(name).
  5. If 'even' is true:
    - Convert the greeting string to uppercase and return it.
  6. Else:
    - Return the original greeting string. 



```

**Dependencies and Libraries:**


* **Service**: This code assumes the existence of a `Service` class with an `isEven()` method. In other languages, you could use equivalent libraries for mathematical operations or boolean checks. For example:
    * Java: Built-in Math library for even number checking.
    * Python: The `math` module provides functions like `mod` to check for even numbers.
    * C++: Standard library includes operators and functions for modulo operation and comparison.



