![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

Oto przetłumaczone dokumentacja w języku polskim, zgodnie z podanymi wytycznymi:

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Dokumentacja ogólna dla pliku `pom.xml` projektu "dummy-java-project"
Plik `pom.xml` jest skryptem budowania Maven dla projektu Java o nazwie "dummy-java-project" z grupy "org.example". Skrypt konfiguruje zależności projektu, ustawienia kompilatora oraz frameworki testowe. Ustawia również wtyczkę Maven Surefire do uruchamiania testów jednostkowych.

## Spis treści
- [1. Przegląd](#1-przeglad)
- [2. Narzędzie budowania](#2-narzdzie-budowania)
- [3. Nazwa skryptu/pliku](#3-nazwa-skryptu-pliku)
- [4. Szczegółowa dokumentacja](#4-szczegowaa-dokumentacja)
  - [Sekcja/Zadanie 1: Konfiguracja projektu](#sekcja-zadanie-1-konfiguracja-projektu)
  - [Sekcja/Zadanie 2: Konfiguracja właściwości](#sekcja-zadanie-2-konfiguracja-waciwoci)
  - [Sekcja/Zadanie 3: Zarządzanie zależnościami](#sekcja-zadanie-3-zarzdzanie-zalenosciami)
  - [Sekcja/Zadanie 4: Konfiguracja budowania](#sekcja-zadanie-4-konfiguracja-budowania)
- [5. Wersja języka](#5-wersja-jzyka)
- [6. Wersje zależności](#6-wersje-zalenosci)
- [7. Pseudokod](#7-pseudokod)
- [8. Odpowiedniki zależności i wtyczek](#8-odpowiedniki-zalenosci-i-wtyczek)

---

### 1. Przegląd
Podany `pom.xml` jest skryptem budowania Maven dla projektu Java o nazwie "dummy-java-project" z grupy "org.example". Skrypt konfiguruje zależności projektu, ustawienia kompilatora oraz frameworki testowe. Ustawia również wtyczkę Maven Surefire do uruchamiania testów jednostkowych.

### 2. Narzędzie budowania
Maven (Apache Maven)

### 3. Nazwa skryptu/pliku
`pom.xml` (Plik modelu projektu Maven)

---

### 4. Szczegółowa dokumentacja

#### Sekcja/Zadanie 1: Konfiguracja projektu
- **Opis:** Definiuje podstawowe informacje o projekcie, takie jak identyfikator grupy, identyfikator artefaktu i wersję.
- **Parametry:**
  - `groupId` (String): Unikalny identyfikator dla organizacji projektu.
  - `artifactId` (String): Nazwa projektu.
  - `version` (String): Numer wersji projektu.
- **Ważna logika:** Ustanawia podstawę dla procesu budowania Maven.

#### Sekcja/Zadanie 2: Konfiguracja właściwości
- **Opis:** Konfiguruje różne właściwości budowania, takie jak ustawienia kompilatora i wersje frameworków testowych.
- **Parametry:**
  - `maven.compiler.source` (Integer): Określa docelową wersję Javy do kompilacji.
  - `maven.compiler.target` (Integer): Określa poziom wydania wersji Javy do kompilacji.
  - `project.build.sourceEncoding` (String): Ustawia kodowanie źródła budowania.
  - `junit.jupiter.version` (String): Wersja numeru frameworka testowego JUnit Jupiter.
- **Ważna logika:** Zapewnia, że projekt używa poprawnej wersji Javy i frameworka testowego.

#### Sekcja/Zadanie 3: Zarządzanie zależnościami
- **Opis:** Wymienia zależności wymagane przez projekt, w tym Mockito, AssertJ i JUnit Jupiter.
- **Parametry:**
  - `groupId` (String): Unikalny identyfikator dla organizacji zależności.
  - `artifactId` (String): Nazwa zależności.
  - `version` (String): Numer wersji zależności.
  - `scope` (String): Zakres zależności (np. kompilacja, test, dostarczone).
- **Ważna logika:** Zarządza zależnościami projektu, aby zapewnić poprawne testowanie i funkcjonalność.

#### Sekcja/Zadanie 4: Konfiguracja budowania
- **Opis:** Konfiguruje wtyczkę Maven Surefire do uruchamiania testów jednostkowych.
- **Parametry:**
  - `groupId` (String): Unikalny identyfikator dla organizacji wtyczki.
  - `artifactId` (String): Nazwa wtyczki.
  - `version` (String): Numer wersji wtyczki.
- **Ważna logika:** Konfiguruje proces testowania dla projektu.

---

### 5. Wersja języka
Java 17 (określona przez `maven.compiler.source` i `maven.compiler.target`)

---

### 6. Wersje zależności
- Mockito Core: 5.6.0
- AssertJ Core: 3.24.2
- JUnit Jupiter Engine: 5.10.0
- JUnit Jupiter API: 5.10.0
- Mockito JUnit Jupiter: 5.6.0

---

### 7. Pseudokod
```plaintext
/* Skrypt budowania Maven dla "dummy-java-project" */

1. Zdefiniuj informacje o projekcie:
   - groupId: org.example
   - artifactId: dummy-java-project
   - version: 1.0-SNAPSHOT

2. Skonfiguruj właściwości budowania:
   - maven.compiler.source: 17
   - maven.compiler.target: 17
   - project.build.sourceEncoding: UTF-8
   - junit.jupiter.version: 5.10.0

3. Zarządzaj zależnościami projektu:
   - Mockito Core (5.6.0, zakres test)
   - AssertJ Core (3.24.2, zakres test)
   - JUnit Jupiter Engine (5.10.0, zakres test)
   - JUnit Jupiter API (5.10.0, zakres test)
   - Mockito JUnit Jupiter (5.6.0, zakres test)

4. Skonfiguruj wtyczki budowania:
   - Wtyczka Maven Surefire (3.0.0) do uruchamiania testów jednostkowych
```

---

### 8. Odpowiedniki zależności i wtyczek
- Wtyczka Maven Surefire: Wtyczka Gradle Testing Base, skrypt testowy npm
- JUnit Jupiter: Jest (JavaScript), pytest (Python)