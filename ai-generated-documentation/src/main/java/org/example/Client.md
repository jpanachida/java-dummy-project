![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
`Client.java` is a simple Java class that delegates a numeric check to a `Service` implementation and uses the result to format a greeting string. The greeting is returned in uppercase if the length of the supplied name is an even number; otherwise, it is returned unchanged. The class validates its input and throws an `IllegalArgumentException` when the name is null or blank.

---

**2. Package / Module Name**  
`org.example`

---

**3. Class / File Name**  
`Client.java`

---

**4. Detailed Documentation**

| Method | Description | Parameters | Return Value | Important Logic |
|--------|-------------|------------|--------------|-----------------|
| **`Client(Service service)`** | Constructor that stores a reference to a `Service` instance. | `service` – an object that implements the `Service` interface. | None (constructor) | The constructor simply assigns the passed `service` to the private final field `service`. No validation is performed here. |
| **`String greeting(String name)`** | Generates a greeting for the supplied `name`. The greeting is converted to uppercase if the length of `name` is an even number according to the `Service.isEven(int)` method. | `name` – the name to greet. Must be non?null and non?blank. | A `String` containing the greeting, either in normal or uppercase form. | 1. **Input validation** – If `name` is `null` or blank (`String.isBlank()`), an `IllegalArgumentException` is thrown with a clear message.  <br>2. **Even?length check** – Calls `service.isEven(name.length())`.  <br>3. **Greeting construction** – Uses `String.formatted` to create `"Hello, %s".formatted(name)`.  <br>4. **Conditional formatting** – If the length is even, the greeting is converted to uppercase (`toUpperCase()`); otherwise, it is returned unchanged. |

### Key Variables & Data Structures
- `private final Service service;` – Holds the dependency that provides the `isEven(int)` method.  
- `boolean even;` – Local flag indicating whether the name length is even.  
- `String greeting;` – Local variable holding the formatted greeting before any case transformation.

### Assumptions & Dependencies
- The `Service` interface (or class) must expose a method `boolean isEven(int number)`.  
- The `Service` implementation is responsible for correctly determining evenness; the `Client` trusts this result.  
- No external libraries are used beyond the standard JDK (`String`, `IllegalArgumentException`).  
- The code is **not** security?sensitive; it does not handle credentials, encryption, or sensitive data.

---

**5. Pseudo Code**

```
// Class: Client

// Constructor: Client(service)
  1. Store the provided service instance in the private field 'service'.

// Method: greeting(name)
  1. Validate input
     - If name is null OR name is blank
         - Throw IllegalArgumentException("'name' must not be null or empty")
  2. Determine evenness
     - Call service.isEven(length of name) and store result in 'even'
  3. Build greeting
     - greeting = "Hello, " + name
  4. Apply case transformation based on evenness
     - If even is true
         - Convert greeting to uppercase
     - Else
         - Keep greeting as is
  5. Return the resulting greeting string
```

This pseudocode captures all edge cases (null/blank input) and the core logic of the `greeting` method, including the conditional uppercase transformation. No external dependencies or error?handling beyond the `IllegalArgumentException` are required.