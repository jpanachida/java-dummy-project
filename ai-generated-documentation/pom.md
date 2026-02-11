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
     - Description: Defines basic information about the project.
     - Parameters:
       - `groupId`: Unique identifier for the project's group (org.example).
       - `artifactId`: Unique identifier for the project within its group (dummy-java-project).
       - `version`: Current version of the project (1.0-SNAPSHOT).

   - **Properties:**
     - Description: Sets various configuration values used throughout the build process.
     - Parameters:
       - `maven.compiler.source`: Java source code compatibility level (17).
       - `maven.compiler.target`: Java bytecode target version (17).
       - `project.build.sourceEncoding`: Source code encoding (UTF-8).
       - `junit.jupiter.version`: Version of JUnit Jupiter testing framework (5.10.0).

   - **Dependencies:**
     - Description: Lists external libraries required by the project, including test dependencies.
     - Parameters:
       - `groupId`, `artifactId`, `version`, `scope`: Define each dependency's information and its usage scope (compile, test, etc.).
     - Important Logic: 
       - Includes dependencies for mocking (`mockito-core`), assertions (`assertj-core`), JUnit Jupiter engine and API (`junit-jupiter-engine`, `junit-jupiter-api`), and integration with Mockito for JUnit Jupiter tests (`mockito-junit-jupiter`).

   - **Build:**
     - Description: Configures build plugins used by Maven.
     - Parameters:
       - `groupId`, `artifactId`, `version`: Define each plugin's information.
     - Important Logic: 
       - Includes the `maven-surefire-plugin` for running tests.

**5. Language Version:** Java 17 (specified by `maven.compiler.source` and `maven.compiler.target`)

**6. Dependency Versions:**

   - Mockito Core: 5.6.0
   - AssertJ Core: 3.24.2
   - JUnit Jupiter Engine: 5.10.0
   - JUnit Jupiter API: 5.10.0
   - Mockito JUnit Jupiter: 5.6.0

**7. Pseudo Code:**

```
// Project Setup
1. Define project metadata (groupId, artifactId, version).
2. Set properties for compiler source and target versions, encoding, and JUnit Jupiter version.

// Dependency Management
3. Add dependencies for testing libraries:
   - Mockito Core for mocking
   - AssertJ Core for assertions
   - JUnit Jupiter Engine and API for test execution
   - Mockito integration with JUnit Jupiter
4. Specify the scope of each dependency (test).

// Build Configuration
5. Include the Maven Surefire Plugin for running tests.


```



**8. Dependencies and Plugins Equivalents:**

* **Maven:** 
    -  `maven-surefire-plugin`: Gradle equivalent is `javaTest` task, npm doesn't have a direct equivalent as it focuses on JavaScript projects.

