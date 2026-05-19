![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Client.java Documentation

**1. Overview:**

The `Client` class demonstrates a simple interaction with a service. It takes a `Service` object as input and provides a `greeting` method that generates a personalized greeting based on a given name. The greeting is formatted differently depending on whether the length of the name is even or odd. 

**2. Package/module name:**

org.example

**3. Class/file name:**

Client.java

**4. Detailed Documentation:**

   - **Class `Client`**:
     - **Description:** This class encapsulates client logic for interacting with a service. It holds a reference to a `Service` object and provides a method to generate personalized greetings.
     - **Constructor `Client(Service service)`**:
       - **Description:** Initializes a new `Client` instance, associating it with the provided `Service` object.
       - **Parameters:**
         - `service`: A `Service` object responsible for handling even/odd checks.
     - **Method `greeting(String name)`**:
       - **Description:** Generates a personalized greeting based on the input `name`. The greeting is formatted differently depending on whether the length of the name is even or odd.
       - **Parameters:**
         - `name`: A string representing the recipient's name.
       - **Return Values:**
         - A string containing the generated greeting, either in uppercase (if the name length is even) or lowercase (if the name length is odd).
       - **Important Logic:**
         - Validates that the input `name` is not null or empty. Throws an `IllegalArgumentException` if it is.
         - Calls the `isEven()` method of the associated `Service` object to determine if the length of the `name` is even.
         - Formats a greeting string using string interpolation.
         - Returns the formatted greeting in uppercase if the name length is even, otherwise returns it in lowercase.

**5. Pseudo Code:**


```
// Class: Client
// Method: greeting(name)

  1. Check if 'name' is null or empty:
     - If true, throw an "IllegalArgumentException" with message "'name' must not be null or empty".
  2. Call the 'isEven()' method of the associated 'Service' object, passing the length of 'name' as input. 
     - Store the result (true if even, false otherwise) in a variable called 'isEven'.
  3. Format a greeting string using string interpolation: "Hello, %s" with 'name' substituted.
  4. If 'isEven' is true:
     - Convert the formatted greeting to uppercase and return it.
  5. Else (if 'isEven' is false):
     - Return the formatted greeting as is. 


```



**Dependencies and Libraries:**

* The code assumes the existence of a `Service` interface or class with an `isEven()` method. This could be implemented using various libraries depending on the target language. For example:
    * **Java:**  No specific library dependency, but you might use built-in Java functionalities for even/odd checks.
    * **Python:** You could use the `math` module's `modf()` function to check if the remainder of the length divided by 2 is 0.



