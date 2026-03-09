![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---





![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistym.

---

## Dokumentacja ogólna dla pliku `pom.xml`
Ten `pom.xml` jest skryptem budowania Maven dla projektu Java. Definiuje podstawowe informacje o projekcie, ustawienia kompilatora, zależności i wtyczki budowania. Skrypt służy do automatyzacji procesu budowania, testowania i pakowania projektu.

## Spis treści
- [1. Przegląd](#1-przeglad)
- [2. Narzędzie budowania](#2-narzdzie-budowania)
- [3. Nazwa skryptu/pliku](#3-nazwa-skryptu-pliku)
- [4. Dokumentacja szczegółowa](#4-dokumentacja-szczegowaa)
  - [4.1: Deklaracja projektu](#4-1-deklaracja-projektu)
  - [4.2: Właściwości](#4-2-waciwoci)
  - [4.3: Zależności](#4-3-zaleznoci)
  - [4.4: Wtyczki budowania](#4-4-wtyczki-budowania)
- [5. Wersja języka](#5-wersja-jzyka)
- [6. Wersje zależności](#6-wersje-zaleznoci)
- [7. Pseudokod](#7-pseudokod)
- [8. Odpowiedniki zależności i wtyczek](#8-odpowiedniki-zaleznoci-i-wtyczek)

## 1. Przegląd
Ten `pom.xml` jest skryptem budowania Maven dla projektu Java. Definiuje podstawowe informacje o projekcie, ustawienia kompilatora, zależności i wtyczki budowania. Skrypt służy do automatyzacji procesu budowania, testowania i pakowania projektu.

## 2. Narzędzie budowania
Maven

## 3. Nazwa skryptu/pliku
`pom.xml`

## 4. Dokumentacja szczegółowa

### 4.1: Deklaracja projektu
- **Opis:** Deklaruje podstawowe informacje o projekcie, takie jak identyfikator grupy, identyfikator artefaktu i wersję.
- **Parametry:** `groupId`, `artifactId`, `version`
- **Ważna logika:** Tag `<modelVersion>` określa wersję modelu POM Maven.

### 4.2: Właściwości
- **Opis:** Definiuje właściwości, które mogą być używane w całym procesie budowania, takie jak wersje źródłowe i docelowe kompilatora Java oraz wersja JUnit Jupiter.
- **Parametry:** `maven.compiler.source`, `maven.compiler.target`, `project.build.sourceEncoding`, `junit.jupiter.version`
- **Ważna logika:** Wersja kompilatora jest ustawiona na 17, co odpowiada Java 17.

### 4.3: Zależności
- **Opis:** Wymienia zależności wymagane przez projekt, w tym Mockito, AssertJ i JUnit Jupiter.
- **Parametry:** `groupId`, `artifactId`, `version`, `scope`
- **Ważna logika:** Zależności z `scope` ustawionym na `test` będą włączane tylko w fazie testowania.

### 4.4: Wtyczki budowania
- **Opis:** Konfiguruje wtyczki budowania, w tym przypadku Maven Surefire Plugin do testowania.
- **Parametry:** `groupId`, `artifactId`, `version`
- **Ważna logika:** Wersja wtyczki jest ustawiona na 3.0.0.

## 5. Wersja języka
Java 17 (określona przez wersje źródłowe i docelowe kompilatora)

## 6. Wersje zależności
* Mockito: 5.6.0
* AssertJ: 3.24.2
* JUnit Jupiter: 5.10.0

## 7. Pseudokod
```plaintext
1. Zainicjuj projekt Maven z identyfikatorem grupy, identyfikatorem artefaktu i wersją.
2. Ustaw wersje źródłowe i docelowe kompilatora Java na 17.
3. Ustaw kodowanie źródła budowy projektu na UTF-8.
4. Dodaj zależności:
   a. Mockito 5.6.0 z zakresem testowym.
   b. AssertJ 3.24.2 z zakresem testowym.
   c. JUnit Jupiter Engine 5.10.0 z zakresem testowym.
   d. JUnit Jupiter API 5.10.0 z zakresem testowym.
   e. Mockito JUnit Jupiter 5.6.0 z zakresem testowym.
5. Skonfiguruj wtyczki budowania:
   a. Maven Surefire Plugin 3.0.0 do testowania.
```

## 8. Odpowiedniki zależności i wtyczek
* Gradle:
  - Zależności: Użyj `implementation` dla zależności runtime i `testImplementation` dla zależności testowych.
  - Wtyczki: Użyj `java-plugin` do kompilacji i `testing-kit` do testowania.
* npm:
  - Zależności: Użyj `dependencies` w `package.json` dla zależności runtime i `devDependencies` dla zależności testowych.
  - Wtyczki: Użyj `npm-script` lub `skulpt` do automatyzacji budowania.