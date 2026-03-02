![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## pom.xml Documentation

**1. Overview:**

This `pom.xml` file is a configuration file for the Maven build tool, defining how to build and manage a Java project named "dummy-java-project". It specifies project metadata (group ID, artifact ID, version), dependencies on other libraries (including testing frameworks), compiler settings, and plugins for tasks like running tests.

**2. Build Tool:** Maven

**3. Script/File Name:** pom.xml

**4. Detailed Documentation:**

   - **Project Metadata:**
     - **Description:** Defines basic information about the project.
     - **Parameters:**
       - `groupId`: Unique identifier for the project's group (org.example).
       - `artifactId`: Unique identifier for the project within its group (dummy-java-project).
       - `version`: Current version of the project (1.0-SNAPSHOT).

   - **Properties:**
     - **Description:** Sets default values used throughout the POM file.
     - **Parameters:**
       - `maven.compiler.source`: Java source code version (17).
       - `maven.compiler.target`: Java target bytecode version (17).
       - `project.build.sourceEncoding`: Source code encoding (UTF-8).
       - `junit.jupiter.version`: Version of JUnit Jupiter testing framework (5.10.0).

   - **Dependencies:**
     - **Description:** Lists external libraries required by the project.
     - **Parameters:**
       - `groupId`, `artifactId`, `version`: Identifiers for each dependency.
       - `scope`: Specifies the dependency's usage (test for dependencies used only in tests).

   - **Plugins:**
     - **Description:** Defines tools to automate build tasks.
     - **Parameters:**
       - `groupId`, `artifactId`, `version`: Identifiers for each plugin.


**5. Language Version:** Java 17

**6. Dependency Versions:**

* Mockito: 5.6.0
* AssertJ: 3.24.2
* JUnit Jupiter Engine: 5.10.0
* JUnit Jupiter API: 5.10.0
* Mockito JUnit Jupiter: 5.6.0


**7. Pseudo Code:**

```
// Project Setup
  1. Define project metadata (groupId, artifactId, version).
  2. Set default values for compiler settings and encoding.
  3. Specify the version of JUnit Jupiter framework.

// Dependency Management
  1. Add dependencies on Mockito, AssertJ, and JUnit Jupiter components.
  2. Mark test dependencies with "test" scope.

// Build Configuration
  1. Include Maven Surefire plugin for running tests.


```



**8. Dependencies and Plugins Equivalents:**

* **Maven:** 
    - Gradle equivalent: `buildscript { repositories { mavenCentral() } dependencies { ... }}` followed by `dependencies { ... }` in the project section.
    - npm equivalent: Not applicable, as Maven is a Java build tool.



