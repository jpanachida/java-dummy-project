![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Uczy? to rzeczywistym.

---

1. Przegl?d
Podany kod Java definiuje klas? `Service` z dwiema metodami: `isEven` i `highComplexityMethod`. Metoda `isEven` sprawdza, czy podana liczba ca?kowita jest parzysta, natomiast metoda `highComplexityMethod` wypisuje komunikaty na podstawie znaków trzech podanych liczb ca?kowitych.

2. Nazwa pakietu/modu?u
```java
package org.example;
```
Kod nale?y do pakietu `org.example`.

3. Nazwa klasy/pliku
```java
public class Service {
    // ...
}
```
Klasa nazywa si? `Service` i jest zdefiniowana w pliku `Service.java`.

4. Dokumentacja szczegó?owa
### Funkcja/metoda 1: isEven
- Opis: Sprawdza, czy podana liczba ca?kowita jest parzysta.
- Parametry:
  - `input` (int): Liczba ca?kowita do sprawdzenia.
- Warto?ci zwracane:
  - boolean: Prawda, je?li liczba wej?ciowa jest parzysta, w przeciwnym razie fa?sz.
- Wa?na logika: Metoda u?ywa operatora modulo (`%`) do sprawdzenia, czy reszta z dzielenia liczby wej?ciowej przez 2 jest równa 0.

### Funkcja/metoda 2: highComplexityMethod
- Opis: Wypisuje komunikaty na podstawie znaków trzech podanych liczb ca?kowitych.
- Parametry:
  - `a` (int): Pierwsza liczba ca?kowita.
  - `b` (int): Druga liczba ca?kowita.
  - `c` (int): Trzecia liczba ca?kowita.
- Warto?ci zwracane: Brak
- Wa?na logika: Metoda u?ywa zagnie?d?onych instrukcji if-else do okre?lenia znaków podanych liczb i wypisania odpowiednich komunikatów.

5. Pseudokod
```java
// Klasa: Service

// Metoda: isEven(int input)
  1. Sprawd?, czy wej?ciowa liczba jest parzysta, u?ywaj?c operatora modulo (input % 2 == 0)
  2. Zwró? prawd?, je?li liczba jest parzysta, w przeciwnym razie zwró? fa?sz

// Metoda: highComplexityMethod(int a, int b, int c)
  1. Sprawd? znak 'a'
     - Je?li 'a' jest dodatnie, wypisz "a jest dodatnie"
     - W przeciwnym razie wypisz "a jest niedodatnie"
  2. Sprawd? znak 'b'
     - Je?li 'b' jest dodatnie, wypisz "b jest dodatnie"
     - W przeciwnym razie wypisz "b jest niedodatnie"
  3. Sprawd? znak 'c'
     - Je?li 'c' jest dodatnie, wypisz "c jest dodatnie"
     - W przeciwnym razie wypisz "c jest niedodatnie"
```