![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realnie.


---

## Dokumentacja pliku pom.xml

**1. Podsumowanie:**

Plik `pom.xml` jest plikiem konfiguracyjnym narzędzia buildowego Maven. Definiuje strukturę projektu, zależności, proces budowania oraz inne metadane dla projektu Java o nazwie "dummy-java-project".

**2. Narzędzie Buildowe:** Maven

**3. Nazwa Skryptu/Pliku:** pom.xml

**4. Szczegółowa Dokumentacja:**

   - **Metadane Projektu:**
     -  **`<groupId>`**: `org.example` - Identyfikuje grupę lub organizację, która posiada ten projekt.
     -  **`<artifactId>`**: `dummy-java-project` - Unikalny identyfikator dla tego konkretnego projektu w ramach grupy.
     -  **`<version>`**: `1.0-SNAPSHOT` - Aktualna wersja projektu. "SNAPSHOT" wskazuje, że jest to wersja rozwojowa.

   - **Właściwości:**
     -  **`<maven.compiler.source>`**: `17` - Określa wersję języka programowania Java (Java 17) używaną do kompilacji.
     -  **`<maven.compiler.target>`**: `17` - Określa wersję bytekodu Java (Java 17), która zostanie wygenerowana przez kompilator.
     -  **`<project.build.sourceEncoding>`**: `UTF-8` - Ustawia kodowanie znaków dla plików źródłowych na UTF-8.
     -  **`<junit.jupiter.version>`**: `5.10.0` - Określa wersję JUnit Jupiter używaną do testowania.

   - **Zależności:**
     -  **mockito-core (org.mockito:mockito-core)**: Wersja 5.6.0, używana do symulacji zależności w testach (`<scope>test</scope>`).
     -  **assertj-core (org.assertj:assertj-core)**: Wersja 3.24.2, biblioteka testowa do asercji (`<scope>test</scope>`).
     -  **junit-jupiter-engine i junit-jupiter-api (org.junit.jupiter):** Wersje określone przez `${junit.jupiter.version}` używane do wykonywania testów JUnit Jupiter (`<scope>test</scope>`).
     -  **mockito-junit-jupiter (org.mockito:mockito-junit-jupiter)**: Wersja 5.6.0, integruje Mockito z JUnit Jupiter w celu testowania (`<scope>test</scope>`).

   - **Wtyczki Budowania:**
     -  **maven-surefire-plugin (org.apache.maven.plugins:maven-surefire-plugin)**: Wersja 3.0.0, odpowiedzialna za wykonywanie testów zdefiniowanych w projekcie.


**5. Wersja Języka:** Java 17

**6. Wersje Zależności:**

* **mockito-core**: 5.6.0
* **assertj-core**: 3.24.2
* **junit-jupiter-engine**: 5.10.0 (lub wersja określona w `junit.jupiter.version`)
* **junit-jupiter-api**: 5.10.0 (lub wersja określona w `junit.jupiter.version`)
* **mockito-junit-jupiter**: 5.6.0
* **maven-surefire-plugin**: 3.0.0

**7. Pseudo Kod:**


```
// Ustawienie Projektu:
  1. Zdefiniuj metadane projektu (groupId, artifactId, version).
  2. Ustaw właściwości dla wersji źródłowej i docelowej Java, kodowania znaków oraz wersji JUnit Jupiter.
  3. Opublikuj zależności:
     - Mockito core do symulacji w testach.
     - AssertJ core do asercji w testach.
     - JUnit Jupiter engine i API do wykonywania testów.
     - Integracja Mockito z JUnit Jupiter dla testowania.

// Proces Budowania:
  1. Konfiguruj wtyczkę Maven Surefire, aby wykonać testy zdefiniowane w projekcie.



```


**8. Ekwiwalenty Zależności i Wtyczek:**

* **Maven**: 
    * Gradle: blok `dependencies` do definiowania zależności, konfiguracja `testCompile` dla zależności testowych, zadanie `test` do wykonywania testów.
    * npm: plik `package.json` z sekcją `dependencies` do listy zależności projektu i sekcją `scripts` do definiowania zadań budowania (np. skrypt "test" do uruchomienia testów).

* **Maven Surefire Plugin**: 
    * Gradle: zadanie `test` domyślnie, które wykonuje testy przy użyciu skonfigurowanego frameworka testowego.
    * npm: różne frameworki testowe takie jak Jest, Mocha lub Jasmine z ich odpowiednimi poleceniami CLI do uruchamiania testów.



