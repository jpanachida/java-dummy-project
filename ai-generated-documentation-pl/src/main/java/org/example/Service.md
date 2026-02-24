![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Capgemini Logo
![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistością.

---

1. Przegląd
Dostarczony kod Java definiuje klasę `Service` z dwiema metodami: `isEven(int input)` i `highComplexityMethod(int a, int b, int c)`. Metoda `isEven` sprawdza, czy liczba całkowita jest parzysta, natomiast metoda `highComplexityMethod` wyświetla komunikaty na podstawie znaków trzech liczb całkowitych.

2. Nazwa pakietu/modułu
```java
package org.example;
```
Kod należy do pakietu `org.example`.

3. Nazwa klasy/pliku
```java
public class Service
```
Klasa nazywa się `Service`, a plik również nazywa się `Service.java`.

4. Szczegółowa dokumentacja
### Funkcja/Metoda 1: isEven(int input)
- Opis: Sprawdza, czy podana liczba całkowita jest parzysta.
- Parametry:
  - `int input`: Liczba całkowita do sprawdzenia.
- Wartości zwracane:
  - `boolean`: `true`, jeśli input jest parzysty, w przeciwnym razie `false`.
- Ważna logika: Metoda używa operatora modulo (`%`) do sprawdzenia, czy reszta z dzielenia przez 2 wynosi 0.

### Funkcja/Metoda 2: highComplexityMethod(int a, int b, int c)
- Opis: Wyświetla komunikaty na podstawie znaków trzech liczb całkowitych.
- Parametry:
  - `int a`, `int b`, `int c`: Trzy liczby całkowite do sprawdzenia.
- Wartości zwracane: Brak
- Ważna logika: Metoda używa zagnieżdżonych instrukcji if-else do określenia znaku każdej liczby i wyświetla odpowiednie komunikaty.

5. Pseudokod
```java
// Klasa: Service

// Metoda: isEven(int input)
  1. Sprawdź, czy input jest parzysty, używając operatora modulo
     - Jeśli input % 2 == 0, zwróć true
     - W przeciwnym razie zwróć false

// Metoda: highComplexityMethod(int a, int b, int c)
  1. Sprawdź znak liczby 'a'
     - Jeśli a jest dodatnie, wydrukuj "a jest dodatnie"
     - W przeciwnym razie wydrukuj "a jest niedodatnie"
  2. Sprawdź znak liczby 'b'
     - Jeśli b jest dodatnie, wydrukuj "b jest dodatnie"
     - W przeciwnym razie wydrukuj "b jest niedodatnie"
  3. Sprawdź znak liczby 'c'
     - Jeśli c jest dodatnie, wydrukuj "c jest dodatnie"
     - W przeciwnym razie wydrukuj "c jest niedodatnie"
```