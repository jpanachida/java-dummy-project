![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Client.java Documentation

**1. Overview:**

This Java code defines a `Client` class that interacts with a `Service` object to generate greetings. The `Client` class takes a `Service` object as a constructor parameter and uses it to determine if the length of a given name is even. Based on this, it returns a greeting in either uppercase or lowercase.

**2. Package/module name:**

org.example

**3. Class/file name:**

Client.java

**4. Detailed Documentation:**

**- Class `Client`:**

   - **Description:**  This class encapsulates the logic for generating greetings based on a provided name and interaction with a `Service` object.

   - **Constructor `Client(Service service)`:**

     - **Description:** Initializes a new `Client` instance with the provided `Service` object.
     - **Parameters:**
       - `service`: A `Service` object responsible for determining if a number is even.
     - **Return Values:** None.

   - **Method `greeting(String name)`:**

     - **Description:** Generates a greeting string based on the provided name. If the length of the name is even, the greeting is returned in uppercase; otherwise, it is returned in lowercase.
     - **Parameters:**
       - `name`: A String representing the name to be used in the greeting.
     - **Return Values:** A String containing the generated greeting.
     - **Important Logic:**
       - It first validates the input `name` to ensure it is not null or empty. If it is, an `IllegalArgumentException` is thrown.
       - It calls the `isEven()` method of the `service` object to determine if the length of the `name` is even.
       - Based on the result of `isEven()`, it formats the greeting string using string interpolation and returns it in uppercase or lowercase accordingly.

**5. Pseudo Code:**

```
// Class: Client

// Method: greeting(name)
  1. Check if the 'name' is null or empty:
    - If true, throw an "IllegalArgumentException" with the message "'name' must not be null or empty".
  2. Call the 'isEven' method of the 'service' object, passing the length of the 'name' as an argument.
  3. If 'isEven' returns true:
    - Format the greeting string using string interpolation, converting the 'name' to uppercase.
  4. Else:
    - Format the greeting string using string interpolation, keeping the 'name' as is.
  5. Return the formatted greeting string.
```



**Dependencies and Libraries:**

- The code relies on a `Service` object, which is not defined in the provided snippet. This suggests a dependency on another class or module containing the `Service` interface and its implementation.

- No specific external libraries are used in the provided code.



