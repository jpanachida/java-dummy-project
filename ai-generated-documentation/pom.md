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
        - `groupId`: Unique identifier for the project within a larger organizational structure.
        - `artifactId`: Name of the project artifact (e.g., JAR file).
        - `version`: Current version of the project.

* **Properties:**
    -  **Description:** Defines key properties used throughout the build process.
    -  **Parameters:** 
        - `maven.compiler.source`: Specifies the source code Java version (17 in this case).
        - `maven.compiler.target`: Specifies the target bytecode Java version (17).
        - `project.build.sourceEncoding`: Sets the character encoding for source files (UTF-8).
        - `junit.jupiter.version`: Defines the version of JUnit Jupiter used for testing.

* **Dependencies:**
    -  **Description:** Lists external libraries required by the project, categorized as "test" dependencies for testing purposes.
    -  **Parameters:** 
        - `groupId`, `artifactId`, `version`: Identify each dependency library.
        - `scope`: Specifies the scope of the dependency (e.g., "test" means it's only used during testing).

* **Plugins:**
    -  **Description:** Defines plugins that extend Maven's functionality.
    -  **Parameters:** 
        - `groupId`, `artifactId`, `version`: Identify each plugin.
    -  **Important Logic:** The `maven-surefire-plugin` is used to execute tests defined in the project.

* **Edge Cases and Error Handling:** Maven's dependency resolution mechanism handles most edge cases automatically, ensuring that compatible versions of libraries are used. If a conflict arises, Maven will typically report an error message indicating the issue.


**5. Language Version:** Java 17 (specified by `maven.compiler.source` and `maven.compiler.target`)

**6. Dependency Versions:**
    - Mockito: 5.6.0
    - AssertJ: 3.24.2
    - JUnit Jupiter Engine: 5.10.0
    - JUnit Jupiter API: 5.10.0
    - Mockito JUnit Jupiter: 5.6.0

**7. Pseudo Code:**



```
// Project Setup (pom.xml)
1. Define project information: groupId, artifactId, version.
2. Set properties: source and target Java versions, character encoding, JUnit Jupiter version.
3. Declare dependencies:
    - Mockito for mocking objects in tests.
    - AssertJ for assertions in tests.
    - JUnit Jupiter Engine and API for running tests.
    - Mockito JUnit Jupiter adapter for using Mockito with JUnit Jupiter.
4. Configure plugins:
    - Include the Maven Surefire Plugin to execute tests defined in the project.

// Build Process (Triggered by Maven)
1. Resolve dependencies based on declared versions.
2. Compile source code using the specified Java version.
3. Execute tests using the Maven Surefire Plugin, leveraging JUnit Jupiter and Mockito for testing.



```


**8. Dependencies and Plugins Equivalents:**

* **Maven:** 
    -  Gradle: Similar functionality achieved through build scripts and dependency declarations.
    - npm (Node.js): Package managers like npm handle dependencies using `package.json` files.

* **Plugins:**
    - Gradle: Equivalent plugins exist for testing, code generation, etc., often integrated directly into the build script.
    - npm: Scripts defined in `package.json` can achieve similar functionality to Maven plugins.



