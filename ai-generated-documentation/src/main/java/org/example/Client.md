![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Client.java Documentation and Pseudocode

**1. Overview**

The `Client` class demonstrates a simple interaction with a `Service` object. It takes a `Service` object as a dependency in its constructor and provides a `greeting` method that generates a personalized greeting based on a given name. The greeting is formatted differently depending on whether the length of the name is even or odd.

**2. Package/module name:**

`org.example`

**3. Class/file name:**

`Client.java`

**4. Detailed Documentation**

**- Class `Client`**

   - **Description:** This class represents a client that utilizes the functionality provided by a `Service` object. It handles the input of a name and generates a personalized greeting based on the name's length.

   - **Constructor `Client(Service service)`**

     - **Description:** Initializes a new `Client` instance with the provided `Service` object.
     - **Parameters:**
       - `service`: A `Service` object responsible for providing the `isEven` method.
     - **Return Values:** None.

   - **Method `greeting(String name)`**

     - **Description:** Generates a personalized greeting based on the provided `name`.
     - **Parameters:**
       - `name`: A `String` representing the name to be used in the greeting.
     - **Return Values:**
       - A `String` containing the generated greeting.
     - **Important Logic:**
       - **Input Validation:** Checks if the `name` is null or empty. If so, throws an `IllegalArgumentException`.
       - **Service Interaction:** Calls the `isEven` method of the `service` object to determine if the length of the `name` is even.
       - **Greeting Generation:** Formats a greeting string using the provided `name`.
       - **Case Sensitivity:** If the length of the `name` is even, the greeting is returned in uppercase; otherwise, it is returned in lowercase.

**5. Pseudo Code**

```
// Class: Client

// Method: greeting(name)
  1. Check if name is null or empty:
    - If true, throw an "IllegalArgumentException" with message "'name' must not be null or empty".
  2. Call service.isEven(name.length()):
    - Get result: isEven
  3. Format greeting string: "Hello, %s" formatted with name.
  4. If isEven is true:
    - Return greeting string in uppercase.
  5. Else:
    - Return greeting string in lowercase.
```



**Dependencies and Libraries:**

- The code relies on a `Service` class, which is not provided. This class likely contains the `isEven` method.

- **Equivalent Libraries:**

  - **Java:**  No direct equivalent for the `Service` class, as it's a custom implementation. You could create a separate class with the `isEven` method.
  - **Python:**  No direct equivalent, but you could define a function `is_even(length)` to perform the same check.
  - **C++:**  No direct equivalent, but you could create a class with an `isEven` method.



