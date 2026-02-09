![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

Oto przet?umaczone dokumentacja i pseudokod w j?zyku polskim, zgodnie z podanymi wytycznymi:

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczy? to rzeczywistym.

---

1. Przegl?d
Podany kod Java definiuje klas? `Service` z dwiema metodami: `isEven` i `highComplexityMethod`. Metoda `isEven` sprawdza, czy liczba ca?kowita jest parzysta, natomiast metoda `highComplexityMethod` wy?wietla komunikaty na podstawie znaków trzech liczb ca?kowitych (dodatnich, niedodatnich lub zerowych).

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

4. Szczegó?owa dokumentacja

   - Funkcja/metoda 1: isEven(int input)
     - Opis: Sprawdza, czy podana liczba ca?kowita jest parzysta.
     - Parametry: 
       - `input` (int): Liczba ca?kowita do sprawdzenia.
     - Warto?ci zwracane: 
       - boolean: Prawda, je?li input jest parzysty, w przeciwnym razie fa?sz.
     - Wa?na logika: Wykorzystuje operator modulo (`%`) do okre?lenia, czy input jest podzielny przez 2.

   - Funkcja/metoda 2: highComplexityMethod(int a, int b, int c)
     - Opis: Wy?wietla komunikaty na podstawie znaków trzech liczb ca?kowitych (dodatnich, niedodatnich lub zerowych).
     - Parametry: 
       - `a` (int): Pierwsza liczba ca?kowita.
       - `b` (int): Druga liczba ca?kowita.
       - `c` (int): Trzecia liczba ca?kowita.
     - Warto?ci zwracane: Brak
     - Wa?na logika: Wykorzystuje zagnie?d?one instrukcje if-else do sprawdzenia znaków liczb i wy?wietlenia odpowiednich komunikatów.

5. Pseudokod
```java
// Klasa: Service

// Metoda: isEven(int input)
  1. Sprawd?, czy input jest podzielny przez 2 za pomoc? operatora modulo.
  2. Zwró? prawd?, je?li input jest parzysty (input % 2 == 0), w przeciwnym razie zwró? fa?sz.

// Metoda: highComplexityMethod(int a, int b, int c)
  1. Sprawd? znak liczby 'a':
     - Je?li 'a' jest zero, wy?wietl "a jest dodatnie".
       - Sprawd? znak liczby 'b':
         - Je?li 'b' jest dodatnia, wy?wietl "b jest dodatnia".
           - Sprawd? znak liczby 'c':
             - Je?li 'c' jest dodatnia, wy?wietl "c jest dodatnia".
             - W przeciwnym razie wy?wietl "c jest niedodatnia".
         - W przeciwnym razie wy?wietl "b jest niedodatnia".
           - Sprawd? znak liczby 'c':
             - Je?li 'c' jest dodatnia, wy?wietl "c jest dodatnia".
             - W przeciwnym razie wy?wietl "c jest niedodatnia".
     - W przeciwnym razie (a jest ujemna), wy?wietl "a jest niedodatnia".
       - Sprawd? znak liczby 'b':
         - Je?li 'b' jest dodatnia, wy?wietl "b jest dodatnia".
           - Sprawd? znak liczby 'c':
             - Je?li 'c' jest dodatnia, wy?wietl "c jest dodatnia".
             - W przeciwnym razie wy?wietl "c jest niedodatnia".
         - W przeciwnym razie wy?wietl "b jest niedodatnia".
           - Sprawd? znak liczby 'c':
             - Je?li 'c' jest dodatnia, wy?wietl "c jest dodatnia".
             - W przeciwnym razie wy?wietl "c jest niedodatnia".
     - (a jest dodatnia), wy?wietl "a jest dodatnia".
       - Sprawd? znak liczby 'b':
         - Je?li 'b' jest dodatnia, wy?wietl "b jest dodatnia".
           - Sprawd? znak liczby 'c':
             - Je?li 'c' jest dodatnia, wy?wietl "c jest dodatnia".
             - W przeciwnym razie wy?wietl "c jest niedodatnia".
         - W przeciwnym razie wy?wietl "b jest niedodatnia".
           - Sprawd? znak liczby 'c':
             - Je?li 'c' jest dodatnia, wy?wietl "c jest dodatnia".
             - W przeciwnym razie wy?wietl "c jest niedodatnia".
```