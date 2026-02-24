![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Dokumentacja ogólna dla pliku `pom.xml` projektu "dummy-java-project"

Niniejszy skrypt budowania jest plikiem `pom.xml` Mavena dla projektu Java o nazwie "dummy-java-project" z grupy "org.example". Skrypt konfiguruje zależności projektu, ustawienia kompilatora oraz frameworki testowe. Dodatkowo, skonfigurowano wtyczkę Maven Surefire do uruchamiania testów jednostkowych.

## Spis treści
- [Przegląd](#przeglad)
- [Narzędzie budowania](#narzdzie-budowania)
- [Nazwa skryptu/pliku](#nazwa-skryptu-pliku)
- [Szczegółowa dokumentacja](#szczegouwa-dokumentacja)
  - [Sekcja 1: Konfiguracja projektu](#sekcja-1-konfiguracja-projektu)
  - [Sekcja 2: Konfiguracja właściwości](#sekcja-2-konfiguracja-waciwoci)
  - [Sekcja 3: Konfiguracja zależności](#sekcja-3-konfiguracja-zaleznosci)
  - [Sekcja 4: Konfiguracja budowania](#sekcja-4-konfiguracja-budowania)
- [Wersja języka](#wersja-jzyka)
- [Wersje zależności](#wersje-zaleznosci)
- [Pseudokod](#pseudokod)
- [Odpowiedniki zależności i wtyczek](#odpowiedniki-zaleznoci-i-wtyczek)

---

### 1. Przegląd
Plik `pom.xml` konfiguruje projekt Java "dummy-java-project" z grupy "org.example". Ustawia zależności, opcje kompilatora oraz frameworki testowe, a także konfiguruje wtyczkę Maven Surefire do uruchamiania testów jednostkowych.

### 2. Narzędzie budowania
Maven (Apache Maven)

### 3. Nazwa skryptu/pliku
`pom.xml`

### 4. Szczegółowa dokumentacja

#### Sekcja 1: Konfiguracja projektu
- **Opis:** Definiuje podstawowe informacje o projekcie, takie jak identyfikator grupy, identyfikator artefaktu i wersję.
- **Parametry:**
  - `groupId`: Unikalny identyfikator organizacji lub projektu (`org.example`).
  - `artifactId`: Nazwa projektu (`dummy-java-project`).
  - `version`: Wersja projektu (`1.0-SNAPSHOT`).

#### Sekcja 2: Konfiguracja właściwości
- **Opis:** Ustawia różne właściwości dla procesu budowania, w tym opcje kompilatora i wersje frameworków testowych.
- **Parametry:**
  - `maven.compiler.source` i `maven.compiler.target`: Docelowa wersja Javy dla kompilacji (`17`).
  - `project.build.sourceEncoding`: Kodowanie źródła projektu (`UTF-8`).
  - `junit.jupiter.version`: Wersja JUnit Jupiter do użycia (`5.10.0`).

#### Sekcja 3: Konfiguracja zależności
- **Opis:** Listuje zależności wymagane przez projekt, w tym Mockito, AssertJ i JUnit Jupiter.
- **Parametry:**
  - `groupId`: Unikalny identyfikator organizacji lub projektu dla zależności.
  - `artifactId`: Nazwa zależności.
  - `version`: Wersja zależności.
  - `scope`: Zakres zależności (np. test).
- **Ważna logika:** Skrypt wykorzystuje system zarządzania zależnościami Maven do zapewnienia poprawnych wersji zależności.

#### Sekcja 4: Konfiguracja budowania
- **Opis:** Konfiguruje proces budowania, w tym wtyczkę Maven Surefire do uruchamiania testów jednostkowych.
- **Parametry:**
  - `groupId`: Unikalny identyfikator organizacji lub projektu dla wtyczki.
  - `artifactId`: Nazwa wtyczki.
  - `version`: Wersja wtyczki.

### 5. Wersja języka
Java 17 (określona przez `maven.compiler.source` i `maven.compiler.target`)

### 6. Wersje zależności
- Mockito: 5.6.0
- AssertJ: 3.24.2
- JUnit Jupiter: 5.10.0

### 7. Pseudokod
```plaintext
/* Skrypt budowania Maven */
/* pom.xml */

1. Zdefiniuj informacje o projekcie:
   - groupId: org.example
   - artifactId: dummy-java-project
   - version: 1.0-SNAPSHOT

2. Ustaw właściwości projektu:
   - maven.compiler.source: 17
   - maven.compiler.target: 17
   - project.build.sourceEncoding: UTF-8
   - junit.jupiter.version: 5.10.0

3. Skonfiguruj zależności:
   a. Mockito:
      - groupId: org.mockito
      - artifactId: mockito-core
      - version: 5.6.0
      - scope: test
   
   b. AssertJ:
      - groupId: org.assertj
      - artifactId: assertj-core
      - version: 3.24.2
      - scope: test
   
   c. JUnit Jupiter Engine:
      - groupId: org.junit.jupiter
      - artifactId: junit-jupiter-engine
      - version: ${junit.jupiter.version}
      - scope: test
   
   d. JUnit Jupiter API:
      - groupId: org.junit.jupiter
      - artifactId: junit-jupiter-api
      - version: ${junit.jupiter.version}
      - scope: test
   
   e. Mockito JUnit Jupiter:
      - groupId: org.mockito
      - artifactId: mockito-junit-jupiter
      - version: 5.6.0
      - scope: test

4. Skonfiguruj wtyczki budowania:
   a. Wtyczka Maven Surefire:
      - groupId: org.apache.maven.plugins
      - artifactId: maven-surefire-plugin
      - version: 3.0.0

/* Koniec pseudokodu */
```

### 8. Odpowiedniki zależności i wtyczek
- Odpowiednik wtyczki Maven Surefire w Gradle: wtyczka `testing` z zależnościami `junit` lub `junit-platform`.
- JUnit Jupiter jest używany zarówno w Maven, jak i Gradle, więc nie ma potrzeby szukania odpowiednika.
- Mockito i AssertJ są również używane w obu systemach, więc nie ma potrzeby szukania odpowiedników.