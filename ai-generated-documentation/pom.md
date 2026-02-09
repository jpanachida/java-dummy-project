![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
The `pom.xml` is a Maven Project Object Model (POM) that defines a very small Java project named **dummy‑java‑project**.  
Its purpose is to compile Java 17 source code, run unit tests written with JUnit 5, Mockito, and AssertJ, and package the result (though no packaging section is defined, the default `jar` goal is used). The POM contains only the essentials: project coordinates, compiler settings, test‑only dependencies, and the Surefire plugin that executes the tests during the build lifecycle.

---

**2. Build Tool**  
- **Maven** (Apache Maven 3.x)

---

**3. Script/File Name**  
- `pom.xml`

---

**4. Detailed Documentation**

| Section | Purpose | Key Elements | Important Logic |
|---------|---------|--------------|-----------------|
| **Project Coordinates** | Identify the artifact in a Maven repository. | `<groupId>org.example</groupId>`<br>`<artifactId>dummy-java-project</artifactId>`<br>`<version>1.0‑SNAPSHOT</version>` | None – simply declares the artifact’s GAV. |
| **Properties** | Centralize configuration values. | `<maven.compiler.source>17</maven.compiler.source>`<br>`<maven.compiler.target>17</maven.compiler.target>`<br>`<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>`<br>`<junit.jupiter.version>5.10.0</junit.jupiter.version>` | The compiler properties tell Maven to compile with Java 17 and to use UTF‑8 source encoding. The JUnit version property is reused in the dependency section to avoid duplication. |
| **Dependencies** | Declare libraries needed for compilation and testing. | *Mockito Core* (test scope)<br>*AssertJ Core* (test scope)<br>*JUnit Jupiter Engine* (test scope, uses `${junit.jupiter.version}`)<br>*JUnit Jupiter API* (test scope, same version)<br>*Mockito JUnit Jupiter* (test scope) | All dependencies are marked `scope="test"`, meaning they are only added to the test classpath. No runtime or compile‑time dependencies are declared. |
| **Build → Plugins** | Configure build‑time plugins. | *maven‑surefire‑plugin* (version 3.0.0) | The Surefire plugin runs the unit tests during the `test` phase. No additional configuration is provided, so the plugin uses its defaults (e.g., `**/Test*.java`, `**/*Test.java`, `**/*IT.java`). |
| **Error Handling / Edge Cases** | Maven’s built‑in mechanisms. | *Missing dependency* → build fails with “Could not find artifact …”<br>*Compilation error* → build fails with compiler error messages.<br>*Test failure* → build fails with “There are test failures.” | The POM itself contains no custom error‑handling logic; it relies on Maven’s default behaviour. |

---

**5. Language Version**  
- **Java 17** (both source and target)

---

**6. Dependency Versions**  

| Dependency | Version | Scope |
|------------|---------|-------|
| `org.mockito:mockito-core` | 5.6.0 | test |
| `org.assertj:assertj-core` | 3.24.2 | test |
| `org.junit.jupiter:junit-jupiter-engine` | 5.10.0 | test |
| `org.junit.jupiter:junit-jupiter-api` | 5.10.0 | test |
| `org.mockito:mockito-junit-jupiter` | 5.6.0 | test |
| `org.apache.maven.plugins:maven-surefire-plugin` | 3.0.0 | (build plugin) |

---

**7. Pseudo Code – Build Process**

```
START BUILD

1. Read pom.xml
   1.1 Extract project coordinates (groupId, artifactId, version)
   1.2 Read properties:
        - compiler source = 17
        - compiler target = 17
        - sourceEncoding = UTF-8
        - junit.jupiter.version = 5.10.0
   1.3 Resolve dependencies:
        For each <dependency>:
            - Resolve groupId:artifactId:version
            - If scope == "test", add to test classpath
   1.4 Resolve plugins:
        - maven-surefire-plugin 3.0.0

2. Compile Phase
   2.1 Compile all Java sources in src/main/java
        - Use Java 17 compiler
        - Use UTF-8 encoding
   2.2 If any compilation error:
        - Abort build, report errors

3. Test Phase
   3.1 Compile all Java sources in src/test/java
        - Use same compiler settings
   3.2 Assemble test classpath:
        - Include test dependencies resolved earlier
   3.3 Execute Surefire plugin:
        - Discover test classes matching default patterns
        - Run each test
   3.4 If any test fails:
        - Mark build as failed, report failures

4. Package Phase (default)
   4.1 Create JAR from compiled main classes
   4.2 Include resources from src/main/resources
   4.3 (No test classes are packaged)

5. End Build
   5.1 If all phases succeeded:
        - Build successful
   5.2 Else:
        - Build failed (report cause)

END BUILD
```

**Edge Cases & Error Handling**  
- **Missing dependency** → Maven fails during the *dependency resolution* step with a clear message.  
- **Compilation error** → Build stops at the *compile* phase; error messages include file, line, and description.  
- **Test failure** → Build stops at the *test* phase; Surefire reports the failing test methods and stack traces.  
- **Plugin resolution failure** → Build fails before any phase runs, indicating the plugin cannot be downloaded.

---

**8. Dependencies & Plugins – Equivalent in Other Build Tools**

| Maven Artifact | Gradle Equivalent (Groovy DSL) | Gradle Equivalent (Kotlin DSL) | npm / Node.js (not applicable) |
|----------------|--------------------------------|--------------------------------|--------------------------------|
| `org.mockito:mockito-core` | `testImplementation 'org.mockito:mockito-core:5.6.0'` | `testImplementation("org.mockito:mockito-core:5.6.0")` | – |
| `org.assertj:assertj-core` | `testImplementation 'org.assertj:assertj-core:3.24.2'` | `testImplementation("org.assertj:assertj-core:3.24.2")` | – |
| `org.junit.jupiter:junit-jupiter-engine` | `testImplementation 'org.junit.jupiter:junit-jupiter-engine:5.10.0'` | `testImplementation("org.junit.jupiter:junit-jupiter-engine:5.10.0")` | – |
| `org.junit.jupiter:junit-jupiter-api` | `testImplementation 'org.junit.jupiter:junit-jupiter-api:5.10.0'` | `testImplementation("org.junit.jupiter:junit-jupiter-api:5.10.0")` | – |
| `org.mockito:mockito-junit-jupiter` | `testImplementation 'org.mockito:mockito-junit-jupiter:5.6.0'` | `testImplementation("org.mockito:mockito-junit-jupiter:5.6.0")` | – |
| `org.apache.maven.plugins:maven-surefire-plugin` | `test` task (Gradle’s built‑in test runner) – no explicit plugin needed | `tasks.test` (Gradle’s built‑in test task) | – |

**Notes on Gradle Equivalents**  
- Gradle automatically compiles Java 17 sources if the `sourceCompatibility` and `targetCompatibility` are set to `JavaVersion.VERSION_17`.  
- The `test` task in Gradle uses JUnit Platform by default, so adding the JUnit Jupiter engine and API dependencies is sufficient to run the tests.  
- No explicit plugin configuration is required unless you need custom test patterns or reporting.

---

**Assumptions & Dependencies**  
- **Maven 3.6+** (required for the `maven-surefire-plugin` 3.0.0).  
- **Java 17 JDK** installed and available on the `PATH`.  
- Internet connectivity to download dependencies from Maven Central.  
- No custom profiles or environment‑specific settings are used; the build is deterministic.