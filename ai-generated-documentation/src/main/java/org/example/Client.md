![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
`Client` is a simple façade that delegates a numeric check to a `Service` implementation and formats a greeting string based on the result. It validates the input name, queries the service to determine if the name’s length is even, and returns a greeting that is either normal‑case or all‑caps depending on that check.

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
| **`Client(Service service)`** | Constructor that stores a reference to a `Service` instance. | `service` – an object that implements the `Service` interface. | None (constructor) | The constructor simply assigns the passed `service` to a private final field. No validation is performed here. |
| **`String greeting(String name)`** | Generates a greeting for the supplied `name`. The greeting is converted to upper‑case if the length of `name` is even, otherwise it is returned unchanged. | `name` – the name to greet. Must be non‑null and non‑blank. | A `String` containing the greeting, either in normal case or all‑caps. | 1. **Input validation** – throws `IllegalArgumentException` if `name` is `null` or blank. 2. **Even‑length check** – calls `service.isEven(name.length())`. 3. **Greeting construction** – uses `String.formatted` to create `"Hello, %s"`. 4. **Case transformation** – if the length is even, returns the greeting in upper‑case; otherwise returns it unchanged. |

### Key Variables & Data Structures
- `private final Service service;` – holds the dependency that provides the `isEven(int)` method.  
- `boolean even;` – temporary flag indicating whether the name length is even.  
- `String greeting;` – the formatted greeting string before any case transformation.

### Assumptions & Dependencies
- The `Service` interface (not shown) must expose a method `boolean isEven(int number)`.  
- The code relies on Java 17+ features (`String.formatted`).  
- No external libraries are used; all functionality is provided by the JDK.

### Edge Cases & Error Handling
- **Null or blank name** – immediately throws `IllegalArgumentException` with a clear message.  
- **Service implementation** – if `service.isEven` throws an exception, it propagates up unchanged (no catch block).  
- **Name length zero** – considered even; greeting will be returned in upper‑case.

---

**5. Pseudo Code**

```
// Class: Client

// Constructor: Client(service)
  1. Store the provided service reference in a private field.

// Method: greeting(name)
  1. Validate input
     - If name is null OR name is blank
         - Throw IllegalArgumentException("'name' must not be null or empty")
  2. Determine if name length is even
     - Call service.isEven(length of name)
     - Store result in variable 'even'
  3. Build greeting string
     - greeting = "Hello, " + name
  4. Apply case transformation based on even flag
     - If even is true
         - Return greeting converted to upper case
     - Else
         - Return greeting unchanged
```

---

**6. Suggested Equivalent Libraries in Other Languages**

| Language | Equivalent Functionality | Notes |
|----------|--------------------------|-------|
| **Python** | `len(name)` and `name.isdigit()` for length check; `str.upper()` for case conversion | Use a dependency injection pattern to pass a service object with an `is_even(number)` method. |
| **JavaScript/TypeScript** | `name.length` and `name.trim().length > 0`; `toUpperCase()` | Service can be a simple object with an `isEven(number)` method. |
| **C#** | `name.Length`, `string.IsNullOrWhiteSpace(name)`; `ToUpper()` | Service interface with `bool IsEven(int number)` method. |
| **C++** | `name.size()`, `name.empty()`; `std::transform` with `toupper` | Service can be an abstract base class with a virtual `bool isEven(int)` method. |

These equivalents provide the same validation, length checking, and string manipulation capabilities required by the `Client` class.