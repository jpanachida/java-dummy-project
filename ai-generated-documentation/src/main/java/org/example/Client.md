![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

1. Overview
The provided Java code defines a `Client` class that interacts with a `Service` object to generate personalized greetings based on the length of the input name. The `Client` class ensures the input name is not null or empty and then delegates the check for an even-length name to the `Service` object. Depending on the result, it formats and returns the greeting in uppercase if the name length is even or as is if the name length is odd.

2. Package/module name
org.example

3. Class/file name
Client.java

4. Detailed Documentation
   - Function/Method 1: Client Constructor
     - Description: Initializes a new instance of the Client class with a Service object.
     - Parameters: 
       - service: A Service object used to check if the name length is even.
     - Return Values: None
     - Important Logic: The constructor stores the provided Service object in an instance variable for later use.
   - Function/Method 2: greeting(String name)
     - Description: Generates a personalized greeting based on the input name and its length.
     - Parameters: 
       - name: A string representing the name to greet.
     - Return Values: 
       - A string containing the personalized greeting, either in uppercase or as is.
     - Important Logic:
       - Validates the input name is not null or empty, throwing an IllegalArgumentException if it is.
       - Checks if the name length is even using the Service object.
       - Formats the greeting string and returns it in uppercase if the name length is even, otherwise as is.

5. Pseudo Code
```python
// Class: Client

// Method: Client(Service service)
  1. Initialize variables
     - service: Store the provided Service object for later use.

// Method: greeting(String name)
  1. Check if name is valid
     - If null or empty, throw an IllegalArgumentException
  2. Get the length of the name
  3. Delegate even-length check to the Service object
     - Call service.isEven() with the name length as parameter
  4. Format the greeting string
     - Use String.formatted() to insert the name into the greeting template
  5. Determine the output format based on the even-length result
     - If even, convert the greeting string to uppercase
     - Otherwise, keep the greeting string as is
  6. Return the formatted greeting string
```