![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Przegląd
Skrypt `pom.xml` jest plikiem konfiguracyjnym dla projektu Maven, który definiuje strukturę, zależności oraz proces budowania aplikacji Java. Plik ten służy do automatyzacji kompilacji, testowania i pakowania projektu.

### Narzędzie Budujące
Maven (Apache Maven) - narzędzie do zarządzania cyklem życia projektu dla języka Java.

### Nazwa Skryptu/Pliku
`pom.xml` - plik konfiguracyjny projektu Maven.

### Szczegółowa Dokumentacja

#### Sekcja: `<project>`
- **Opis**: Główna sekcja definiująca podstawowe informacje o projekcie.
- **Parametry**:
  - `groupId`: Unikalny identyfikator grupy projektu (np. `org.example`).
  - `artifactId`: Identyfikator artefaktu projektu (np. `dummy-java-project`).
  - `version`: Wersja projektu (np. `1.0-SNAPSHOT`).
- **Ważna Logika**: Brak specyficznej logiki; sekcja ta zawiera podstawowe metadane projektu.

#### Sekcja: `<properties>`
- **Opis**: Definiuje właściwości projektu, takie jak wersje kompilatora i bibliotek testowych.
- **Parametry**:
  - `maven.compiler.source` i `maven.compiler.target`: Wersje Javy dla kompilacji (np. `17`).
  - `junit.jupiter.version`: Wersja biblioteki JUnit Jupiter (np. `5.10.0`).
- **Ważna Logika**: Ustawia wymagane wersje narzędzi i bibliotek dla projektu.

#### Sekcja: `<dependencies>`
- **Opis**: Określa zależności projektu, czyli biblioteki zewnętrzne potrzebne do działania aplikacji.
- **Parametry**:
  - `groupId`, `artifactId`, `version`, `scope`: Identyfikatory i wersje bibliotek (np. `mockito-core` v5.6.0).
- **Ważna Logika**: Zarządza zależnościami projektu, co jest kluczowe dla poprawnego działania aplikacji.

#### Sekcja: `<build>`
- **Opis**: Konfiguruje proces budowania projektu, w tym kompilację i testowanie.
- **Parametry**:
  - `maven-surefire-plugin`: Plugin do uruchamiania testów jednostkowych.
- **Ważna Logika**: Automatyzuje proces testowania, co zapewnia jakość kodu.

### Wersja Języka
Java 17 (ustawiona przez `maven.compiler.source` i `maven.compiler.target`).

### Wersje Zależności
- `mockito-core`: 5.6.0
- `assertj-core`: 3.24.2
- `junit-jupiter-engine`: 5.10.0
- `junit-jupiter-api`: 5.10.0
- `mockito-junit-jupiter`: 5.6.0

### Pseudokod
```plaintext
// Konfiguracja projektu Maven
DEFINE PROJECT_GROUP "org.example"
DEFINE PROJECT_ARTIFACT "dummy-java-project"
DEFINE PROJECT_VERSION "1.0-SNAPSHOT"

// Ustawienia kompilatora i wersje bibliotek
SET COMPILER_SOURCE 17
SET COMPILER_TARGET 17
SET JUNIT_JUPITER_VERSION 5.10.0

// Zależności projektu
ADD_DEPENDENCY mockito-core 5.6.0 test
ADD_DEPENDENCY assertj-core 3.24.2 test
ADD_DEPENDENCY junit-jupiter-engine ${JUNIT_JUPITER_VERSION} test
ADD_DEPENDENCY junit-jupiter-api ${JUNIT_JUPITER_VERSION} test
ADD_DEPENDENCY mockito-junit-jupiter 5.6.0 test

// Konfiguracja budowania
CONFIGURE BUILD_PLUGIN surefire
SET SUREFIRE_VERSION 3.0.0

// Proces budowania
BUILD PROJECT
TEST PROJECT
PACKAGE PROJECT
```

### Odpowiedniki Zależności i Pluginów
- **Maven**:
  - `mockito-core`: Można użyć `org.mockito:mockito-core`.
  - `assertj-core`: Można użyć `org.assertj:assertj-core`.
  - `junit-jupiter-engine` i `junit-jupiter-api`: Można użyć odpowiednich wersji z Maven Central.
- **Gradle**:
  - Zależności można dodać w pliku `build.gradle` za pomocą bloków `dependencies`.
  - Plugin testowy: `org.junit.jupiter:junit-jupiter-gradle-plugin`.
- **npm**:
  - Brak bezpośrednich odpowiedników, ale można użyć `jest` dla testów JavaScript.

### Przypadki Brzegowe i Obsługa Błędów
- Skrypt zakłada poprawne wersje zależności; brak obsługi błędów wersji.
- Automatyczne testowanie zapewnia wykrywanie problemów podczas budowania.
- Brak specyficznej logiki obsługi błędów, ale Maven domyślnie raportuje problemy z budowaniem.