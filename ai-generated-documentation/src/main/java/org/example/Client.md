![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Client.java Documentation

**1. Overview:**

This Java code defines a `Client` class that interacts with a `Service` object to generate greetings. The client takes a name as input and returns a greeting string. The greeting is formatted differently based on whether the length of the name is even or odd. 

**2. Package/module name:**

org.example

**3. Class/file name:**

Client.java

**4. Detailed Documentation:**

* **Class `Client`**:
    -  **Description:** This class represents a client that utilizes a `Service` object to generate greetings based on a provided name. 
    - **Dependencies:** The `Client` class depends on the `Service` interface, which is assumed to have an `isEven()` method for determining if a number is even.

* **Constructor `Client(Service service)`**:
    -  **Description:** Initializes a new instance of the `Client` class with a given `Service` object. 
    -  **Parameters:**
        - `service`: A `Service` object responsible for handling the logic related to determining if a number is even.
    - **Return Values:** None

* **Method `greeting(String name)`**:
    -  **Description:** Generates and returns a greeting string based on the provided `name`. 
    -  **Parameters:**
        - `name`: A String representing the name to be used in the greeting.
    -  **Return Values:** A String containing the formatted greeting.
    - **Important Logic:**
        1. **Input Validation:** Checks if the `name` is null or empty. If so, throws an `IllegalArgumentException` with a message indicating that the 'name' must not be null or empty.
        2. **Even/Odd Check:** Calls the `isEven()` method of the provided `Service` object to determine if the length of the `name` is even.
        3. **Greeting Formatting:** Formats a greeting string using the provided `name`. 
        4. **Case Sensitivity:** If the length of the name is even, the greeting is returned in uppercase; otherwise, it is returned in lowercase.

**5. Pseudo Code:**


```
// Class: Client

// Method: greeting(name)
  1. Check if 'name' is null or empty:
    - If true, throw an IllegalArgumentException with message "'name' must not be null or empty".
  2. Call the 'isEven' method of the 'service' object with the length of 'name'.
    - Store the result (boolean) in a variable called 'even'.
  3. Format a greeting string using the 'name': 
    - Example: "Hello, %s".formatted(name)
  4. If 'even' is true:
    - Return the formatted greeting in uppercase.
  5. Else:
    - Return the formatted greeting as is (lowercase).



```

**Dependencies and Libraries:**


* **Service Interface:** This code assumes the existence of a `Service` interface with an `isEven()` method. In other languages, you could use equivalent libraries or interfaces for checking even/odd numbers. 
    * Java:  No specific library is needed; you can implement the `Service` interface yourself.
    * Python: You could use built-in functions like `len(name) % 2 == 0` to check for even length.
    * C++: Use the modulo operator (`%`) to check if the length of the name divided by 2 has a remainder of 0.



