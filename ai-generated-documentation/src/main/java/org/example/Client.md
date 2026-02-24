![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

1. Overview
The provided Java code defines a `Client` class that interacts with a `Service` object to generate personalized greetings based on the length of the input name. The `Client` class ensures the input name is not null or empty and then delegates the check for an even-length name to the `Service` object. Depending on the result, it formats and returns the greeting in uppercase if the name length is even or as is if the name length is odd.

2. Package/module name
```java
package org.example;
```
The code belongs to the `org.example` package.

3. Class/file name
```java
public class Client
```
The class is named `Client`, and the file is also named `Client.java`.

4. Detailed Documentation
### Function/Method 1: Client(Service service)
- Description: The constructor initializes the `Client` object with a reference to a `Service` object.
- Parameters:
  - `Service service`: The `Service` object that will be used for generating greetings.
- Return Values: None
- Important Logic: The constructor assigns the provided `Service` object to the class field `service`.

### Function/Method 2: greeting(String name)
- Description: Generates a personalized greeting based on the input name's length.
- Parameters:
  - `String name`: The name for which the greeting will be generated.
- Return Values:
  - `String`: The formatted greeting.
- Important Logic:
  1. Validate the input name is not null or empty.
  2. Delegate the check for an even-length name to the `Service` object.
  3. Format the greeting and return it in uppercase if the name length is even, otherwise return it as is.

5. Pseudo Code
```java
// Class: Client

// Method: greeting(String name)
  1. Check if 'name' is null or empty
     - If true, throw an IllegalArgumentException
  2. Get the length of the input 'name'
  3. Delegate to Service object to check if the length is even
     - Call service.isEven(name.length())
  4. Format the greeting using the input 'name'
     - Create a greeting string: "Hello, %s"
  5. Check the result from the Service object
     - If true (even length), convert the greeting to uppercase
     - If false (odd length), keep the greeting as is
  6. Return the formatted greeting
```