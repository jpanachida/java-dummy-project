![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
`pom.xml` to Maven Project Object Model (POM), definiujący minimalny projekt Java o nazwie **dummy‑java‑project**.  
Konfiguruje:

* Java 17 jako poziom języka źródłowego i docelowego.  
* Kodowanie źródeł UTF‑8.  
* Tylko testowe zależności do testów jednostkowych (JUnit 5, Mockito, AssertJ).  
* Maven Surefire plugin do uruchamiania testów w fazie *test*.  

Po uruchomieniu `mvn clean install`, Maven wykona:

1. Czyszczenie katalogu `target`.  
2. Kompilację źródeł Java.  
3. Uruchomienie testów jednostkowych.  
4. Pakowanie skompilowanych klas do JAR (choć sekcja pakowania nie jest jawnie zdefiniowana, domyślny cel `jar` jest używany).  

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
| **Project Coordinates** | Identyfikuje artefakt w repozytorium Maven. | `<groupId>org.example</groupId>`<br>`<artifactId>dummy-java-project</artifactId>`<br>`<version>1.0‑SNAPSHOT</version>` | Brak – proste metadane. |
| **Properties** | Centralizowane wartości konfiguracyjne używane w całym POM. | `<maven.compiler.source>17</maven.compiler.source>`<br>`<maven.compiler.target>17</maven.compiler.target>`<br>`<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>`<br>`<junit.jupiter.version>5.10.0</junit.jupiter.version>` | Właściwości kompilatora informują `maven‑compiler‑plugin` (używany implikatywnie przez Maven) o kompilacji z Java 17. Właściwość wersji JUnit jest później odwoływana, aby utrzymać zależności testowe w synchronizacji. |
| **Dependencies** | Deklaruje zewnętrzne biblioteki wymagane do kompilacji lub testów. | *Mockito Core* (test scope)<br>*AssertJ Core* (test scope)<br>*JUnit 5 Engine* (test scope)<br>*JUnit 5 API* (test scope)<br>*Mockito JUnit 5* (test scope) | Wszystkie zależności mają zakres `test`, co oznacza, że **nie** są włączane do finalnego JAR. `${junit.jupiter.version}` jest używany, aby uniknąć duplikacji wersji. |
| **Build → Plugins** | Konfiguruje wtyczki Maven, które rozszerzają cykl życia budowania. | *maven‑surefire‑plugin* (version 3.0.0) | Wtyczka Surefire uruchamia testy jednostkowe w fazie *test*. Brak dodatkowej konfiguracji, więc wtyczka korzysta z domyślnych ustawień (np. `**/*Test.java`, `**/*IT.java`). |
| **Implicit Elements** | Maven automatycznie dodaje `maven‑compiler‑plugin` oraz domyślny cel `jar` pakowania. | Brak jawnie zadeklarowanych | Wtyczka kompilatora używa wcześniej zdefiniowanych właściwości. Domyślny cel `jar` pakuje skompilowane klasy do `target/dummy-java-project-1.0‑SNAPSHOT.jar`. |

---

**5. Language Version**  
*Java 17* (źródłowy i docelowy)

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

* **Missing Dependencies** – Maven zakończy krok *RESOLVE DEPENDENCIES* z wyraźnym komunikatem, jeśli jakikolwiek artefakt nie zostanie znaleziony.  
* **Compilation Errors** – Krok *COMPILE* zakończy się błędem z listą błędów; budowa zostanie przerwana przed testami.  
* **Test Failures** – Krok *TEST* zakończy budowę; Maven raportuje liczbę niepowodzeń testów.  
* **No Test Classes** – Jeśli żadne klasy testowe nie pasują do domyślnego wzorca, Surefire zgłasza „No tests to run” i budowa kontynuuje.  

---

**8. Dependencies and Plugins Equivalents**

| Maven | Gradle (Groovy DSL) | Gradle (Kotlin DSL) | sbt | npm (Java‑related) |
|-------|---------------------|---------------------|-----|--------------------|
| **Mockito Core** | `testImplementation 'org.mockito:mockito-core:5.6.0'` | `testImplementation("org.mockito:mockito-core:5.6.0")` | `libraryDependencies += "org.mockito" % "mockito-core" % "5.6.0" % Test` | Nie dotyczy |
| **AssertJ Core** | `testImplementation 'org.assertj:assertj-core:3.24.2'` | `testImplementation("org.assertj:assertj-core:3.24.2")` | `libraryDependencies += "org.assertj" % "assertj-core" % "3.24.2" % Test` | Nie dotyczy |
| **JUnit 5 Engine / API** | `testImplementation 'org.junit.jupiter:junit-jupiter:5.10.0'` | `testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")` | `libraryDependencies += "org.junit.jupiter" % "junit-jupiter" % "5.10.0" % Test` | Nie dotyczy |
| **Mockito JUnit 5** | `testImplementation 'org.mockito:mockito-junit-jupiter:5.6.0'` | `testImplementation("org.mockito:mockito-junit-jupiter:5.6.0")` | `libraryDependencies += "org.mockito" % "mockito-junit-jupiter" % "5.6.0" % Test` | Nie dotyczy |
| **Maven Surefire Plugin** | Gradle’s built‑in `test` task (uses JUnit Platform by default). | Ten sam. | sbt’s `test` task (uses JUnit 5 via `sbt-jupiter`). | Nie dotyczy |

**Uwagi**

* Gradle automatycznie konfiguruje kompilator Java do użycia wersji określonej w `sourceCompatibility` / `targetCompatibility`.  
* Zadanie `test` w Gradle i sbt uruchamia testy JUnit 5 bez potrzeby explicite wtyczki.  
* Jeśli potrzebujesz dostosować wzorce wykrywania testów, w Gradle możesz skonfigurować `include` / `exclude` w zadaniu `test`.  
* W sbt wymagany jest wtyczka `sbt-jupiter` do uruchamiania testów JUnit 5.