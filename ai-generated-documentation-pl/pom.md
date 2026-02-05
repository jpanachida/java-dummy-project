![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Uczy? to rzeczywisto?ci?.

---

1. Przegl?d
Dostarczony skrypt budowania to plik Maven `pom.xml` dla projektu Java o nazwie "dummy-java-project" z grupy "org.example". Skrypt konfiguruje zale?no?ci projektu, ustawienia kompilatora i framework testowy. Wykorzystuje JUnit 5 jako framework testowy wraz z bibliotekami Mockito i AssertJ.
2. Narz?dzie budowania
Maven (Apache Maven)
3. Nazwa skryptu/pliku
`pom.xml`
4. Dokumentacja szczegó?owa
### Sekcja/Zadanie 1: Konfiguracja projektu
- Opis: Definiuje podstawowe informacje o projekcie, takie jak identyfikator grupy, identyfikator artefaktu i wersj?.
- Parametry:
  - `groupId` (String): Unikalny identyfikator projektu w repozytorium.
  - `artifactId` (String): Nazwa projektu.
  - `version` (String): Wersja projektu.
- Wa?na logika: Brak

### Sekcja/Zadanie 2: Konfiguracja w?a?ciwo?ci
- Opis: Ustawia ró?ne w?a?ciwo?ci dla procesu budowania, takie jak wersje kompilatora Java (?ród?o i cel) oraz kodowanie UTF-8.
- Parametry:
  - `maven.compiler.source` (Integer): Wersja ?ród?owa kompilatora Java.
  - `maven.compiler.target` (Integer): Docelowa wersja kompilatora Java.
  - `project.build.sourceEncoding` (String): Kodowanie znaków dla plików ?ród?owych.
- Wa?na logika: U?ywa JDK 17 jako wersji kompilatora.

### Sekcja/Zadanie 3: Zarz?dzanie zale?no?ciami
- Opis: Deklaruje zale?no?ci wymagane przez projekt, w tym Mockito, AssertJ i JUnit 5.
- Parametry:
  - `groupId` (String): Unikalny identyfikator zale?no?ci w repozytorium.
  - `artifactId` (String): Nazwa zale?no?ci.
  - `version` (String): Wersja zale?no?ci.
  - `scope` (String): Zakres zale?no?ci (np. kompilacja, test).
- Wa?na logika: U?ywa Mockito 5.6.0 i AssertJ 3.24.2 do testów wraz z JUnit 5.10.0 jako frameworkiem testowym.

### Sekcja/Zadanie 4: Konfiguracja budowania
- Opis: Konfiguruje proces budowania, w tym plugin testowy (Maven Surefire Plugin).
- Parametry:
  - `groupId` (String): Unikalny identyfikator pluginu w repozytorium.
  - `artifactId` (String): Nazwa pluginu.
  - `version` (String): Wersja pluginu.
- Wa?na logika: U?ywa Maven Surefire Plugin 3.0.0 do testów.
5. Wersja j?zyka
Java 17
6. Wersje zale?no?ci
- Mockito: 5.6.0
- AssertJ: 3.24.2
- JUnit 5: 5.10.0
- Maven Surefire Plugin: 3.0.0
7. Pseudokod
```plaintext
/*
 * Skrypt budowania pom.xml
 */

// Definiowanie informacji o projekcie
groupId = "org.example"
artifactId = "dummy-java-project"
version = "1.0-SNAPSHOT"

// Ustawianie w?a?ciwo?ci budowania
compiler_source_version = 17
compiler_target_version = 17
source_encoding = "UTF-8"

// Dodawanie zale?no?ci
add_dependency(groupId="org.mockito", artifactId="mockito-core", version="5.6.0", scope="test")
add_dependency(groupId="org.assertj", artifactId="assertj-core", version="3.24.2", scope="test")
add_dependency(groupId="org.junit.jupiter", artifactId="junit-jupiter-engine", version="5.10.0", scope="test")
add_dependency(groupId="org.junit.jupiter", artifactId="junit-jupiter-api", version="5.10.0", scope="test")
add_dependency(groupId="org.mockito", artifactId="mockito-junit-jupiter", version="5.6.0", scope="test")

// Konfigurowanie pluginów budowania
add_plugin(groupId="org.apache.maven.plugins", artifactId="maven-surefire-plugin", version="3.0.0")
```
8. Odpowiedniki zale?no?ci i pluginów w innych narz?dziach
- Maven Surefire Plugin (3.0.0) odpowiednik w Gradle: `testingImplementation "org.junit.jupiter:junit-jupiter-engine:5.10.0"`
- Mockito (5.6.0) odpowiednik w npm: `npm install --save-dev @mocks/to-json`
- AssertJ (3.24.2) odpowiednik w npm: `npm install --save-dev assertj-softassertions`