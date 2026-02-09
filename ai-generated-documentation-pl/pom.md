![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

Oto przet?umaczona dokumentacja w j?zyku polskim, zgodnie z podanymi wytycznymi:

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczy? to rzeczywisto?ci?.

---

1. Przegl?d
Dostarczony `pom.xml` jest skryptem budowania Maven dla projektu Java o nazwie "dummy-java-project" z grupy "org.example". Skrypt konfiguruje zale?no?ci projektu, ustawienia kompilatora i framework testowy. Wykorzystuje JUnit 5 jako framework testowy wraz z bibliotekami Mockito i AssertJ.

2. Narz?dzie budowania
Maven (Apache Maven)

3. Nazwa skryptu/pliku
`pom.xml` (Plik modelu projektu)

4. Dokumentacja szczegó?owa

   - Sekcja/Zadanie 1: Konfiguracja projektu
     - Opis: Definiuje podstawowe informacje o projekcie, takie jak identyfikator grupy, identyfikator artefaktu i wersj?.
     - Parametry: 
       - `groupId` (String): Unikalny identyfikator projektu w repozytorium.
       - `artifactId` (String): Nazwa projektu.
       - `version` (String): Numer wersji projektu.
     - Wa?na logika: Ustanawia podstaw? dla procesu budowania Maven.

   - Sekcja/Zadanie 2: Konfiguracja w?a?ciwo?ci
     - Opis: Konfiguruje ró?ne w?a?ciwo?ci budowania, takie jak wersje ?ród?owe i docelowe kompilatora Java oraz kodowanie UTF-8.
     - Parametry: 
       - `maven.compiler.source` (Integer): Wersja ?ród?owa kompilatora Java.
       - `maven.compiler.target` (Integer): Wersja docelowa kompilatora Java.
       - `project.build.sourceEncoding` (String): Kodowanie znaków dla plików ?ród?owych.
     - Wa?na logika: Zapewnia, ?e projekt jest budowany z odpowiedni? wersj? Javy i kodowaniem.

   - Sekcja/Zadanie 3: Zarz?dzanie zale?no?ciami
     - Opis: Deklaruje zale?no?ci wymagane przez projekt, w tym Mockito, AssertJ i JUnit 5.
     - Parametry: 
       - `groupId` (String): Unikalny identyfikator zale?no?ci w repozytorium.
       - `artifactId` (String): Nazwa zale?no?ci.
       - `version` (String): Numer wersji zale?no?ci.
       - `scope` (String): Zakres, w którym u?ywana jest zale?no?? (np. kompilacja, test).
     - Wa?na logika: Zarz?dza zale?no?ciami potrzebnymi do prawid?owego funkcjonowania projektu.

   - Sekcja/Zadanie 4: Konfiguracja budowania
     - Opis: Konfiguruje proces budowania Maven, w tym plugin testowy (SureFire).
     - Parametry: 
       - `groupId` (String): Unikalny identyfikator pluginu w repozytorium.
       - `artifactId` (String): Nazwa pluginu.
       - `version` (String): Numer wersji pluginu.
     - Wa?na logika: Zapewnia prawid?owe budowanie i testowanie projektu.

5. Wersja j?zyka
Java 17 (okre?lona przez `maven.compiler.source` i `maven.compiler.target`)

6. Wersje zale?no?ci
- Mockito Core: 5.6.0
- AssertJ Core: 3.24.2
- JUnit Jupiter Engine: 5.10.0
- JUnit Jupiter API: 5.10.0
- Mockito JUnit Jupiter: 5.6.0

7. Pseudokod
```plaintext
/* Skrypt budowania Maven dla "dummy-java-project" */

1. Zdefiniuj informacje o projekcie:
   - groupId: org.example
   - artifactId: dummy-java-project
   - version: 1.0-SNAPSHOT

2. Skonfiguruj w?a?ciwo?ci budowania:
   - kompilator ?ród?owy i docelowy: Java 17
   - kodowanie znaków ?ród?owych: UTF-8

3. Zadeklaruj zale?no?ci projektu:
   - Mockito Core (5.6.0, test)
   - AssertJ Core (3.24.2, test)
   - JUnit Jupiter Engine (5.10.0, test)
   - JUnit Jupiter API (5.10.0, test)
   - Mockito JUnit Jupiter (5.6.0, test)

4. Skonfiguruj pluginy budowania:
   - SureFire Plugin (3.0.0) do testów

5. Zbuduj projekt z okre?lon? konfiguracj? i zale?no?ciami.
6. Uruchom testy przy u?yciu skonfigurowanego pluginu SureFire.
```

8. Odpowiedniki zale?no?ci i pluginów
- Maven SureFire Plugin: Gradle Testing Base Plugin (dla JUnit)
- Mockito: EasyMock (Gradle), jest-mock (npm)
- AssertJ: Chai (npm), Shoulda (Ruby)