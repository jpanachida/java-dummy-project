![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

Oto przetłumaczona dokumentacja zgodnie z podanymi wytycznymi:

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistym.

---

1. Przegląd
Podany kod Java definiuje klasę `Service` z dwiema metodami: `isEven` i `highComplexityMethod`. Metoda `isEven` sprawdza, czy podana liczba całkowita jest parzysta, natomiast metoda `highComplexityMethod` wypisuje stwierdzenia na podstawie znaków trzech podanych liczb całkowitych.

2. Nazwa pakietu/modułu
```java
package org.example;
```
Kod należy do pakietu `org.example`.

3. Nazwa klasy/pliku
```java
public class Service {
    // ...
}
```
Klasa nosi nazwę `Service` i jest zdefiniowana w pliku `Service.java`.

4. Dokumentacja szczegółowa
### Funkcja/Metoda 1: isEven
- Opis: Sprawdza, czy podana liczba całkowita jest parzysta.
- Parametry:
  - `input` (int): Liczba całkowita do sprawdzenia.
- Wartości zwracane:
  - boolean: Prawda, jeśli input jest parzysty, w przeciwnym razie fałsz.
- Ważna logika: Metoda używa operatora modulo (`%`) do sprawdzenia, czy reszta z dzielenia input przez 2 jest równa 0.

### Funkcja/Metoda 2: highComplexityMethod
- Opis: Wypisuje stwierdzenia na podstawie znaków trzech podanych liczb całkowitych.
- Parametry:
  - `a` (int): Pierwsza liczba.
  - `b` (int): Druga liczba.
  - `c` (int): Trzecia liczba.
- Wartości zwracane: Brak
- Ważna logika:
  1. Sprawdź znak `a` i wypisz odpowiednie stwierdzenia.
  2. Dla każdego przypadku `a`, sprawdź znak `b` i wypisz odpowiednie stwierdzenia.
  3. Dla każdej kombinacji `a` i `b`, sprawdź znak `c` i wypisz odpowiednie stwierdzenia.

5. Pseudokod
```java
// Klasa: Service

// Metoda: isEven(int input)
  1. Sprawdź, czy input % 2 == 0
     - Jeśli prawda, zwróć True
     - W przeciwnym razie zwróć False

// Metoda: highComplexityMethod(int a, int b, int c)
  1. Sprawdź znak a
     - Jeśli a == 0, wypisz "a jest dodatnie"
       - Sprawdź znak b
         - Jeśli b > 0, wypisz "b jest dodatnie"
           - Sprawdź znak c
             - Jeśli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
         - W przeciwnym razie wypisz "b jest niedodatnie"
           - Sprawdź znak c
             - Jeśli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
     - W przeciwnym razie, jeśli a < 0, wypisz "a jest ujemne"
       - Sprawdź znak b
         - Jeśli b > 0, wypisz "b jest dodatnie"
           - Sprawdź znak c
             - Jeśli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
         - W przeciwnym razie wypisz "b jest niedodatnie"
           - Sprawdź znak c
             - Jeśli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
     - W przeciwnym razie wypisz "a jest ujemne"
       - Sprawdź znak b
         - Jeśli b > 0, wypisz "b jest dodatnie"
           - Sprawdź znak c
             - Jeśli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
         - W przeciwnym razie wypisz "b jest niedodatnie"
           - Sprawdź znak c
             - Jeśli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
```