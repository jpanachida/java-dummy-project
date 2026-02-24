![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---


### Uczyñ to rzeczywistym.

---

1. Przegl¹d
Podany kod Java definiuje klasê `Service` z dwiema metodami: `isEven(int input)` i `highComplexityMethod(int a, int b, int c)`. Metoda `isEven` sprawdza, czy podana liczba ca³kowita jest parzysta, natomiast metoda `highComplexityMethod` wypisuje stwierdzenia na podstawie znaków trzech liczb ca³kowitych.

2. Nazwa pakietu/modu³u
`org.example`

3. Nazwa klasy/pliku
`Service.java`

4. Szczegó³owa dokumentacja
   - Funkcja/Metoda 1: isEven(int input)
     - Opis: Sprawdza, czy podana liczba ca³kowita jest parzysta.
     - Parametry: 
       - input: Liczba ca³kowita do sprawdzenia pod k¹tem parzystoœci.
     - Wartoœci zwracane: 
       - boolean: Prawda, jeœli input jest parzysty, w przeciwnym razie fa³sz.
     - Wa¿na logika: Metoda u¿ywa operatora modulo (`%`) do okreœlenia, czy input jest podzielny przez 2.
   - Funkcja/Metoda 2: highComplexityMethod(int a, int b, int c)
     - Opis: Wypisuje stwierdzenia na podstawie znaków trzech liczb ca³kowitych.
     - Parametry: 
       - a, b, c: Liczby ca³kowite do sprawdzenia pod k¹tem ich znaków.
     - Wartoœci zwracane: Brak
     - Wa¿na logika: Metoda u¿ywa zagnie¿d¿onych instrukcji if-else do wypisywania ró¿nych komunikatów w zale¿noœci od znaków wejœciowych liczb ca³kowitych.

5. Pseudokod
```python
// Klasa: Service

// Metoda: isEven(int input)
  1. SprawdŸ, czy input jest parzysty za pomoc¹ operatora modulo
     - Jeœli input % 2 == 0, zwróæ Prawda
     - W przeciwnym razie zwróæ Fa³sz

// Metoda: highComplexityMethod(int a, int b, int c)
  1. SprawdŸ znak 'a'
     - Jeœli a == 0, wypisz "a jest dodatnie"
       - SprawdŸ znak 'b'
         - Jeœli b > 0, wypisz "b jest dodatnie"
           - SprawdŸ znak 'c'
             - Jeœli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
         - W przeciwnym razie wypisz "b jest niedodatnie"
           - SprawdŸ znak 'c'
             - Jeœli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
     - W przeciwnym razie, jeœli a < 0, wypisz "a jest niedodatnie"
       - SprawdŸ znak 'b'
         - Jeœli b > 0, wypisz "b jest dodatnie"
           - SprawdŸ znak 'c'
             - Jeœli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
         - W przeciwnym razie wypisz "b jest niedodatnie"
           - SprawdŸ znak 'c'
             - Jeœli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
     - W przeciwnym razie wypisz "a jest niedodatnie"
       - SprawdŸ znak 'b'
         - Jeœli b > 0, wypisz "b jest dodatnie"
           - SprawdŸ znak 'c'
             - Jeœli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
         - W przeciwnym razie wypisz "b jest niedodatnie"
           - SprawdŸ znak 'c'
             - Jeœli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
```