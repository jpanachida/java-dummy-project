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
  - Używa operatora modulo (`%`) do sprawdzenia, czy reszta z dzielenia przez 2 wynosi 0.

**Metoda: highComplexityMethod(int a, int b, int c)**
- **Opis**: Drukuje komunikaty na podstawie wartości trzech liczb całkowitych.
- **Parametry**:
  - `a` (int): Pierwsza liczba całkowita.
  - `b` (int): Druga liczba całkowita.
  - `c` (int): Trzecia liczba całkowita.
- **Zwracane Wartości**: Brak. Metoda nie zwraca żadnej wartości, ale drukuje komunikaty na konsoli.
- **Ważna Logika**:
  - Sprawdza wartość `a` i drukuje odpowiednie komunikaty dla `b` i `c`.
  - Używa zagnieżdżonych instrukcji warunkowych do obsługi różnych przypadków.

#### Kluczowe Zmienne i Struktury Danych
- Brak kluczowych zmiennych lub struktur danych poza parametrami metod.

#### Założenia i Zależności
- Kod zakłada, że wartości przekazywane do metod są liczbami całkowitymi.
- Metoda `highComplexityMethod` nie obsługuje wyjątków; zakłada, że dane wejściowe są poprawne.

### Pseudokod
```plaintext
// Klasa: Service

// Metoda: isEven(input)
  1. Sprawdź, czy input jest liczbą całkowitą
    - Jeśli nie, zwróć błąd (nieobsługiwane w oryginalnym kodzie)
  2. Oblicz resztę z dzielenia input przez 2
  3. Jeśli reszta wynosi 0, zwróć true
  4. W przeciwnym razie zwróć false

// Metoda: highComplexityMethod(a, b, c)
  1. Sprawdź wartość a
    - Jeśli a == 0, wykonaj kroki 2-3
    - Jeśli a < 0, wykonaj kroki 4-5
    - W przeciwnym razie (a > 0), wykonaj kroki 6-7
  2. Wydrukuj "a is positive"
    - Sprawdź wartość b
      - Jeśli b > 0, wykonaj kroki 3-4
      - W przeciwnym razie (b <= 0), wykonaj kroki 8-9
  3. Wydrukuj "b is positive"
    - Sprawdź wartość c
      - Jeśli c > 0, wydrukuj "c is positive"
      - W przeciwnym razie (c <= 0), wydrukuj "c is non-positive"
  4. Wydrukuj "b is non-positive"
    - Sprawdź wartość c
      - Jeśli c > 0, wydrukuj "c is positive"
      - W przeciwnym razie (c <= 0), wydrukuj "c is non-positive"
  5. Wydrukuj "a is non-positive"
    - Sprawdź wartość b
      - Jeśli b > 0, wykonaj kroki 6-7 (powtórzenie logiki dla b i c)
      - W przeciwnym razie (b <= 0), wykonaj kroki 8-9 (powtórzenie logiki dla b i c)
  6. (Powtórzenie logiki z kroków 3-4 dla przypadku a > 0)
  7. (Powtórzenie logiki z kroków 5-6 dla przypadku a > 0)
  8. Wydrukuj "b is non-positive"
    - Sprawdź wartość c
      - Jeśli c > 0, wydrukuj "c is positive"
      - W przeciwnym razie (c <= 0), wydrukuj "c is non-positive"
  9. (Powtórzenie logiki z kroków 4-5 dla przypadku b <= 0)
```

### Uwagi dotyczące Bezpieczeństwa
- Kod nie zawiera operacji związanych z bezpieczeństwem.
- Wszystkie dane wejściowe są zakładane jako poprawne liczby całkowite; brak obsługi wyjątków dla nieprawidłowych danych.

### Zależności i Biblioteki
- Brak zewnętrznych zależności lub bibliotek. Kod jest samowystarczalny.