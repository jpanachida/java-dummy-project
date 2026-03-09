![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---



![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistym.

---

1. Przegląd
Podany kod Java definiuje klasę `Service` z dwiema metodami: `isEven` i `highComplexityMethod`. Metoda `isEven` sprawdza, czy liczba całkowita jest parzysta, natomiast metoda `highComplexityMethod` wypisuje stwierdzenia na podstawie znaków trzech liczb całkowitych.

2. Nazwa pakietu/modułu
```java
package org.example;
```
Kod należy do pakietu `org.example`.

3. Nazwa klasy/pliku
```java
public class Service
```
Klasa nosi nazwę `Service` i jest zdefiniowana w pliku `Service.java`.

4. Szczegółowa dokumentacja

   - Funkcja/metoda 1: isEven
     - Opis: Sprawdza, czy podana liczba całkowita jest parzysta.
     - Parametry: `int input` - liczba całkowita do sprawdzenia.
     - Wartości zwracane: `boolean` - `true`, jeśli input jest parzysty, `false` w przeciwnym razie.
     - Ważna logika: Metoda używa operatora modulo (`%`) do sprawdzenia, czy reszta z dzielenia inputu przez 2 wynosi 0.

   - Funkcja/metoda 2: highComplexityMethod
     - Opis: Wypisuje stwierdzenia na podstawie znaków trzech liczb całkowitych.
     - Parametry: `int a`, `int b`, `int c` - trzy liczby całkowite do sprawdzenia.
     - Wartości zwracane: Brak
     - Ważna logika: Metoda używa zagnieżdżonych instrukcji if-else do sprawdzenia znaków parametrów i wypisywania odpowiednich stwierdzeń.

5. Pseudokod
```java
// Klasa: Service

// Metoda: isEven(int input)
  1. Sprawdź, czy input jest parzysty, używając operatora modulo.
  2. Zwróć true, jeśli input jest parzysty, w przeciwnym razie zwróć false.

// Metoda: highComplexityMethod(int a, int b, int c)
  1. Sprawdź znak parametru a.
     - Jeśli a jest 0, wypisz "a jest dodatnie".
       - Sprawdź znak parametru b.
         - Jeśli b jest > 0, wypisz "b jest dodatnie".
           - Sprawdź znak parametru c.
             - Jeśli c jest > 0, wypisz "c jest dodatnie".
             - W przeciwnym razie wypisz "c jest niedodatnie".
         - W przeciwnym razie wypisz "b jest niedodatnie".
           - Sprawdź znak parametru c.
             - Jeśli c jest > 0, wypisz "c jest dodatnie".
             - W przeciwnym razie wypisz "c jest niedodatnie".
     - Jeśli a < 0, wypisz "a jest niedodatnie".
       - Sprawdź znak parametru b.
         - Jeśli b jest > 0, wypisz "b jest dodatnie".
           - Sprawdź znak parametru c.
             - Jeśli c jest > 0, wypisz "c jest dodatnie".
             - W przeciwnym razie wypisz "c jest niedodatnie".
         - W przeciwnym razie wypisz "b jest niedodatnie".
           - Sprawdź znak parametru c.
             - Jeśli c jest > 0, wypisz "c jest dodatnie".
             - W przeciwnym razie wypisz "c jest niedodatnie".
     - W przeciwnym razie wypisz "a jest dodatnie".
       - Sprawdź znak parametru b.
         - Jeśli b jest > 0, wypisz "b jest dodatnie".
           - Sprawdź znak parametru c.
             - Jeśli c jest > 0, wypisz "c jest dodatnie".
             - W przeciwnym razie wypisz "c jest niedodatnie".
         - W przeciwnym razie wypisz "b jest niedodatnie".
           - Sprawdź znak parametru c.
             - Jeśli c jest > 0, wypisz "c jest dodatnie".
             - W przeciwnym razie wypisz "c jest niedodatnie".
```