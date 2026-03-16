![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---



![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczy? to rzeczywistym.

---

1. Przegl?d
Podany kod Java definiuje klas? `Service` z dwiema metodami: `isEven` i `highComplexityMethod`. Metoda `isEven` sprawdza, czy liczba ca?kowita jest parzysta, natomiast metoda `highComplexityMethod` wypisuje stwierdzenia na podstawie znaków trzech liczb ca?kowitych.

2. Nazwa pakietu/modu?u
```java
package org.example;
```
Kod nale?y do pakietu `org.example`.

3. Nazwa klasy/pliku
```java
public class Service
```
Klasa nosi nazw? `Service` i jest zdefiniowana w pliku `Service.java`.

4. Szczegó?owa dokumentacja

   - Funkcja/metoda 1: isEven
     - Opis: Sprawdza, czy podana liczba ca?kowita jest parzysta.
     - Parametry: `int input` - liczba ca?kowita do sprawdzenia.
     - Warto?ci zwracane: `boolean` - `true`, je?li input jest parzysty, `false` w przeciwnym razie.
     - Wa?na logika: Metoda u?ywa operatora modulo (`%`) do sprawdzenia, czy reszta z dzielenia inputu przez 2 wynosi 0.

   - Funkcja/metoda 2: highComplexityMethod
     - Opis: Wypisuje stwierdzenia na podstawie znaków trzech liczb ca?kowitych.
     - Parametry: `int a`, `int b`, `int c` - trzy liczby ca?kowite do sprawdzenia.
     - Warto?ci zwracane: Brak
     - Wa?na logika: Metoda u?ywa zagnie?d?onych instrukcji if-else do sprawdzenia znaków parametrów i wypisywania odpowiednich stwierdze?.

5. Pseudokod
```java
// Klasa: Service

// Metoda: isEven(int input)
  1. Sprawd?, czy input jest parzysty, u?ywaj?c operatora modulo.
  2. Zwró? true, je?li input jest parzysty, w przeciwnym razie zwró? false.

// Metoda: highComplexityMethod(int a, int b, int c)
  1. Sprawd? znak parametru a.
     - Je?li a jest 0, wypisz "a jest dodatnie".
       - Sprawd? znak parametru b.
         - Je?li b jest > 0, wypisz "b jest dodatnie".
           - Sprawd? znak parametru c.
             - Je?li c jest > 0, wypisz "c jest dodatnie".
             - W przeciwnym razie wypisz "c jest niedodatnie".
         - W przeciwnym razie wypisz "b jest niedodatnie".
           - Sprawd? znak parametru c.
             - Je?li c jest > 0, wypisz "c jest dodatnie".
             - W przeciwnym razie wypisz "c jest niedodatnie".
     - Je?li a < 0, wypisz "a jest niedodatnie".
       - Sprawd? znak parametru b.
         - Je?li b jest > 0, wypisz "b jest dodatnie".
           - Sprawd? znak parametru c.
             - Je?li c jest > 0, wypisz "c jest dodatnie".
             - W przeciwnym razie wypisz "c jest niedodatnie".
         - W przeciwnym razie wypisz "b jest niedodatnie".
           - Sprawd? znak parametru c.
             - Je?li c jest > 0, wypisz "c jest dodatnie".
             - W przeciwnym razie wypisz "c jest niedodatnie".
     - W przeciwnym razie wypisz "a jest dodatnie".
       - Sprawd? znak parametru b.
         - Je?li b jest > 0, wypisz "b jest dodatnie".
           - Sprawd? znak parametru c.
             - Je?li c jest > 0, wypisz "c jest dodatnie".
             - W przeciwnym razie wypisz "c jest niedodatnie".
         - W przeciwnym razie wypisz "b jest niedodatnie".
           - Sprawd? znak parametru c.
             - Je?li c jest > 0, wypisz "c jest dodatnie".
             - W przeciwnym razie wypisz "c jest niedodatnie".
```