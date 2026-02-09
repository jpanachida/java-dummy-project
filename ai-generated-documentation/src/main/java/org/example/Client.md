![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
The `Client` class is a simple façade that delegates a length‑based decision to a `Service` implementation.  
Given a non‑null, non‑blank name, it asks the service whether the name’s length is even.  
If the length is even, it returns a greeting in all‑caps; otherwise it returns the greeting unchanged.  
The class validates its input and throws an `IllegalArgumentException` for invalid names.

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
| **`Client(Service service)`** | Constructor that stores a reference to a `Service` instance. | `service` – an object that implements the `Service` interface. | None (initialises the object). | *No validation is performed on `service`; callers must ensure it is non‑null.* |
| **`String greeting(String name)`** | Generates a greeting for the supplied name. The greeting is upper‑cased if the name’s length is even. | `name` – the name to greet. Must be non‑null and non‑blank. | A `String` containing the greeting. | *Input validation:* throws `IllegalArgumentException` if `name` is `null` or blank. <br>*Length check:* calls `service.isEven(name.length())`. <br>*Greeting construction:* uses `String.formatted` to create `"Hello, %s"`. <br>*Case handling:* returns `greeting.toUpperCase()` when the length is even, otherwise returns `greeting` unchanged. |

### Key Variables & Data Structures
- `private final Service service;` – immutable reference to the service dependency.  
- `boolean even;` – local flag indicating whether the name length is even.  
- `String greeting;` – the formatted greeting string.

### Assumptions & Dependencies
- **Service Interface**: The code assumes a `Service` type with a method `boolean isEven(int value)`. The actual implementation is supplied by the caller.  
- **Java Version**: Requires Java 11+ for `String.isBlank()` and `String.formatted()`.  
- **Thread‑Safety**: The class is immutable; `greeting` is stateless, so it is thread‑safe as long as the supplied `Service` implementation is thread‑safe.  
- **Security**: No sensitive data, secrets, or authentication logic is present; the code is not security‑sensitive.  
- **Error Handling**: Only `IllegalArgumentException` is thrown for invalid input; no other checked exceptions are used.

---

**5. Pseudo Code**

```
// Class: Client

// Constructor: Client(service)
  1. Store the provided service reference in a private final field.

// Method: greeting(name)
  1. Validate input
     - If name is null OR name is blank
         - Throw IllegalArgumentException("'name' must not be null or empty")
  2. Determine if name length is even
     - Call service.isEven(name.length())
     - Store result in variable 'even'
  3. Build greeting string
     - greeting = "Hello, " + name
  4. Apply case transformation based on evenness
     - If even is true
         - Return greeting converted to upper case
     - Else
         - Return greeting unchanged
```

This pseudocode captures all edge cases (null/blank name) and the core logic of the `Client` class without referencing any specific programming language syntax.