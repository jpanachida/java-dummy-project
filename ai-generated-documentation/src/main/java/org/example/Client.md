![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
The `Client` class is a simple utility that produces a greeting message for a given name.  
It relies on an external `Service` to decide whether the length of the name is even.  
If the length is even, the greeting is returned in all‑uppercase; otherwise it is returned as‑is.  
The class validates its input and throws an `IllegalArgumentException` when the name is `null` or blank.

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
| **`Client(Service service)`** | Constructor that injects a `Service` instance. | `service` – an object that implements the `Service` interface (must provide `boolean isEven(int)`). | None (initialises the object). | Stores the supplied `service` in a `final` field, ensuring immutability of the dependency. |
| **`String greeting(String name)`** | Generates a greeting for the supplied `name`. | `name` – the name to greet. | `String` – the greeting message. | 1. **Input validation** – throws `IllegalArgumentException` if `name` is `null` or blank (`String.isBlank()` requires Java 11+).  <br>2. **Even‑length check** – calls `service.isEven(name.length())`.  <br>3. **Message construction** – uses `String.formatted` (equivalent to `String.format`) to build `"Hello, %s"`.  <br>4. **Conditional formatting** – if the length is even, returns the greeting in upper‑case (`String.toUpperCase()`); otherwise returns the greeting unchanged. |

**Key Variables & Data Structures**

| Variable | Type | Purpose |
|----------|------|---------|
| `service` | `Service` | Dependency used to determine if a number is even. |
| `name` | `String` | Input name to greet. |
| `even` | `boolean` | Result of `service.isEven(name.length())`. |
| `greeting` | `String` | The formatted greeting message. |

**Assumptions & Dependencies**

* The `Service` interface/class must provide a method `boolean isEven(int number)`.  
* The code targets Java 11 or newer (uses `String.isBlank()` and `String.formatted`).  
* No external libraries are required beyond the JDK.  
* The class is **not** security‑sensitive; it performs no authentication, encryption, or handling of secrets.

---

**5. Pseudo Code**

```
// Class: Client

// Method: greeting(name)
  1. Validate input
     - If name is null OR name is blank
         - Throw IllegalArgumentException("'name' must not be null or empty")
  2. Determine evenness
     - even ← service.isEven(length of name)
  3. Build greeting
     - greeting ← "Hello, " + name
  4. Apply case based on evenness
     - If even is true
         - Return greeting converted to upper case
     - Else
         - Return greeting
```

*The pseudocode preserves all edge‑case handling (null/blank name) and the conditional logic that decides whether the greeting is returned in uppercase.*