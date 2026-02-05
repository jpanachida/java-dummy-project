![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

Oto przetłumaczona dokumentacja w języku polskim, zgodnie z podanymi wytycznymi:

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistym.

---

## Przegląd
Dostarczony `pom.xml` jest skryptem budowania Maven dla projektu Java o nazwie "dummy-java-project" z grupy "org.example". Skrypt konfiguruje zależności projektu, ustawienia kompilatora i framework testowy. Wykorzystuje JUnit 5 jako framework testowy wraz z bibliotekami Mockito i AssertJ.

## Narzędzie budowania
Maven (Apache Maven)

## Nazwa skryptu/pliku
`pom.xml` (Plik modelu projektu)

## Szczegółowa dokumentacja

### Zadanie 1: Konfiguracja projektu
- **Opis:** Definiuje podstawowe informacje o projekcie, takie jak identyfikator grupy, identyfikator artefaktu i wersję.
- **Parametry:**
  - `groupId` (String): Unikalny identyfikator dla organizacji projektu.
  - `artifactId` (String): Nazwa projektu.
  - `version` (String): Numer wersji projektu.
- **Ważna logika:** Ustawia wersję modelu projektu na 4.0.0, co określa strukturę i składnię pliku POM.

### Zadanie 2: Konfiguracja właściwości
- **Opis:** Konfiguruje różne właściwości dla procesu budowania, takie jak ustawienia kompilatora i wersje frameworków testowych.
- **Parametry:**
  - `maven.compiler.source` (Integer): Docelowa wersja Javy do kompilacji.
  - `maven.compiler.target` (Integer): Minimalna wersja Javy wymagana do kompilacji.
  - `project.build.sourceEncoding` (String): Kodowanie znaków używane dla plików źródłowych.
  - `junit.jupiter.version` (String): Wersja JUnit 5 do użycia.
- **Ważna logika:** Zapewnia, że projekt jest kompilowany dla Javy 17 i używa kodowania UTF-8.

### Zadanie 3: Zarządzanie zależnościami
- **Opis:** Deklaruje zależności wymagane przez projekt, w tym Mockito, AssertJ i JUnit 5.
- **Parametry:**
  - `groupId` (String): Unikalny identyfikator dla organizacji biblioteki.
  - `artifactId` (String): Nazwa biblioteki.
  - `version` (String): Wersja biblioteki.
  - `scope` (String): Zakres, w którym używana jest zależność (np. kompilacja, test).
- **Ważna logika:** Konfiguruje zakresy testowe dla zależności Mockito, AssertJ i JUnit 5, aby uniknąć ich włączania do głównej kompilacji.

### Zadanie 4: Konfiguracja wtyczek budowania
- **Opis:** Konfiguruje wtyczkę Maven Surefire do testowania projektu.
- **Parametry:**
  - `groupId` (String): Unikalny identyfikator dla organizacji wtyczki.
  - `artifactId` (String): Nazwa wtyczki.
  - `version` (String): Wersja wtyczki.
- **Ważna logika:** Ustawia wersję wtyczki Surefire na 3.0.0, która jest odpowiedzialna za wykonywanie testów jednostkowych podczas procesu budowania.

## Wersja języka
Java 17 (określona przez `maven.compiler.source` i `maven.compiler.target`)

## Wersje zależności
- Mockito Core: 5.6.0
- AssertJ Core: 3.24.2
- JUnit Jupiter Engine: 5.10.0
- JUnit Jupiter API: 5.10.0
- Mockito JUnit Jupiter: 5.6.0

## Pseudokod
```plaintext
// Skrypt budowania Maven dla "dummy-java-project"

// 1. Konfiguracja projektu
- Ustaw groupId na "org.example"
- Ustaw artifactId na "dummy-java-project"
- Ustaw version na "1.0-SNAPSHOT"
- Ustaw modelVersion na "4.0.0"

// 2. Konfiguracja właściwości
- Ustaw maven.compiler.source na 17
- Ustaw maven.compiler.target na 17
- Ustaw project.build.sourceEncoding na UTF-8
- Ustaw junit.jupiter.version na 5.10.0

// 3. Zarządzanie zależnościami
- Dodaj zależność Mockito Core (5.6.0, zakres test)
- Dodaj zależność AssertJ Core (3.24.2, zakres test)
- Dodaj zależność JUnit Jupiter Engine (${junit.jupiter.version}, zakres test)
- Dodaj zależność JUnit Jupiter API (${junit.jupiter.version}, zakres test)
- Dodaj zależność Mockito JUnit Jupiter (5.6.0, zakres test)

// 4. Konfiguracja wtyczek budowania
- Dodaj wtyczkę Maven Surefire (3.0.0)

// Wykonaj proces budowania
- Skompiluj kod źródłowy z Java 17
- Uruchom testy jednostkowe przy użyciu JUnit 5, Mockito i AssertJ
- Wygeneruj artefakty do dystrybucji
```

## Równoważniki zależności i wtyczek
- Maven Surefire Plugin: Gradle Testing Base Plugin (dla testów jednostkowych)
- JUnit 5: Jest (JavaScript), pytest (Python), RSpec (Ruby)
- Mockito: Sinon.js (JavaScript), unittest.mock (Python), RSpec Mocks (Ruby)
- AssertJ: Chai (JavaScript), pytest-assert (Python), RSpec expectations (Ruby)