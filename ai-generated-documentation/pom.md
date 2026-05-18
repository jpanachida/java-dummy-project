![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## pom.xml Documentation

**1. Overview:**

This `pom.xml` file is a configuration file for the Maven build tool, defining the structure and dependencies of a Java project named "dummy-java-project". It specifies the project's group ID, artifact ID, version, source and target Java versions, properties, dependencies (including testing libraries), and plugins used for building and testing the project.

**2. Build Tool:** Maven

**3. Script/File Name:** pom.xml

**4. Detailed Documentation:**

* **Project Information:**
    -  **Description:** Defines basic information about the project, including its group ID (`org.example`), artifact ID (`dummy-java-project`), and version (`1.0-SNAPSHOT`).
    -  **Parameters:** 
        - `groupId`: Unique identifier for the project's organization.
        - `artifactId`: Unique identifier for the project within its organization.
        - `version`: Current version of the project.

* **Properties:**
    -  **Description:** Sets various properties used throughout the build process.
    -  **Parameters:** 
        - `maven.compiler.source`: Specifies the source code Java version (17 in this case).
        - `maven.compiler.target`: Specifies the target bytecode Java version (17 in this case).
        - `project.build.sourceEncoding`: Sets the character encoding for source files (UTF-8).
        - `junit.jupiter.version`: Defines the version of JUnit Jupiter used for testing (5.10.0).

* **Dependencies:**
    -  **Description:** Lists external libraries required by the project, including their group ID, artifact ID, version, and scope.
    -  **Parameters:** 
        - `groupId`: Unique identifier for the library's provider.
        - `artifactId`: Unique identifier for the library within its provider.
        - `version`: Version of the library to be used.
        - `scope`: Defines the dependency's visibility and usage (e.g., `test` for testing dependencies).

* **Plugins:**
    -  **Description:** Configures plugins that extend Maven's functionality, such as building, testing, or packaging.
    -  **Parameters:** 
        - `groupId`: Unique identifier for the plugin provider.
        - `artifactId`: Unique identifier for the plugin within its provider.
        - `version`: Version of the plugin to be used.

* **Maven Surefire Plugin:**
    -  **Description:** Executes tests defined in the project using JUnit Jupiter.
    -  **Parameters:** 
        - `groupId`, `artifactId`, `version`: Defined as above for the plugin configuration.


**5. Language Version:** Java 17

**6. Dependency Versions:**

* **mockito-core:** 5.6.0
* **assertj-core:** 3.24.2
* **junit-jupiter-engine:** 5.10.0
* **junit-jupiter-api:** 5.10.0
* **mockito-junit-jupiter:** 5.6.0
* **maven-surefire-plugin:** 3.0.0

**7. Pseudo Code:**


```
// Project Setup:
  1. Define project information (groupId, artifactId, version).
  2. Set properties for source and target Java versions, encoding, and JUnit Jupiter version.
  3. Declare dependencies:
     - Mockito core for mocking objects in tests.
     - AssertJ for assertions in tests.
     - JUnit Jupiter engine and API for running tests.
     - Mockito JUnit Jupiter adapter for using Mockito with JUnit Jupiter.

// Build Configuration:
  1. Configure the Maven Surefire plugin to execute tests defined within the project.



```


**8. Dependencies and Plugins Equivalents:**

* **Maven:** 
    - Gradle equivalent: `dependencies` block in a `build.gradle` file, similar structure for defining dependencies.
    - npm equivalent: `package.json` file with a `dependencies` section listing required packages.
* **Maven Surefire Plugin:**
    - Gradle equivalent: `test` task configured to run tests using JUnit or other testing frameworks.
    - npm equivalent: Scripts in `package.json` for running test commands (e.g., "npm test").



