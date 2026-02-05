![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realnie.

---

## Dokumentacja pliku pom.xml

**1. Podsumowanie:**

Plik `pom.xml` jest plikiem konfiguracyjnym narzędzia do budowania Maven. Definiuje strukturę, zależności i proces budowy projektu Java o nazwie "dummy-java-project".

**2. Narzędzie Budowy:** Maven

**3. Nazwa Skryptu/Pliku:** pom.xml

**4. Dokładna Dokumentacja:**

   - **Definicja Projektu:**
     - **Opis:** Definiuje podstawowe informacje o projekcie, w tym jego ID grupy (`org.example`), ID artefaktu (`dummy-java-project`) oraz wersję (`1.0-SNAPSHOT`).
     - **Parametry:** `groupId`, `artifactId`, `version`.
     - **Ważna Logika:** Te wartości służą do jednoznacznego identyfikowania projektu w repozytorium i do zarządzania zależnościami.

   - **Właściwości:**
     - **Opis:** Ustawia różne właściwości, które wpływają na proces budowy, takie jak wersje źródłowe i docelowe Java (`maven.compiler.source` i `maven.compiler.target`), kodowanie źródłowe (`project.build.sourceEncoding`) oraz wersje zależności (np. `junit.jupiter.version`).
     - **Parametry:** Nazwy właściwości i ich wartości.
     - **Ważna Logika:** Właściwości stanowią centralny sposób konfiguracji ustawień budowy i ułatwiają ich wielokrotne wykorzystanie w różnych częściach projektu.

   - **Zależności:**
     - **Opis:** Lista zewnętrznych bibliotek wymaganych przez projekt, w tym ich ID grupy, ID artefaktu, wersji oraz zakresu (np. `test` dla zależności testowych).
     - **Parametry:** `groupId`, `artifactId`, `version`, `scope`.
     - **Ważna Logika:** Zależności definiują zewnętrzne kody, na których opiera się Twój projekt. Maven automatycznie pobierane i zarządza tymi zależnościami podczas procesu budowy.

   - **Wtyczki Budowy:**
     - **Opis:** Określa wtyczki, które rozszerzają funkcjonalność Maven, takie jak uruchamianie testów (`maven-surefire-plugin`).
     - **Parametry:** ID grupy wtyczki, ID artefaktu, wersja.
     - **Ważna Logika:** Wtyczki dodają specyficzne możliwości do procesu budowy, umożliwiając wykonywanie zadań takich jak testowanie, generowanie kodu lub pakowanie.

**5. Wersja Języka:** Java 17 (określona przez `maven.compiler.source` i `maven.compiler.target`)

**6. Wersje Zależności:**
   - **mockito-core:** 5.6.0
   - **assertj-core:** 3.24.2
   - **junit-jupiter-engine:**  5.10.0 (określona przez `junit.jupiter.version`)
   - **junit-jupiter-api:** 5.10.0 (określona przez `junit.jupiter.version`)
   - **mockito-junit-jupiter:** 5.6.0
   - **maven-surefire-plugin:** 3.0.0

**7. Pseudo Kod:**


```
// Przygotowanie Projektu:
  1. Odczytaj plik 'pom.xml'.
  2. Wyodrębnij informacje o projekcie (groupId, artifactId, version).
  3. Zdefiniuj właściwości na podstawie wartości w sekcji 'properties'.
  4. Określ zależności z sekcji 'dependencies' oraz ich wersje.

// Zarządzanie Zależnościami:
  1. Pobierz każdą zależność podaną w sekcji 'dependencies' korzystając z repozytorium Maven Central lub innych skonfigurowanych repozytoriów.
  2. Zapisz pobrane zależności w lokalnym repozytorium do wykorzystania w przyszłości.

// Konfiguracja Budowy:
  1. Odczytaj wtyczki budowy z sekcji 'plugins'.
  2. Skonfiguruj ustawienia wtyczek na podstawie ich parametrów konfiguracji w 'pom.xml'.

// Faza Wykonania:
  1. Uruchom wtyczkę `maven-surefire-plugin` do uruchomienia testów jednostkowych zdefiniowanych w projekcie.
     - Zidentyfikuj klasy testowe i metody za pomocą adnotacji lub innych konwencji.
     - Uruchom testy i zebierz wyniki (sukces/porażka).
     - Wygeneruj raport testowy podsumowujący wynik wykonania.

// Wynik:
  1. Stwórz skompilowany plik JAR zawierający kod projektu.
  2. Wygeneruj raporty (np. raporty testowe) na podstawie wykonywania wtyczek.



```


**8. Ekwiwalenty Zależności i Wtyczek:**

* **Maven:** 
    - Maven to narzędzie do budowania projektów Java. Korzysta z plików `pom.xml` do konfiguracji.
    - **Gradle:** Podobne narzędzie do budowania z bardziej elastycznym zapisem skryptu budowy (używając Groovy lub Kotlin). Ekwiwalentem `pom.xml` w Gradle jest plik `build.gradle`.

* **Wtyczki:**
    - **maven-surefire-plugin:** Do uruchamiania testów jednostkowych w Maven.
        - **Gradle:** Zadanie `test` domyślnie uruchamia testy jednostkowe przy użyciu JUnit lub innych obsługiwanych ram. Możesz skonfigurować je dalej za pomocą wtyczek, takich jak `javaTest`.



