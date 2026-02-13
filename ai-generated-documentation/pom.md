![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Przegląd
Skrypt `pom.xml` jest plikiem konfiguracyjnym dla projektu Java, który definiuje jego strukturę, zależności oraz proces budowania przy użyciu narzędzia Maven. Plik ten określa grupę, identyfikator artykułu, wersję projektu, właściwości kompilatora, zależności oraz konfigurację pluginów do testowania i budowania.

### Narzędzie Budujące
Maven

### Nazwa Skryptu/Pliku
`pom.xml`

### Szczegółowa Dokumentacja

#### Sekcja 1: Podstawowa Konfiguracja Projektu
- **Opis**: Definiuje podstawowe informacje o projekcie, takie jak grupa, identyfikator artykułu i wersja.
- **Parametry**:
  - `groupId` (`org.example`): Unikalny identyfikator grupy projektu.
  - `artifactId` (`dummy-java-project`): Unikalny identyfikator projektu w ramach grupy.
  - `version` (`1.0-SNAPSHOT`): Wersja projektu, oznaczona jako snapshot.
- **Ważna Logika**: Brak specjalnej logiki; jest to statyczna konfiguracja identyfikująca projekt.

#### Sekcja 2: Właściwości Kompilatora
- **Opis**: Określa wersje kompilatora Java oraz kodowanie źródła.
- **Parametry**:
  - `maven.compiler.source` (`17`): Wersja Javy używana jako źródło dla kompilacji.
  - `maven.compiler.target` (`17`): Wersja Javy, do której kompilowany jest kod.
  - `project.build.sourceEncoding` (`UTF-8`): Kodowanie używane dla źródeł projektu.
- **Ważna Logika**: Zapewnia zgodność kompilacji z określoną wersją Javy i kodowaniem.

#### Sekcja 3: Zależności
- **Opis**: Definiuje zależności projektu, czyli biblioteki zewnętrzne potrzebne do działania aplikacji.
- **Parametry i Ważna Logika**:
  - `mockito-core` (`5.6.0`): Biblioteka do tworzenia mocków w testach jednostkowych.
  - `assertj-core` (`3.24.2`): Biblioteka do pisania czytelnych assertów.
  - `junit-jupiter-engine`, `junit-jupiter-api` (`5.10.0`): Główne biblioteki frameworka testowego JUnit 5.
  - `mockito-junit-jupiter` (`5.6.0`): Integracja Mockito z JUnit 5.
  - Wszystkie zależności testowe mają zakres `test`, co oznacza, że są dołączane tylko podczas kompilacji testów.

#### Sekcja 4: Konfiguracja Pluginów
- **Opis**: Definiuje pluginy używane podczas procesu budowania, w tym przypadku plugin do testowania jednostkowego.
- **Parametry**:
  - `maven-surefire-plugin` (`3.0.0`): Plugin do uruchamiania testów jednostkowych.
- **Ważna Logika**: Konfiguracja pluginu zapewnia, że testy są uruchamiane podczas procesu budowania.

### Wersja Języka
Java 17

### Wersje Zależności
- `mockito-core`: 5.6.0
- `assertj-core`: 3.24.2
- `junit-jupiter-engine`, `junit-jupiter-api`: 5.10.0
- `mockito-junit-jupiter`: 5.6.0

### Pseudokod
```plaintext
// Plik konfiguracyjny Maven: pom.xml

// Definicja podstawowych informacji o projekcie
GROUP_ID = "org.example"
ARTIFACT_ID = "dummy-java-project"
VERSION = "1.0-SNAPSHOT"

// Właściwości kompilatora
COMPILER_SOURCE_VERSION = 17
COMPILER_TARGET_VERSION = 17
SOURCE_ENCODING = "UTF-8"

// Zależności projektu
DEPENDENCIES = {
    "mockito-core": {
        GROUP_ID = "org.mockito",
        ARTIFACT_ID = "mockito-core",
        VERSION = "5.6.0",
        SCOPE = "test"
    },
    "assertj-core": {
        GROUP_ID = "org.assertj",
        ARTIFACT_ID = "assertj-core",
        VERSION = "3.24.2",
        SCOPE = "test"
    },
    "junit-jupiter-engine": {
        GROUP_ID = "org.junit.jupiter",
        ARTIFACT_ID = "junit-jupiter-engine",
        VERSION = "5.10.0",
        SCOPE = "test"
    },
    "junit-jupiter-api": {
        GROUP_ID = "org.junit.jupiter",
        ARTIFACT_ID = "junit-jupiter-api",
        VERSION = "5.10.0",
        SCOPE = "test"
    },
    "mockito-junit-jupiter": {
        GROUP_ID = "org.mockito",
        ARTIFACT_ID = "mockito-junit-jupiter",
        VERSION = "5.6.0",
        SCOPE = "test"
    }
}

// Konfiguracja pluginów do budowania i testowania
PLUGINS = {
    "maven-surefire-plugin": {
        VERSION = "3.0.0"
    }
}
```

### Odpowiedniki Zależności i Pluginów
- **Mockito**: `org.mockito:mockito-core` → W Gradle użyj zależności `implementation 'org.mockito:mockito-core:5.6.0'`.
- **AssertJ**: `org.assertj:assertj-core` → W Gradle: `implementation 'org.assertj:assertj-core:3.24.2'`.
- **JUnit 5**: `org.junit.jupiter:junit-jupiter-engine, junit-jupiter-api` → W Gradle: `testImplementation 'org.junit.jupiter:junit-jupiter-engine:5.10.0'`, `testImplementation 'org.junit.jupiter:junit-jupiter-api:5.10.0'`.
- **Maven Surefire Plugin**: W Gradle użyj pluginu `junit` z odpowiednią konfiguracją.

### Przypadki Brzegowe i Obsługa Błędów
- Skrypt zakłada, że wszystkie zależności są dostępne w repozytorium Maven.
- W przypadku braku zależności, Maven zgłosi błąd podczas budowania.
- Konfiguracja pluginów i zależności jest statyczna; nie ma dynamicznej obsługi błędów w kodzie.

### Podsumowanie
Skrypt `pom.xml` jest kompletną konfiguracją dla projektu Java w Maven, obejmującą zależności, wersje i proces budowania. Dokumentacja i pseudokod dostarczają jasnego przeglądu funkcjonalności skryptu.