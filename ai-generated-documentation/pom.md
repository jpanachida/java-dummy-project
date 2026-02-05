![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
The `pom.xml` is a Maven Project Object Model (POM) that defines a minimal Java project named **dummy‑java‑project**.  
It configures:

* Java 17 as the source and target language level.  
* UTF‑8 source encoding.  
* Test‑only dependencies for unit‑testing (JUnit 5, Mockito, AssertJ).  
* The Maven Surefire plugin to run the tests during the *test* phase.  

When executed with `mvn clean install`, Maven will:

1. Clean the target directory.  
2. Compile the Java sources.  
3. Run the unit tests.  
4. Package the compiled classes into a JAR (though no packaging section is explicitly defined, the default `jar` goal is used).  

---

**2. Build Tool**  
**Apache Maven** (POM 4.0.0)

---

**3. Script / File Name**  
`pom.xml`

---

**4. Detailed Documentation**

| Section | Purpose | Key Elements | Important Logic |
|---------|---------|--------------|-----------------|
| **Project Coordinates** | Identifies the artifact in a Maven repository. | `<groupId>org.example</groupId>`<br>`<artifactId>dummy-java-project</artifactId>`<br>`<version>1.0‑SNAPSHOT</version>` | None – simple metadata. |
| **Properties** | Centralised configuration values used throughout the POM. | `<maven.compiler.source>17</maven.compiler.source>`<br>`<maven.compiler.target>17</maven.compiler.target>`<br>`<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>`<br>`<junit.jupiter.version>5.10.0</junit.jupiter.version>` | The compiler properties tell the `maven‑compiler‑plugin` (implicitly used by Maven) to compile with Java 17. The JUnit version property is referenced later to keep the test dependencies in sync. |
| **Dependencies** | Declares external libraries required for compilation or testing. | *Mockito Core* (test scope)<br>*AssertJ Core* (test scope)<br>*JUnit 5 Engine* (test scope)<br>*JUnit 5 API* (test scope)<br>*Mockito JUnit 5* (test scope) | All dependencies are scoped `test`, meaning they are **not** included in the final JAR. The `${junit.jupiter.version}` property is used to avoid duplication of the version string. |
| **Build → Plugins** | Configures Maven plugins that extend the build lifecycle. | *maven‑surefire‑plugin* (version 3.0.0) | The Surefire plugin runs the unit tests during the *test* phase. No additional configuration is provided, so the plugin uses its defaults (e.g., `**/*Test.java`, `**/*IT.java`). |
| **Implicit Elements** | Maven automatically adds the `maven‑compiler‑plugin` and the default `jar` packaging goal. | None explicitly declared | The compiler plugin uses the properties defined above. The default `jar` goal packages compiled classes into `target/dummy-java-project-1.0‑SNAPSHOT.jar`. |

---

**5. Language Version**  
*Java 17* (source and target)

---

**6. Dependency Versions**  

| Dependency | Version |
|------------|---------|
| Mockito Core | 5.6.0 |
| AssertJ Core | 3.24.2 |
| JUnit 5 Engine | 5.10.0 |
| JUnit 5 API | 5.10.0 |
| Mockito JUnit 5 | 5.6.0 |
| Maven Surefire Plugin | 3.0.0 |

---

**7. Pseudo Code**

```
START Maven Build (mvn clean install)

1. CLEAN
   - Delete the 'target' directory if it exists.

2. RESOLVE DEPENDENCIES
   - For each <dependency> in <dependencies>:
       * If scope == 'test', download to test classpath.
       * Else, download to compile classpath.

3. COMPILE
   - Use maven‑compiler‑plugin with:
       * source = 17
       * target = 17
       * encoding = UTF-8
   - Compile all Java sources under src/main/java.
   - Compile test sources under src/test/java (only needed for test phase).

4. TEST
   - Invoke maven‑surefire‑plugin (default configuration):
       * Discover test classes matching patterns:
           **/*Test.java
           **/*IT.java
       * Run each test class with JUnit 5 engine.
       * Collect test results.
   - If any test fails, mark build as FAILED and stop.

5. PACKAGE
   - Create a JAR file:
       * Name: ${artifactId}-${version}.jar
       * Location: target/
       * Contents: compiled classes from src/main/java
   - (No resources or manifest are added because none are specified.)

6. INSTALL
   - Copy the JAR (and any other artifacts) to the local Maven repository (~/.m2/repository/...).

END Build
```

**Edge Cases & Error Handling**

* **Missing Dependencies** – Maven will fail the *RESOLVE DEPENDENCIES* step with a clear error message if any artifact cannot be found.  
* **Compilation Errors** – The *COMPILE* step fails with a list of errors; the build stops before testing.  
* **Test Failures** – The *TEST* step fails the build; Maven reports the number of failed tests.  
* **No Test Classes** – If no test classes match the default pattern, Surefire reports “No tests to run” and the build continues.  

---

**8. Dependencies and Plugins Equivalents**

| Maven | Gradle (Groovy DSL) | Gradle (Kotlin DSL) | sbt | npm (Java‑related) |
|-------|---------------------|---------------------|-----|--------------------|
| **Mockito Core** | `testImplementation 'org.mockito:mockito-core:5.6.0'` | `testImplementation("org.mockito:mockito-core:5.6.0")` | `libraryDependencies += "org.mockito" % "mockito-core" % "5.6.0" % Test` | Not applicable |
| **AssertJ Core** | `testImplementation 'org.assertj:assertj-core:3.24.2'` | `testImplementation("org.assertj:assertj-core:3.24.2")` | `libraryDependencies += "org.assertj" % "assertj-core" % "3.24.2" % Test` | Not applicable |
| **JUnit 5 Engine / API** | `testImplementation 'org.junit.jupiter:junit-jupiter:5.10.0'` | `testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")` | `libraryDependencies += "org.junit.jupiter" % "junit-jupiter" % "5.10.0" % Test` | Not applicable |
| **Mockito JUnit 5** | `testImplementation 'org.mockito:mockito-junit-jupiter:5.6.0'` | `testImplementation("org.mockito:mockito-junit-jupiter:5.6.0")` | `libraryDependencies += "org.mockito" % "mockito-junit-jupiter" % "5.6.0" % Test` | Not applicable |
| **Maven Surefire Plugin** | Gradle’s built‑in `test` task (uses JUnit Platform by default). | Same as above. | sbt’s `test` task (uses JUnit 5 via `sbt-jupiter`). | Not applicable |

**Notes**

* Gradle automatically configures the Java compiler to use the Java version specified in `sourceCompatibility` / `targetCompatibility`.  
* The `test` task in Gradle and sbt runs JUnit 5 tests without needing an explicit plugin.  
* If you need to customize test discovery patterns, Gradle’s `test` task can be configured with `include` / `exclude` filters.  
* For sbt, the `sbt-jupiter` plugin is required to run JUnit 5 tests.  

---