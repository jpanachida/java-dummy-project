![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
The `Client` class is a lightweight wrapper around a `Service` dependency that provides a single public method, `greeting(String name)`.  
The method validates the input, determines whether the length of the supplied name is even or odd by delegating to the `Service`, and then returns a greeting string. If the length is even, the greeting is returned in all?uppercase; otherwise it is returned unchanged.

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
| **`Client(Service service)`** | Constructor that injects a `Service` instance. The `service` field is declared `final`, making the `Client` immutable after construction. | `service` – an instance of `Service` that must provide an `isEven(int)` method. | None (constructor) | *Dependency Injection*: The `Client` does not create the `Service`; it is supplied externally, enabling easy testing and substitution. |
| **`String greeting(String name)`** | Generates a greeting for the supplied `name`. The greeting is `"Hello, <name>"`. If the length of `name` is even, the greeting is returned in uppercase; otherwise it is returned as?is. | `name` – the name to greet. Must be non?null and non?blank. | A `String` containing the greeting, either in normal or uppercase form. | *Input validation*: Throws `IllegalArgumentException` if `name` is `null` or blank (`String.isBlank()` checks for empty or whitespace?only strings).<br>*Even?length check*: Delegates to `service.isEven(name.length())` to decide case conversion.<br>*String formatting*: Uses `String.formatted()` (Java?17+) to build the greeting.<br>*Case conversion*: Uses `String.toUpperCase()` when the length is even. |

### Key Variables & Data Structures
- `private final Service service;` – Holds the injected dependency. Declared `final` to guarantee immutability.
- `boolean even;` – Local flag indicating whether the name length is even.
- `String greeting;` – Local variable holding the formatted greeting before case conversion.

### Assumptions & Dependencies
- **`Service` interface/class**: Must expose a method `boolean isEven(int number)`. The implementation is not part of this file; it is supplied externally (e.g., via dependency injection or a mock in tests).
- **Java version**: Requires Java?17 or newer for `String.formatted()`. Earlier versions can replace it with `String.format("Hello, %s", name)`.
- **Thread safety**: The class is immutable and stateless; it is safe for concurrent use as long as the injected `Service` is thread?safe.
- **Security**: No sensitive data or secrets are handled; the code is not security?critical.

---

**5. Pseudo Code**

```
// Class: Client

// Constructor: Client(service)
  1. Store the provided service instance in a private final field.

// Method: greeting(name)
  1. Validate input
     - If name is null OR name is blank (empty or only whitespace)
         - Throw IllegalArgumentException("'name' must not be null or empty")
  2. Determine evenness of name length
     - Call service.isEven(length of name)
     - Store result in variable 'even'
  3. Build greeting string
     - greeting = "Hello, " + name
  4. Apply case conversion based on evenness
     - If even is true
         - Return greeting converted to all uppercase
     - Else
         - Return greeting unchanged
```

This pseudocode captures all edge cases (null/blank input), the delegation to the `Service`, and the conditional case transformation. It is written in a language?agnostic style, focusing on the logical flow rather than specific syntax.