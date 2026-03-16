![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---





![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczy? to rzeczywistym.

---

## Dokumentacja ogólna dla pliku `pom.xml`
Ten `pom.xml` jest skryptem budowania Maven dla projektu Java. Definiuje podstawowe informacje o projekcie, ustawienia kompilatora, zale?no?ci i wtyczki budowania. Skrypt s?u?y do automatyzacji procesu budowania, testowania i pakowania projektu.

## Spis tre?ci
- [1. Przegl?d](#1-przeglad)
- [2. Narz?dzie budowania](#2-narzdzie-budowania)
- [3. Nazwa skryptu/pliku](#3-nazwa-skryptu-pliku)
- [4. Dokumentacja szczegó?owa](#4-dokumentacja-szczegowaa)
  - [4.1: Deklaracja projektu](#4-1-deklaracja-projektu)
  - [4.2: W?a?ciwo?ci](#4-2-waciwoci)
  - [4.3: Zale?no?ci](#4-3-zaleznoci)
  - [4.4: Wtyczki budowania](#4-4-wtyczki-budowania)
- [5. Wersja j?zyka](#5-wersja-jzyka)
- [6. Wersje zale?no?ci](#6-wersje-zaleznoci)
- [7. Pseudokod](#7-pseudokod)
- [8. Odpowiedniki zale?no?ci i wtyczek](#8-odpowiedniki-zaleznoci-i-wtyczek)

## 1. Przegl?d
Ten `pom.xml` jest skryptem budowania Maven dla projektu Java. Definiuje podstawowe informacje o projekcie, ustawienia kompilatora, zale?no?ci i wtyczki budowania. Skrypt s?u?y do automatyzacji procesu budowania, testowania i pakowania projektu.

## 2. Narz?dzie budowania
Maven

## 3. Nazwa skryptu/pliku
`pom.xml`

## 4. Dokumentacja szczegó?owa

### 4.1: Deklaracja projektu
- **Opis:** Deklaruje podstawowe informacje o projekcie, takie jak identyfikator grupy, identyfikator artefaktu i wersj?.
- **Parametry:** `groupId`, `artifactId`, `version`
- **Wa?na logika:** Tag `<modelVersion>` okre?la wersj? modelu POM Maven.

### 4.2: W?a?ciwo?ci
- **Opis:** Definiuje w?a?ciwo?ci, które mog? by? u?ywane w ca?ym procesie budowania, takie jak wersje ?ród?owe i docelowe kompilatora Java oraz wersja JUnit Jupiter.
- **Parametry:** `maven.compiler.source`, `maven.compiler.target`, `project.build.sourceEncoding`, `junit.jupiter.version`
- **Wa?na logika:** Wersja kompilatora jest ustawiona na 17, co odpowiada Java 17.

### 4.3: Zale?no?ci
- **Opis:** Wymienia zale?no?ci wymagane przez projekt, w tym Mockito, AssertJ i JUnit Jupiter.
- **Parametry:** `groupId`, `artifactId`, `version`, `scope`
- **Wa?na logika:** Zale?no?ci z `scope` ustawionym na `test` b?d? w??czane tylko w fazie testowania.

### 4.4: Wtyczki budowania
- **Opis:** Konfiguruje wtyczki budowania, w tym przypadku Maven Surefire Plugin do testowania.
- **Parametry:** `groupId`, `artifactId`, `version`
- **Wa?na logika:** Wersja wtyczki jest ustawiona na 3.0.0.

## 5. Wersja j?zyka
Java 17 (okre?lona przez wersje ?ród?owe i docelowe kompilatora)

## 6. Wersje zale?no?ci
* Mockito: 5.6.0
* AssertJ: 3.24.2
* JUnit Jupiter: 5.10.0

## 7. Pseudokod
```plaintext
1. Zainicjuj projekt Maven z identyfikatorem grupy, identyfikatorem artefaktu i wersj?.
2. Ustaw wersje ?ród?owe i docelowe kompilatora Java na 17.
3. Ustaw kodowanie ?ród?a budowy projektu na UTF-8.
4. Dodaj zale?no?ci:
   a. Mockito 5.6.0 z zakresem testowym.
   b. AssertJ 3.24.2 z zakresem testowym.
   c. JUnit Jupiter Engine 5.10.0 z zakresem testowym.
   d. JUnit Jupiter API 5.10.0 z zakresem testowym.
   e. Mockito JUnit Jupiter 5.6.0 z zakresem testowym.
5. Skonfiguruj wtyczki budowania:
   a. Maven Surefire Plugin 3.0.0 do testowania.
```

## 8. Odpowiedniki zale?no?ci i wtyczek
* Gradle:
  - Zale?no?ci: U?yj `implementation` dla zale?no?ci runtime i `testImplementation` dla zale?no?ci testowych.
  - Wtyczki: U?yj `java-plugin` do kompilacji i `testing-kit` do testowania.
* npm:
  - Zale?no?ci: U?yj `dependencies` w `package.json` dla zale?no?ci runtime i `devDependencies` dla zale?no?ci testowych.
  - Wtyczki: U?yj `npm-script` lub `skulpt` do automatyzacji budowania.