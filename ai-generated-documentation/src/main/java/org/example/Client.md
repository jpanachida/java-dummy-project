![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

1. Overview
The provided Java code defines a `Client` class that interacts with a `Service` object to generate personalized greetings based on the length of the input name. The `greeting` method checks if the name is not null or empty, then determines whether the length of the name is even or odd. If the length is even, it returns the greeting in uppercase; otherwise, it returns the greeting in the original case.

2. Package/module name
```java
package org.example;
```
The code belongs to the `org.example` package.

3. Class/file name
```java
public class Client {
    // ...
}
```
The class is named `Client` and is defined in the file `Client.java`.

4. Detailed Documentation
### Function/Method 1: Constructor
- Description: Initializes a new instance of the `Client` class with a reference to a `Service` object.
- Parameters:
  - `service` (Service): The service object that will be used to determine if the name length is even.
- Return Values: None
- Important Logic: The constructor assigns the provided `Service` object to the class field `service`.

### Function/Method 2: greeting
- Description: Generates a personalized greeting based on the input name and the length of the name.
- Parameters:
  - `name` (String): The name to be used in the greeting.
- Return Values:
  - String: The personalized greeting, either in uppercase or original case depending on the name length.
- Important Logic:
  1. Validate the input name: If it is null or empty, throw an `IllegalArgumentException`.
  2. Check if the length of the name is even using the `Service` object's `isEven` method.
  3. Format the greeting string with the input name.
  4. Return the greeting in uppercase if the name length is even; otherwise, return the greeting in the original case.

5. Pseudo Code
```java
// Class: Client

// Method: greeting(String name)
  1. Check if name is null or empty
     - If true, throw IllegalArgumentException
  2. Get the length of the name
  3. Call service.isEven with the name length
     - Store the result in a boolean variable called even
  4. Format the greeting string using the name
  5. If even is true, convert the greeting to uppercase
  6. Return the greeting
```