![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Client.java Documentation

**1. Overview:**

This Java code defines a `Client` class that interacts with a `Service` object to generate greetings. The client takes a name as input and returns a greeting string. The greeting is formatted differently depending on whether the length of the name is even or odd. 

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
        - `name`: A String representing the recipient's name.
    -  **Return Values:**
        - A String containing the formatted greeting. The greeting is in uppercase if the length of the name is even, otherwise, it is returned as normal case.
    - **Important Logic:**
        1. **Input Validation:** Checks if the `name` parameter is null or empty. If so, throws an `IllegalArgumentException` with a message indicating that the 'name' must not be null or empty.
        2. **Even Length Check:** Calls the `isEven()` method of the provided `Service` object to determine if the length of the `name` string is even.
        3. **Greeting Formatting:** Formats the greeting string using a placeholder "%s" and inserts the `name`. 
        4. **Case Conversion:** If the name length is even, converts the greeting string to uppercase; otherwise, returns it in its original case.

**5. Pseudo Code:**


```
// Class: Client

// Method: greeting(name)
  1. Check if 'name' is null or empty:
    - If true, throw an IllegalArgumentException with message "'name' must not be null or empty".
  2. Call the 'isEven' method of the service object with the length of 'name'.
    - Store the result (boolean) in a variable called 'even'.
  3. Format the greeting string using "Hello, %s" and insert 'name'.
  4. If 'even' is true:
    - Convert the greeting string to uppercase.
  5. Return the formatted greeting string. 


```



**Dependencies and Libraries:**

* **Service Interface:** This code assumes the existence of a `Service` interface with an `isEven()` method. In other languages, equivalent functionality could be achieved using built-in libraries or custom implementations for checking even numbers. For example:
    - Java:  The `Math.abs()` and modulo operator (`%`) can be used to determine if a number is even.
    - Python: The `even()` function from the `math` module can be used. 


