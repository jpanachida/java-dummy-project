![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
`Client` jest prostą fasadą delegującą sprawdzenie liczby do implementacji `Service` i formatującą łańcuch powitania na podstawie wyniku. Waliduje nazwę wejściową, zapytuje usługę, aby ustalić, czy długość nazwy jest parzysta, i zwraca powitanie, które jest albo w normalnym formacie, albo w wielkich literach w zależności od tego sprawdzenia.

---

**2. Package / Module Name**  
`org.example`

---

**3. Class / File Name**  
`Client.java`

---

**4. Detailed Documentation**

| Method | Description | Parameters | Return Value | Important Logic |
|--------|-------------|------------|--------------|-----------------|
| **`Client(Service service)`** | Konstruktor, który przechowuje referencję do instancji `Service`. | `service` – obiekt implementujący interfejs `Service`. | Brak (konstruktor) | Konstruktor po prostu przypisuje przekazany `service` do prywatnego, finalnego pola. Nie przeprowadza żadnej walidacji. |
| **`String greeting(String name)`** | Generuje powitanie dla podanej `name`. Powitanie jest konwertowane na wielkie litery, jeśli długość `name` jest parzysta, w przeciwnym razie pozostaje niezmienione. | `name` – nazwa do przywitania. Musi być nie‑null i nie‑pusta. | `String` zawierający powitanie, w normalnym formacie lub w wielkich literach. | 1. **Walidacja wejścia** – rzuca `IllegalArgumentException`, jeśli `name` jest `null` lub pusta. 2. **Sprawdzenie parzystości** – wywołuje `service.isEven(name.length())`. 3. **Budowa powitania** – używa `String.formatted` do stworzenia `"Hello, %s"`. 4. **Transformacja wielkości liter** – jeśli długość jest parzysta, zwraca powitanie w wielkich literach; w przeciwnym razie zwraca niezmienione. |

### Key Variables & Data Structures
- `private final Service service;` – przechowuje zależność udostępniającą metodę `isEven(int)`.  
- `boolean even;` – tymczasowy flaga wskazująca, czy długość nazwy jest parzysta.  
- `String greeting;` – sformatowany łańcuch powitania przed ewentualną transformacją wielkości liter.

### Assumptions & Dependencies
- Interfejs `Service` (nie pokazany) musi udostępniać metodę `boolean isEven(int number)`.  
- Kod korzysta z funkcji JDK 17+ (`String.formatted`).  
- Nie używa żadnych zewnętrznych bibliotek; cała funkcjonalność pochodzi z JDK.

### Edge Cases & Error Handling
- **Null lub pusta nazwa** – natychmiast rzuca `IllegalArgumentException` z jasnym komunikatem.  
- **Implementacja usługi** – jeśli `service.isEven` rzuci wyjątek, propaguje go bezpośrednio (brak bloku catch).  
- **Długość nazwy zero** – uznawana za parzystą; powitanie zostanie zwrócone w wielkich literach.

---

**5. Pseudo Code**

```
// Klasa: Client

// Konstruktor: Client(service)
  1. Przechowaj przekazaną referencję do usługi w prywatnym polu.

// Metoda: greeting(name)
  1. Walidacja wejścia
     - Jeśli name jest null LUB name jest pusta
         - Rzuć IllegalArgumentException("'name' must not be null or empty")
  2. Określ, czy długość nazwy jest parzysta
     - Wywołaj service.isEven(długość name)
     - Przechowaj wynik w zmiennej 'even'
  3. Zbuduj łańcuch powitania
     - greeting = "Hello, " + name
  4. Zastosuj transformację wielkości liter w zależności od flagi even
     - Jeśli even jest true
         - Zwróć greeting przekształcone na wielkie litery
     - W przeciwnym razie
         - Zwróć greeting niezmienione
```

---

**6. Suggested Equivalent Libraries in Other Languages**

| Language | Equivalent Functionality | Notes |
|----------|--------------------------|-------|
| **Python** | `len(name)` i `name.isdigit()` dla sprawdzenia długości; `str.upper()` dla konwersji | Użyj wzorca wstrzykiwania zależności, aby przekazać obiekt usługi z metodą `is_even(number)`. |
| **JavaScript/TypeScript** | `name.length` i `name.trim().length > 0`; `toUpperCase()` | Usługa może być prostym obiektem z metodą `isEven(number)`. |
| **C#** | `name.Length`, `string.IsNullOrWhiteSpace(name)`; `ToUpper()` | Interfejs usługi z metodą `bool IsEven(int number)`. |
| **C++** | `name.size()`, `name.empty()`; `std::transform` z `toupper` | Usługa może być abstrakcyjną klasą bazową z wirtualną metodą `bool isEven(int)`. |

Te odpowiedniki zapewniają tę samą walidację, sprawdzanie długości i manipulację łańcuchami wymagane przez klasę `Client`.