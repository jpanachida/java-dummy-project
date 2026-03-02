![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realnie.


---
## Dokumentacja pliku pom.xml

**1. Podsumowanie:**

Plik `pom.xml` jest plikiem konfiguracyjnym narzędzia build Maven, definiującym sposób budowania i zarządzania projektem Java o nazwie "dummy-java-project". Określa metadane projektu (grupa ID, identyfikator artefaktu, wersja), zależności od innych bibliotek (w tym frameworków testowych), ustawienia kompilatora oraz wtyczki do zadań takich jak uruchamianie testów.

**2. Narzędzie Build:** Maven

**3. Nazwa skryptu/pliku:** pom.xml

**4. Dokumentacja szczegółowa:**

   - **Metadane projektu:**
     - **Opis:** Definiuje podstawowe informacje o projekcie.
     - **Parametry:**
       - `groupId`: Unikalny identyfikator grupy projektu (org.example).
       - `artifactId`: Unikalny identyfikator projektu w jego grupie (dummy-java-project).
       - `version`: Obecna wersja projektu (1.0-SNAPSHOT).

   - **Właściwości:**
     - **Opis:** Ustawia wartości domyślne używane w całym pliku POM.
     - **Parametry:**
       - `maven.compiler.source`: Wersja kodu źródłowego Java (17).
       - `maven.compiler.target`: Wersja bajtów kodowych docelowa Java (17).
       - `project.build.sourceEncoding`: Kodowanie kodu źródłowego (UTF-8).
       - `junit.jupiter.version`: Wersja frameworka testowego JUnit Jupiter (5.10.0).

   - **Zależności:**
     - **Opis:** Wylicza zewnętrzne biblioteki wymagane przez projekt.
     - **Parametry:**
       - `groupId`, `artifactId`, `version`: Identyfikatory dla każdej zależności.
       - `scope`: Określa zastosowanie zależności (test dla zależności używanych tylko w testach).

   - **Wtyczki:**
     - **Opis:** Definiuje narzędzia do automatyzacji zadań build.
     - **Parametry:**
       - `groupId`, `artifactId`, `version`: Identyfikatory dla każdej wtyczki.


**5. Wersja języka:** Java 17

**6. Wersje zależności:**

* Mockito: 5.6.0
* AssertJ: 3.24.2
* JUnit Jupiter Engine: 5.10.0
* JUnit Jupiter API: 5.10.0
* Mockito JUnit Jupiter: 5.6.0


**7. Kod pseudo:**

```
// Przygotowanie projektu
  1. Zdefiniuj metadane projektu (groupId, artifactId, version).
  2. Ustaw wartości domyślne dla ustawień kompilatora i kodowania.
  3. Określ wersję frameworka testowego JUnit Jupiter.

// Zarządzanie zależnościami
  1. Dodaj zależności od bibliotek Mockito, AssertJ oraz komponentów JUnit Jupiter.
  2. Oznacz zależności testowe jako "test" scope.

// Konfiguracja build
  1. Włącz wtyczkę Maven Surefire do uruchamiania testów.


```



**8. Ekwiwalenty zależności i wtyczek:**

* **Maven:** 
    - Gradle equivalent: `buildscript { repositories { mavenCentral() } dependencies { ... }}` followed by `dependencies { ... }` in the project section.
    - npm equivalent: Nie dotyczy, ponieważ Maven jest narzędziem build dla Java.



