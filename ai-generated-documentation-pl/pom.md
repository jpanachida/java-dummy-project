![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
 1. Przegląd
Plik konfiguracyjny build jest projektem Maven o nazwie `dummy-java-project`. Plik ten definiuje strukturę, zależności i proces budowania dla projektu Java za pomocą narzędzi Maven. Głównym celem tego pliku jest kompilacja kodu źródłowego, zarządzanie zależnościami oraz uruchamianie testów przy użyciu pluginów Maven.

2. Narzędzie Budowania
- Maven: Popularne narzędzie automatyzacji budowania głównie dla projektów Java, które oferuje spójny sposób na budowanie, testowanie i pakowanie aplikacji.

3. Nazwa Pliku/Skryptu
- pom.xml: Główny plik konfiguracyjny dla projektów Maven.

4. Dokumentacja Szczegółowa
   - Sekcja 1 (Informacje o Projekcie)
     - Opis: Definiuje podstawowe informacje o projekcie, takie jak groupId, artifactId i version.
     - Parametry: Brak.
     - Logika ważna: Brak.
   - Sekcja 2 (Właściwości)
     - Opis: Ustawia właściwości dla różnych konfiguracji, takie jak wersje języka Java źródłowego i docelowego, JUnit Jupiter oraz kodowanie źródła projektu.
     - Parametry: maven.compiler.source, maven.compiler.target, project.build.sourceEncoding, junit.jupiter.version.
     - Logika ważna: Brak.
   - Sekcja 3 (Zależności)
     - Opis: Listuje wymagane zależności dla projektu, w tym biblioteki testowe, takie jak Mockito i AssertJ oraz JUnit Jupiter.
     - Parametry: groupId, artifactId, version, scope.
     - Logika ważna: Brak.
   - Sekcja 4 (Budowanie)
     - Opis: Konfiguruje proces budowania przy użyciu pluginów Maven, w tym pluginu Surefire dla uruchamiania testów.
     - Parametry: groupId, artifactId, version.
     - Logika ważna: Brak.

5. Wersja Języka
- Java 17: W tej konfiguracji język źródłowy i docelowy są ustawione na 17.

6. Wersje Zależności
- Mockito Core: 5.6.0
- AssertJ Core: 3.24.2
- JUnit Jupiter Engine: 5.10.0
- JUnit Jupiter API: 5.10.0
- Mockito JUnit Jupiter: 5.6.0

7. Pseudo Kod
   - Inicjalizacja projektu z podstawową informacją (groupId, artifactId i version)
   - Ustawia właściwości dla różnych konfiguracji, takie jak wersje języka Java źródłowego i docelowego, JUnit Jupiter oraz kodowanie źródła projektu.
   - Dodaje wymagane zależności dla projektu, w tym biblioteki testowe, takie jak Mockito i AssertJ, oraz JUnit Jupiter.
   - Konfiguruje proces budowania przy użyciu pluginów Maven, w tym pluginu Surefire dla uruchamiania testów.

8. Równoważniki Zależności i Pluginów
- Gradle:
  - Dla zarządzania zależnościami, użyj bloku `dependencies` w pliku build.gradle.
  - Dla uruchamiania testów, użyj pluginu JUnit platformy (junitPlatform) zamiast Surefire.
- npm:
  - Ten skrypt jest dla projektów Java i nieaplikowalny do projektów JavaScript lub innych języków zarządzanych przez npm.