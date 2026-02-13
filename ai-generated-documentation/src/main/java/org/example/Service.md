![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Dokumentacja Kodu Źródłowego

#### Opis Ogólny
Klasa `Service` zawiera dwie metody: `isEven`, która sprawdza, czy liczba jest parzysta, oraz `highComplexityMethod`, która drukuje komunikaty na podstawie wartości trzech liczb całkowitych.

#### Nazwa Pakietu/Modułu
`org.example`

#### Nazwa Klasy/Pliku
`Service.java`

#### Szczegółowa Dokumentacja

**Metoda: isEven(int input)**
- **Opis**: Sprawdza, czy podana liczba całkowita jest parzysta.
- **Parametry**:
  - `input` (int): Liczba całkowita do sprawdzenia.
- **Zwracane Wartości**:
  - boolean: `true`, jeśli liczba jest parzysta; w przeciwnym razie `false`.
- **Ważna Logika**:
  - Używa operatora modulo (`%`) do sprawdzenia reszty z dzielenia przez 2.

**Metoda: highComplexityMethod(int a, int b, int c)**
- **Opis**: Drukuje komunikaty na podstawie wartości trzech liczb całkowitych, określając, czy są one dodatnie czy nie.
- **Parametry**:
  - `a` (int): Pierwsza liczba całkowita.
  - `b` (int): Druga liczba całkowita.
  - `c` (int): Trzecia liczba całkowita.
- **Zwracane Wartości**: Brak (metoda wypisuje komunikaty na konsolę).
- **Ważna Logika**:
  - Sprawdza wartość `a` i drukuje odpowiedni komunikat.
  - Następnie sprawdza wartość `b` i drukuje odpowiedni komunikat, niezależnie od wartości `a`.
  - Na końcu sprawdza wartość `c` i drukuje odpowiedni komunikat.

#### Kluczowe Zmienne i Struktury Danych
- Brak złożonych struktur danych; używane są proste zmienne typu int.

#### Założenia i Zależności
- Kod zakłada, że metoda `isEven` jest używana w kontekście, gdzie oczekiwana jest wartość logiczna (boolean).
- Metoda `highComplexityMethod` nie ma bezpośrednich zależności od zewnętrznych bibliotek poza standardowymi klasami Javy.

### Pseudokod
```plaintext
// Klasa: Service

// Metoda: isEven(input)
  1. Sprawdź, czy input jest liczbą całkowitą
    - Jeśli nie, zwróć błąd (nieobsługiwany przypadek w oryginalnym kodzie)
  2. Oblicz resztę z dzielenia input przez 2
  3. Jeśli reszta jest równa 0, zwróć true
  4. W przeciwnym razie zwróć false

// Metoda: highComplexityMethod(a, b, c)
  1. Sprawdź wartość a
    - Jeśli a == 0, wydrukuj "a is positive"
      - Sprawdź wartość b
        - Jeśli b > 0, wydrukuj "b is positive"
          - Sprawdź wartość c
            - Jeśli c > 0, wydrukuj "c is positive"
            - W przeciwnym razie wydrukuj "c is non-positive"
        - W przeciwnym razie wydrukuj "b is non-positive"
          - Sprawdź wartość c
            - Jeśli c > 0, wydrukuj "c is positive"
            - W przeciwnym razie wydrukuj "c is non-positive"
    - Else if a < 0, wydrukuj "a is non-positive"
      - Sprawdź wartość b
        - Jeśli b > 0, wydrukuj "b is positive"
          - Sprawdź wartość c
            - Jeśli c > 0, wydrukuj "c is positive"
            - W przeciwnym razie wydrukuj "c is non-positive"
        - W przeciwnym razie wydrukuj "b is non-positive"
          - Sprawdź wartość c
            - Jeśli c > 0, wydrukuj "c is positive"
            - W przeciwnym razie wydrukuj "c is non-positive"
    - Else (a == 0), wydrukuj "a is non-positive"
      - Sprawdź wartość b
        - Jeśli b > 0, wydrukuj "b is positive"
          - Sprawdź wartość c
            - Jeśli c > 0, wydrukuj "c is positive"
            - W przeciwnym razie wydrukuj "c is non-positive"
        - W przeciwnym razie wydrukuj "b is non-positive"
          - Sprawdź wartość c
            - Jeśli c > 0, wydrukuj "c is positive"
            - W przeciwnym razie wydrukuj "c is non-positive"
```

### Uwagi dotyczące Bezpieczeństwa
- Kod nie zawiera bezpośrednich operacji związanych z bezpieczeństwem.
- Wszystkie wartości wejściowe są traktowane jako liczby całkowite, co eliminuje ryzyko ataków związanych z formatowaniem danych wejściowych.

### Zależności i Biblioteki
- **isEven**: Metoda wykorzystuje podstawowe operacje arytmetyczne, nie wymaga dodatkowych bibliotek.
- **highComplexityMethod**: Wydruk na konsolę (`System.out.println`) jest częścią standardowej biblioteki Javy; odpowiednikiem w innych językach mogą być funkcje `print` lub `cout`.

### Przypadki Brzegowe i Obsługa Błędów
- **isEven**: Metoda nie obsługuje błędów wejściowych, zakładając, że `input` jest zawsze liczbą całkowitą. W praktyce można dodać walidację typu.
- **highComplexityMethod**: Kod nie zawiera mechanizmów obsługi błędów; wszystkie operacje są deterministyczne i nie generują wyjątków.