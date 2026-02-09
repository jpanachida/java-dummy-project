![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

Oto przet?umaczone dokumentacja i pseudokod w j?zyku polskim, zgodnie z podanymi wytycznymi:

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczy? to realnym.

---

1. Przegl?d
Podany kod Java definiuje klas? `Service` z dwiema metodami: `isEven` i `highComplexityMethod`. Metoda `isEven` sprawdza, czy liczba ca?kowita jest parzysta, natomiast metoda `highComplexityMethod` wy?wietla komunikaty na podstawie znaków trzech liczb ca?kowitych (a, b, c).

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
     - Wa?na logika: U?ywa operatora modulo (`%`) do okre?lenia, czy input jest podzielny przez 2.

   - Funkcja/metoda 2: highComplexityMethod(int a, int b, int c)
     - Opis: Wy?wietla komunikaty na podstawie znaków trzech liczb ca?kowitych (a, b, c).
     - Parametry: 
       - `a` (int): Pierwsza liczba ca?kowita.
       - `b` (int): Druga liczba ca?kowita.
       - `c` (int): Trzecia liczba ca?kowita.
     - Warto?ci zwracane: Brak
     - Wa?na logika: U?ywa zagnie?d?onych instrukcji if-else do sprawdzenia znaków a, b i c oraz wy?wietlania odpowiednich komunikatów.

5. Pseudokod
```java
// Klasa: Service

// Metoda: isEven(int input)
  1. Sprawd?, czy input jest podzielny przez 2 za pomoc? operatora modulo.
  2. Zwró? prawda, je?li input jest parzysty (input % 2 == 0), w przeciwnym razie fa?sz.

// Metoda: highComplexityMethod(int a, int b, int c)
  1. Sprawd? znak 'a':
     - Je?li a jest równe 0, wy?wietl "a jest dodatnie".
       - Sprawd? znak 'b':
         - Je?li b jest wi?ksze od 0, wy?wietl "b jest dodatnie".
           - Sprawd? znak 'c':
             - Je?li c jest wi?ksze od 0, wy?wietl "c jest dodatnie".
             - W przeciwnym razie wy?wietl "c jest niedodatnie".
         - W przeciwnym razie wy?wietl "b jest niedodatnie".
           - Sprawd? znak 'c':
             - Je?li c jest wi?ksze od 0, wy?wietl "c jest dodatnie".
             - W przeciwnym razie wy?wietl "c jest niedodatnie".
     - Je?li a jest mniejsze od 0, wy?wietl "a jest niedodatnie".
       - Sprawd? znak 'b':
         - Je?li b jest wi?ksze od 0, wy?wietl "b jest dodatnie".
           - Sprawd? znak 'c':
             - Je?li c jest wi?ksze od 0, wy?wietl "c jest dodatnie".
             - W przeciwnym razie wy?wietl "c jest niedodatnie".
         - W przeciwnym razie wy?wietl "b jest niedodatnie".
           - Sprawd? znak 'c':
             - Je?li c jest wi?ksze od 0, wy?wietl "c jest dodatnie".
             - W przeciwnym razie wy?wietl "c jest niedodatnie".
     - W przeciwnym razie wy?wietl "a jest niedodatnie".
       - Sprawd? znak 'b':
         - Je?li b jest wi?ksze od 0, wy?wietl "b jest dodatnie".
           - Sprawd? znak 'c':
             - Je?li c jest wi?ksze od 0, wy?wietl "c jest dodatnie".
             - W przeciwnym razie wy?wietl "c jest niedodatnie".
         - W przeciwnym razie wy?wietl "b jest niedodatnie".
           - Sprawd? znak 'c':
             - Je?li c jest wi?ksze od 0, wy?wietl "c jest dodatnie".
             - W przeciwnym razie wy?wietl "c jest niedodatnie".
```