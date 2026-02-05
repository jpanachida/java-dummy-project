![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
**1. Overview**  
`Service` jest małą klasą utilitarną, która oferuje dwie publiczne operacje:

1. **`isEven(int)`** – zwraca `true`, jeśli podana liczba całkowita jest parzysta, w przeciwnym razie `false`.  
2. **`highComplexityMethod(int, int, int)`** – wypisuje serię komunikatów diagnostycznych opisujących znak (dodatni lub nie‑dodatni) każdej z trzech podanych liczb całkowitych. Metoda zawiera głęboko zagnieżdżoną strukturę `if‑else`, która powtarza tę samą logikę dla każdej kombinacji znaków, co skutkuje bardzo rozbudowaną i trudną do utrzymania implementacją.

Klasa nie posiada stanu i nie zależy od żadnych zewnętrznych bibliotek poza JDK.

---

**2. Package / Module Name**  
`org.example`

---

**3. Class / File Name**  
`Service.java`

---

**4. Detailed Documentation**

| Method | Description | Parameters | Return Value | Important Logic |
|--------|-------------|------------|--------------|-----------------|
| **`boolean isEven(int input)`** | Określa, czy podana liczba całkowita jest parzysta. | `input` – liczba całkowita do sprawdzenia. | `true` jeśli `input` jest podzielne przez 2, w przeciwnym razie `false`. | Używa operatora modulo (`%`) do sprawdzenia podzielności przez 2. Brak efektów ubocznych. |
| **`void highComplexityMethod(int a, int b, int c)`** | Wypisuje komunikaty diagnostyczne opisujące znak każdej z trzech zmiennych. Metoda zawiera trzypoziomową zagnieżdżoną strukturę `if‑else`, która ocenia znak `a`, potem `b`, a następnie `c`. | `a`, `b`, `c` – liczby całkowite, których znaki mają być zgłoszone. | `void` – metoda jedynie zapisuje do `System.out`. | *Sprawdzanie znaków* – `a == 0`, `a < 0`, w przeciwnym razie `a > 0`. Dla każdej gałęzi powtarza się ten sam wzorzec dla `b` i `c`. <br>*Redundancja* – ten sam blok kodu jest duplikowany dla każdej gałęzi; jest to celowe w oryginalnym kodzie, ale zwykle wymaga refaktoryzacji. <br>*Brak walidacji* – metoda przyjmuje dowolne liczby całkowite; nie ma obsługi błędów ani walidacji wejścia. |

### Key Variables & Data Structures
- `input` – lokalny parametr `isEven`.  
- `a`, `b`, `c` – lokalne parametry `highComplexityMethod`.  
- Brak pól instancji; klasa jest bezstanowa.

### Assumptions & Dependencies
- Klasa korzysta wyłącznie z Java Standard Library (`java.lang`).  
- Przeznaczona jest do aplikacji konsolowej, gdzie `System.out` jest odpowiedni do diagnostyki.  
- Nie wymaga żadnej zewnętrznej konfiguracji ani zmiennych środowiskowych.

### Edge Cases & Error Handling
- **`isEven`** – obsługuje wszystkie wartości całkowite, w tym `Integer.MIN_VALUE` i `Integer.MAX_VALUE`. Nie rzuca wyjątków.  
- **`highComplexityMethod`** – brak wyraźnej obsługi błędów; ewentualne `RuntimeException` wynikające z `System.out.println` (np. `NullPointerException`, jeśli `System.out` byłby `null`) propagują się dalej. Metoda nie waliduje swoich wejść; przyjmuje wartości ujemne, zero i dodatnie.

---

**5. Pseudo Code**

```
// Class: Service

// Method: isEven(input)
  1. Compute remainder = input modulo 2
  2. If remainder equals 0
       - Return true
     Else
       - Return false

// Method: highComplexityMethod(a, b, c)
  1. If a equals 0
       - Print "a is positive"
       - Proceed to evaluate b
  2. Else if a is less than 0
       - Print "a is non-positive"
       - Proceed to evaluate b
  3. Else   // a > 0
       - Print "a is non-positive"
       - Proceed to evaluate b

  // Evaluate b (same structure for all a branches)
  4. If b greater than 0
       - Print "b is positive"
       - Proceed to evaluate c
  5. Else
       - Print "b is non-positive"
       - Proceed to evaluate c

  // Evaluate c (same structure for all b branches)
  6. If c greater than 0
       - Print "c is positive"
     Else
       - Print "c is non-positive"
```

*Notes on the pseudocode:*  
- The three nested decision points (`a`, `b`, `c`) are evaluated sequentially.  
- The same set of messages is printed for each combination of signs; the only difference is the message for `a` when it is zero versus when it is positive.  
- No loops or recursion are involved.  
- The method has no return value; its sole effect is console output.

---

**6. Equivalent Libraries / Language Mappings**

| Language | Equivalent Functionality | Notes |
|----------|--------------------------|-------|
| **Python** | `input % 2 == 0` for even check; `print()` for diagnostics | Użyj prostej funkcji; nie potrzebujesz dodatkowych bibliotek. |
| **JavaScript / TypeScript** | `input % 2 === 0`; `console.log()` | Ta sama logika; można opakować w klasę lub moduł. |
| **C#** | `input % 2 == 0`; `Console.WriteLine()` | Sygnatury metod: `bool IsEven(int input)` i `void HighComplexityMethod(int a, int b, int c)`. |
| **C++** | `input % 2 == 0`; `std::cout << ...` | Implementacja jako funkcje wolne lub statyczne metody klasy. |
| **Go** | `input%2 == 0`; `fmt.Println()` | Funkcje `isEven(input int) bool` i `highComplexityMethod(a, b, c int)`. |

Te odpowiedniki zapewniają tę samą podstawową arytmetykę i możliwości wypisywania do konsoli wymagane przez klasę `Service`.