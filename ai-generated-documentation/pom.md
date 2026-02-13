![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Dokumentacja Skryptu Buildowego (pom.xml)

#### Przegląd
Skrypt `pom.xml` jest plikiem konfiguracyjnym dla projektu Java, który definiuje zależności, wtyczki i inne ustawienia potrzebne do budowania, testowania oraz pakowania aplikacji przy użyciu narzędzia Maven.

#### Narzędzie Buildowe
- **Maven** (Apache Maven) – popularne narzędzie do automatyzacji buildu dla projektów Java.

#### Nazwa Pliku
- `pom.xml` – standardowy plik konfiguracyjny dla projektów Maven.

#### Szczegółowa Dokumentacja

**Sekcja 1: Podstawowe Ustawienia Projektu**
- **Opis**: Definiuje podstawowe informacje o projekcie, takie jak grupa, identyfikator i wersja.
- **Parametry**:
  - `groupId`: Unikalny identyfikator grupy projektu (np. `org.example`).
  - `artifactId`: Nazwa artefaktu/projektu (np. `dummy-java-project`).
  - `version`: Wersja projektu (np. `1.0-SNAPSHOT`).
- **Ważna Logika**: Brak; jest to statyczna konfiguracja identyfikująca projekt.

**Sekcja 2: Ustawienia Kompilatora**
- **Opis**: Określa wersję kompilatora Javy używanego do budowania projektu.
- **Parametry**:
  - `maven.compiler.source`: Wersja źródła kompilatora (np. `17` dla Java 17).
  - `maven.compiler.target`: Docelowa wersja kompilatora (np. `17`).
- **Ważna Logika**: Upewnia się, że kod jest kompatybilny z określoną wersją Javy.

**Sekcja 3: Zależności Projektu**
- **Opis**: Lista bibliotek zewnętrznych wymaganych przez projekt.
- **Parametry**:
  - `groupId`: Grupa biblioteki (np. `org.mockito`).
  - `artifactId`: Identyfikator artefaktu (np. `mockito-core`).
  - `version`: Wersja biblioteki (np. `5.6.0`).
  - `scope`: Zakres użycia (np. `test` dla testów).
- **Ważna Logika**:
  - **Mockito**: Biblioteka do tworzenia mocków w testach jednostkowych.
  - **AssertJ**: Biblioteka do pisania czytelnych asercji.
  - **JUnit Jupiter**: Nowoczesna wersja frameworka testowego.

**Sekcja 4: Konfiguracja Buildu i Testów**
- **Opis**: Definiuje wtyczki używane do budowania i testowania projektu.
- **Parametry**:
  - `maven-surefire-plugin`: Wtyczka do uruchamiania testów jednostkowych.
- **Ważna Logika**: Uruchamia testy zdefiniowane w klasach `@Test`.

#### Wersja Języka
- Java 17 (określona przez `maven.compiler.source` i `maven.compiler.target`).

#### Wersje Zależności
- **Mockito**: 5.6.0
- **AssertJ**: 3.24.2
- **JUnit Jupiter**: 5.10.0 (określona w properties)
- **Maven Surefire Plugin**: 3.0.0

#### Pseudokod
```plaintext
// Konfiguracja projektu Maven
1. Zdefiniuj grupę, identyfikator i wersję projektu.
2. Ustaw wersję kompilatora Javy na 17.
3. Dodaj zależności:
   a. Mockito (5.6.0) – zakres testowy.
   b. AssertJ (3.24.2) – zakres testowy.
   c. JUnit Jupiter (5.10.0) – zakres testowy.
4. Skonfiguruj wtyczkę Surefire do uruchamiania testów jednostkowych.
5. Zbuduj projekt, kompilując kod zgodnie z ustawieniami kompilatora.
6. Uruchom testy jednostkowe przy użyciu skonfigurowanej wtyczki.
7. Spakuj artefakt końcowy (np. JAR) do dystrybucji.
```

#### Odpowiedniki Zależności i Pluginów
- **Mockito**:
  - Maven: `org.mockito:mockito-core`
  - Gradle: `implementation 'org.mockito:mockito-core:5.6.0'`
- **AssertJ**:
  - Maven: `org.assertj:assertj-core`
  - Gradle: `implementation 'org.assertj:assertj-core:3.24.2'`
- **JUnit Jupiter**:
  - Maven: `org.junit.jupiter:junit-jupiter-engine`
  - Gradle: `implementation 'org.junit.jupiter:junit-jupiter-engine:5.10.0'`
- **Maven Surefire Plugin** (odpowiednik w Gradle):
  - Gradle: `testImplementation 'org.junit.jupiter:junit-jupiter-engine:5.10.0'` oraz konfiguracja testów w `build.gradle`.

### Uwagi dotyczące Bezpieczeństwa
- Skrypt nie zawiera bezpośrednich operacji związanych z bezpieczeństwem.
- Wszystkie zależności są pobierane z centralnego repozytorium Maven, co minimalizuje ryzyko związane z bezpieczeństwem.

### Przypadki Brzegowe i Obsługa Błędów
- **Brak obsługi błędów w dokumentacji**: Skrypt zakłada, że wszystkie zależności są dostępne i poprawnie skonfigurowane.
- **Walidacja wersji**: Maven automatycznie sprawdza dostępność i kompatybilność zależności.

### Założenia i Zależności
- Projekt jest przeznaczony dla Javy 17.
- Wymaga środowiska Maven do działania.
- Zależności są zarządzane przez Maven Central Repository.