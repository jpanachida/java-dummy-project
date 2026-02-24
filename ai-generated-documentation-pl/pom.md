![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Capgemini Logo
![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyñ to rzeczywistym

---

## Dokumentacja ogólna dla skryptu budowania Maven
Podany skrypt budowania jest plikiem `pom.xml` narzêdzia Maven, który definiuje metadane projektu, zale¿noœci i konfiguracjê budowania dla projektu Java o nazwie "dummy-java-project". Skrypt ustawia wersjê kompilatora na Java 17, zawiera zale¿noœci testowe takie jak Mockito, AssertJ i JUnit Jupiter oraz konfiguruje plugin Maven Surefire do wykonywania testów.
### Spis treœci
- [Overview](#overview)
- [Build Tool](#build-tool)
- [Script/File Name](#scriptfile-name)
- [Detailed Documentation](#detailed-documentation)
  - [Section/Task 1: Deklaracja projektu](#sectiontask-1-deklaracja-projektu)
    - **Opis:** Definiuje podstawowe informacje o projekcie, takie jak identyfikator grupy, identyfikator artefaktu i wersjê.
    - **Parametry:** 
      - groupId: org.example (unikalny identyfikator dla projektu)
      - artifactId: dummy-java-project (nazwa projektu)
      - version: 1.0-SNAPSHOT (wersja projektu)
    - **Wa¿na logika:** Wersja modelu jest ustawiona na 4.0.0, co okreœla wersjê schematu XSD POM Maven.
  - [Section/Task 2: Konfiguracja w³aœciwoœci](#sectiontask-2-konfiguracja-w³aœciwoœci)
    - **Opis:** Ustawia ró¿ne w³aœciwoœci dla procesu budowania, takie jak wersje kompilatora Java i wersja JUnit Jupiter.
    - **Parametry:** 
      - maven.compiler.source: 17 (wersja Java do kompilacji)
      - maven.compiler.target: 17 (wersja Java do wykonania)
      - project.build.sourceEncoding: UTF-8 (kodowanie kodu Ÿród³owego)
      - junit.jupiter.version: 5.10.0 (wersja JUnit Jupiter)
    - **Wa¿na logika:** W³aœciwoœci s¹ u¿ywane przez inne pluginy i zadania Maven do konfigurowania ich zachowania.
  - [Section/Task 3: Deklaracja zale¿noœci](#sectiontask-3-deklaracja-zale¿noœci)
    - **Opis:** Wymienia zale¿noœci wymagane przez projekt, w tym Mockito, AssertJ i JUnit Jupiter.
    - **Parametry:** 
      - groupId: unikalny identyfikator dla zale¿noœci
      - artifactId: nazwa zale¿noœci
      - version: wersja zale¿noœci
      - scope: test (wskazuje, ¿e zale¿noœæ jest potrzebna tylko do testów)
    - **Wa¿na logika:** Zale¿noœci s¹ u¿ywane przez Maven do rozwi¹zywania i zarz¹dzania zale¿noœciami projektu podczas procesu budowania.
  - [Section/Task 4: Konfiguracja budowania](#sectiontask-4-konfiguracja-budowania)
    - **Opis:** Konfiguruje plugin Maven Surefire do wykonywania przypadków testowych.
    - **Parametry:** 
      - groupId: org.apache.maven.plugins (identyfikator dla pluginu)
      - artifactId: maven-surefire-plugin (nazwa pluginu)
      - version: 3.0.0 (wersja pluginu)
    - **Wa¿na logika:** Plugin jest u¿ywany do wykonywania przypadków testowych zdefiniowanych w projekcie.
- [Language Version](#language-version)
- [Dependency Versions](#dependency-versions)
- [Pseudo Code](#pseudo-code)
- [Dependencies and Plugins Equivalents](#dependencies-and-plugins-equivalents)

## Overview
Podany skrypt budowania jest plikiem `pom.xml` narzêdzia Maven, który definiuje metadane projektu, zale¿noœci i konfiguracjê budowania dla projektu Java o nazwie "dummy-java-project". Skrypt ustawia wersjê kompilatora na Java 17, zawiera zale¿noœci testowe takie jak Mockito, AssertJ i JUnit Jupiter oraz konfiguruje plugin Maven Surefire do wykonywania testów.

## Build Tool
Maven

## Script/File Name
pom.xml

## Detailed Documentation
### Section/Task 1: Deklaracja projektu
**Opis:** Definiuje podstawowe informacje o projekcie, takie jak identyfikator grupy, identyfikator artefaktu i wersjê.
**Parametry:** 
- groupId: org.example (unikalny identyfikator dla projektu)
- artifactId: dummy-java-project (nazwa projektu)
- version: 1.0-SNAPSHOT (wersja projektu)
**Wa¿na logika:** Wersja modelu jest ustawiona na 4.0.0, co okreœla wersjê schematu XSD POM Maven.

### Section/Task 2: Konfiguracja w³aœciwoœci
**Opis:** Ustawia ró¿ne w³aœciwoœci dla procesu budowania, takie jak wersje kompilatora Java i wersja JUnit Jupiter.
**Parametry:** 
- maven.compiler.source: 17 (wersja Java do kompilacji)
- maven.compiler.target: 17 (wersja Java do wykonania)
- project.build.sourceEncoding: UTF-8 (kodowanie kodu Ÿród³owego)
- junit.jupiter.version: 5.10.0 (wersja JUnit Jupiter)
**Wa¿na logika:** W³aœciwoœci s¹ u¿ywane przez inne pluginy i zadania Maven do konfigurowania ich zachowania.

### Section/Task 3: Deklaracja zale¿noœci
**Opis:** Wymienia zale¿noœci wymagane przez projekt, w tym Mockito, AssertJ i JUnit Jupiter.
**Parametry:** 
- groupId: unikalny identyfikator dla zale¿noœci
- artifactId: nazwa zale¿noœci
- version: wersja zale¿noœci
- scope: test (wskazuje, ¿e zale¿noœæ jest potrzebna tylko do testów)
**Wa¿na logika:** Zale¿noœci s¹ u¿ywane przez Maven do rozwi¹zywania i zarz¹dzania zale¿noœciami projektu podczas procesu budowania.

### Section/Task 4: Konfiguracja budowania
**Opis:** Konfiguruje plugin Maven Surefire do wykonywania przypadków testowych.
**Parametry:** 
- groupId: org.apache.maven.plugins (identyfikator dla pluginu)
- artifactId: maven-surefire-plugin (nazwa pluginu)
- version: 3.0.0 (wersja pluginu)
**Wa¿na logika:** Plugin jest u¿ywany do wykonywania przypadków testowych zdefiniowanych w projekcie.

## Language Version
Java 17

## Dependency Versions
- Mockito: 5.6.0
- AssertJ: 3.24.2
- JUnit Jupiter: 5.10.0
- Maven Surefire Plugin: 3.0.0

## Pseudo Code
```plaintext
1. Parsuj plik pom.xml
2. Ustaw metadane projektu (groupId, artifactId, version)
3. Ustaw w³aœciwoœci kompilatora (wersje Ÿród³owe i docelowe)
4. Ustaw wersjê JUnit Jupiter
5. Dodaj zale¿noœci:
   a. Mockito (zakres testowy)
   b. AssertJ (zakres testowy)
   c. JUnit Jupiter Engine (zakres testowy)
   d. JUnit Jupiter API (zakres testowy)
   e. Mockito JUnit Jupiter (zakres testowy)
6. Skonfiguruj plugin Maven Surefire:
   a. Ustaw identyfikator grupy i artefaktu
   b. Ustaw wersjê pluginu
7. Buduj projekt za pomoc¹ Maven, rozwi¹zuj¹c i zarz¹dzaj¹c zale¿noœciami w razie potrzeby
8. Wykonaj przypadki testowe za pomoc¹ skonfigurowanego pluginu Maven Surefire
```

## Dependencies and Plugins Equivalents
- Maven Surefire Plugin (https://maven.apache.org/plugins/maven-surefire-plugin/) odpowiednik w Gradle: JUnit Plugin (https://plugins.gradle.org/plugin/org.junit.jupiter)
- Mockito (https://mockito.org/) odpowiednik w Gradle: @Mockito (https://www.gradle.org/plugins/organization.gradleplugsins.mockito)
- AssertJ (https://assertj.org/) odpowiednik w Gradle: AssertJ Plugin (https://plugins.gradle.org/plugin/org.assertj)