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
- **Ważna Logika**: Używa operatora modulo (`%`) do sprawdzenia, czy reszta z dzielenia przez 2 wynosi 0.

**Metoda: highComplexityMethod(int a, int b, int c)**
- **Opis**: Drukuje komunikaty na podstawie wartości trzech liczb całkowitych.
- **Parametry**:
  - `a` (int): Pierwsza liczba.
  - `b` (int): Druga liczba.
  - `c` (int): Trzecia liczba.
- **Zwracane Wartości**: Brak.
- **Ważna Logika**: Używa zagnieżdżonych instrukcji warunkowych do drukowania komunikatów o znaku każdej liczby.

#### Kluczowe Zmienne i Struktury Danych
- `input` (int): Parametr wejściowy dla metody `isEven`.
- `a`, `b`, `c` (int): Parametry wejściowe dla metody `highComplexityMethod`.

#### Założenia i Zależności
- Metoda `isEven` zakłada, że parametr `input` jest liczbą całkowitą.
- Metoda `highComplexityMethod` nie obsługuje wartości ujemnych dla parametrów; zachowanie w takich przypadkach zależy od implementacji.

### Pseudokod
```plaintext
// Klasa: Service

// Metoda: isEven(input)
  1. Sprawdź, czy input jest liczbą całkowitą
    - Jeśli nie, rzuć wyjątek
  2. Oblicz resztę z dzielenia input przez 2
  3. Jeśli reszta wynosi 0, zwróć true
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
    - Else wydrukuj "a is non-positive"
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