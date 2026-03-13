![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Client.java Documentation and Pseudocode

**1. Overview:**

The `Client` class demonstrates a simple interaction with a `Service` object. It takes a `Service` instance in its constructor and provides a `greeting` method that generates a personalized greeting based on a given name. The greeting is formatted differently depending on whether the length of the name is even or odd.

**2. Package/module name:**

org.example

**3. Class/file name:**

Client.java

**4. Detailed Documentation:**

**- Class `Client`:**

   - **Description:**  Represents a client that interacts with a `Service` object to generate personalized greetings.

   - **Fields:**

     - `service`: A `Service` object responsible for handling the even/odd check.

   - **Constructor:**

     - `Client(Service service)`: Initializes a new `Client` instance with the provided `Service` object.

   - **Methods:**

     - `greeting(String name)`: Generates a personalized greeting based on the provided `name`.

       - **Description:** Takes a `name` string as input and returns a formatted greeting. If the length of the name is even, the greeting is returned in uppercase; otherwise, it is returned in lowercase.

       - **Parameters:**

         - `name`: A string representing the name to be used in the greeting.

       - **Return Values:**

         - A string containing the formatted greeting.

       - **Important Logic:**

         - Validates the `name` parameter to ensure it is not null or empty. Throws an `IllegalArgumentException` if it is.
         - Calls the `isEven` method of the `service` object to determine if the length of the `name` is even.
         - Formats the greeting string using string interpolation.
         - Returns the greeting in uppercase if the length is even, otherwise in lowercase.

**5. Pseudo Code:**

```
// Class: Client

// Method: greeting(name)
  1. Check if the 'name' parameter is null or empty:
    - If true, throw an "IllegalArgumentException" with the message "'name' must not be null or empty".
  2. Call the 'isEven' method of the 'service' object, passing the length of the 'name' as input.
  3. Format the greeting string using string interpolation, substituting the 'name' into the string.
  4. If the result of 'isEven' is true:
    - Convert the greeting string to uppercase.
  5. Return the formatted greeting string.
```



**Dependencies and Libraries:**

- The code assumes the existence of a `Service` class with an `isEven` method. This class is not provided in the given code snippet.

- No specific libraries are used in the provided code.



**Edge Cases and Error Handling:**

- The code handles the edge case of an empty or null `name` by throwing an `IllegalArgumentException`.

- The `isEven` method of the `Service` object is assumed to handle any potential errors related to the input length.



