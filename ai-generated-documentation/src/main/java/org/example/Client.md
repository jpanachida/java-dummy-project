![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Client.java Documentation

**1. Overview:**

This Java code defines a `Client` class that interacts with a `Service` object to generate greetings. The client receives a name as input, validates it, checks if its length is even using the `Service`'s `isEven()` method, and returns a greeting accordingly (uppercase if the length is even, lowercase otherwise).

**2. Package/module name:**

org.example

**3. Class/file name:**

Client.java

**4. Detailed Documentation:**

   - **Class: Client**
     -  Description: This class represents a client that interacts with a `Service` object to generate greetings based on a provided name. 
     -  Dependencies: Requires an instance of the `Service` class.

   - **Constructor: Client(Service service)**
     - Description: Initializes a new `Client` object, associating it with a given `Service` instance.
     - Parameters:
       - `service`: An instance of the `Service` class used for checking if a length is even.
     - Return Values: None

   - **Method: greeting(String name)**
     - Description: Generates a greeting message based on the provided name. 
     - Parameters:
       - `name`: The name to be used in the greeting message (cannot be null or empty).
     - Return Values: A string containing the generated greeting message, either uppercase or lowercase depending on the length of the name.
     - Important Logic:
       - **Validation:** Checks if the provided `name` is null or empty. If so, throws an `IllegalArgumentException`.
       - **Even Length Check:** Calls the `isEven()` method of the associated `Service` object to determine if the length of the `name` is even.
       - **Greeting Generation:** Formats a greeting message using string interpolation ("Hello, %s"). 
       - **Case Handling:** If the name's length is even, returns the greeting in uppercase; otherwise, returns it in lowercase.

**5. Pseudo Code:**


```
// Class: Client

// Method: greeting(name)
  1. Check if 'name' is null or empty:
    - If true, throw an "IllegalArgumentException" with message "'name' must not be null or empty".
  2. Call the 'isEven()' method of the associated 'Service' object, passing the length of 'name' as input. 
  3. Store the result (true/false) in a variable called 'even'.
  4. Format a greeting message using string interpolation: "Hello, %s" with 'name' substituted.
  5. If 'even' is true:
    - Return the formatted greeting message in uppercase.
  6. Else:
    - Return the formatted greeting message as is (lowercase). 


```



**Dependencies and Libraries:**

* **Service Class:** This code assumes the existence of a `Service` class with an `isEven()` method. No specific library dependency is mentioned. In other languages, you could use equivalent libraries for mathematical operations or data validation. For example:
    - Java:  No specific library needed, as `isEven()` can be implemented directly.
    - Python: You could use the built-in `math` module for even number checks.
    - C++: Use standard library functions like `std::abs()` and modulo operator (`%`) to check for evenness.



