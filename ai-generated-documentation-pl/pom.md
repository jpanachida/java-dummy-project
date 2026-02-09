![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Uczy? to rzeczywistym.

---

1. Przegl?d
Dostarczony `pom.xml` to skrypt budowania Maven dla projektu Java o nazwie "dummy-java-project" z grupy "org.example". Skrypt konfiguruje zale?no?ci projektu, ustawienia kompilatora i framework testowy. Wykorzystuje JUnit 5 jako framework testowy wraz z bibliotekami Mockito i AssertJ.

2. Narz?dzie budowania
Maven (Apache Maven)

3. Nazwa skryptu/pliku
`pom.xml` (Plik modelu projektu)

4. Dokumentacja szczegó?owa

   - Sekcja/Zadanie 1: Konfiguracja projektu
     - Opis: Definiuje podstawowe informacje o projekcie, takie jak identyfikator grupy, identyfikator artefaktu i wersj?.
     - Parametry: Brak
     - Wa?na logika: Ustawia wersj? modelu projektu na 4.0.0, co okre?la struktur? i sk?adni? pliku POM.

   - Sekcja/Zadanie 2: Konfiguracja w?a?ciwo?ci
     - Opis: Konfiguruje ró?ne w?a?ciwo?ci dla procesu budowania, takie jak wersje ?ród?owe i docelowe kompilatora Java oraz kodowanie UTF-8 projektu.
     - Parametry:
       - `maven.compiler.source`: 17 (Java 17)
       - `maven.compiler.target`: 17 (Java 17)
       - `project.build.sourceEncoding`: UTF-8
     - Wa?na logika: Zapewnia, ?e skompilowany kod jest zgodny z Java 17 i u?ywa kodowania UTF-8.

   - Sekcja/Zadanie 3: Zarz?dzanie zale?no?ciami
     - Opis: Wymienia zale?no?ci wymagane przez projekt, w tym biblioteki Mockito, AssertJ i JUnit 5, wszystkie w zakresie testowym.
     - Parametry:
       - `mockito-core`: 5.6.0
       - `assertj-core`: 3.24.2
       - `junit-jupiter-engine`: 5.10.0
       - `junit-jupiter-api`: 5.10.0
       - `mockito-junit-jupiter`: 5.6.0
     - Wa?na logika: Zarz?dza wersjami frameworka testowego i powi?zanych bibliotek, aby zapewni? zgodno?? i prawid?owe dzia?anie.

   - Sekcja/Zadanie 4: Konfiguracja budowania
     - Opis: Konfiguruje wtyczk? Maven Surefire do testowania projektu.
     - Parametry:
       - `maven-surefire-plugin`: 3.0.0
     - Wa?na logika: Zapewnia, ?e testy projektu s? wykonywane przy u?yciu wtyczki Surefire.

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

1. Zdefiniuj struktur? projektu i wersj?:
   - groupId: org.example
   - artifactId: dummy-java-project
   - version: 1.0-SNAPSHOT
   - modelVersion: 4.0.0

2. Skonfiguruj ustawienia kompilatora:
   - source: Java 17
   - target: Java 17
   - encoding: UTF-8

3. Dodaj zale?no?ci do testowania:
   - Mockito Core (5.6.0)
   - AssertJ Core (3.24.2)
   - JUnit Jupiter Engine (5.10.0)
   - JUnit Jupiter API (5.10.0)
   - Mockito JUnit Jupiter (5.6.0)

4. Skonfiguruj testowanie za pomoc? wtyczki Maven Surefire:
   - plugin: maven-surefire-plugin (3.0.0)
```

8. Odpowiedniki zale?no?ci i wtyczek
- Wtyczka Maven Surefire: W Gradle u?yj wtyczki Test Implementation, w npm u?yj Jest lub Mocha
- JUnit 5: Dla Gradle u?yj org.junit.jupiter:junit-jupiter-engine; dla npm u?yj Jest lub Mocha z bibliotekami assert