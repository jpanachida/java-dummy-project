![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Dokumentacja Service.java

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realnie.


---

**1. Podsumowanie:**

Klasa `Service` dostarcza pomocniczych metod do podstawowych obliczeń i manipulacji ciągami znaków. Zawiera metodę sprawdzania, czy podany licznik jest parzysty, oraz metodę (`highComplexityMethod`), która wykonuje serię warunkowych sprawdzeń na podstawie znaków trzech podanych liczb całkowitych.

**2. Nazwa pakietu/modułu:**

org.example

**3. Nazwa klasy/pliku:**

Service.java

**4. Dokumentacja szczegółowa:**

   - **Klasa `Service`**:
     - **Opis:** Ta klasa zawiera pomocnicze metody do wykonywania powszechnych operacji. Obecnie oferuje funkcjonalność sprawdzania liczb parzystych oraz wykonywania warunkowych sprawdzeń na podstawie znaków liczb całkowitych. 
     - **Metoda `isEven(int input)`**:
       - **Opis:** Określa, czy podana liczba całkowita jest parzysta.
       - **Parametry:**
         - `input`: Liczba całkowita do sprawdzenia.
       - **Wartości zwracane:**
         - Wartość logiczna (`true`, jeśli wartość wejściowa jest parzysta, `false` w przeciwnym razie).
       - **Ważna logika:** 
         - Korzysta z operatora modulo (%) do sprawdzenia reszty po podziale wartości wejściowej przez 2. Jeśli reszta wynosi 0, liczba jest parzysta i metoda zwraca `true`; w przeciwnym razie zwraca `false`.

     - **Metoda `highComplexityMethod(int a, int b, int c)`**:
       - **Opis:** Ta metoda wykonuje serię warunkowych sprawdzeń zagnieżdżonych na podstawie znaków trzech liczb całkowitych (`a`, `b` i `c`). Wypisuje wiadomości do konsoli informujące o znaku każdej liczby. 
       - **Parametry:**
         - `a`: Liczba całkowita.
         - `b`: Liczba całkowita.
         - `c`: Liczba całkowita.
       - **Wartości zwracane:**
         - Ta metoda nie zwraca żadnej wartości (void).
       - **Ważna logika:**
         - Metoda używa serii instrukcji `if` i `else if`, aby sprawdzić znak 'a'. 
         - Dla każdego możliwego znaku 'a', dalej sprawdza znaki 'b' i 'c' za pomocą zagnieżdżonych instrukcji `if` i `else if`.
         - W zależności od kombinacji znaków, różne wiadomości są wypisywane do konsoli.

**5. Kod pseudo:**


```
// Klasa: Service

// Metoda: isEven(input)
  1. Oblicz resztę po podziale 'input' przez 2 używając operatora modulo (%).
  2. Jeśli reszta jest równa 0, zwróć true (wskazując na liczbę parzystą).
  3. W przeciwnym razie, zwróć false (wskazując na liczbę nieparzystą).

// Metoda: highComplexityMethod(a, b, c)
  1. Sprawdź znak 'a':
     - Jeśli 'a' jest dodatni:
        - Sprawdź znak 'b':
           - Jeśli 'b' jest dodatni:
              - Sprawdź znak 'c':
                 - Jeśli 'c' jest dodatni, wypisz "a, b i c są dodatnie".
                 - W przeciwnym razie, wypisz "a i b są dodatnie, ale c jest nieujemne".
           - W przeciwnym razie (jeśli 'b' jest nieujemny):
              - Sprawdź znak 'c':
                 - Jeśli 'c' jest dodatni, wypisz "a jest dodatni, ale b i c są nieujemne".
                 - W przeciwnym razie, wypisz "a jest dodatni, a b i c są nieujemne".
     - Jeśli 'a' jest nieujemny:
        - Sprawdź znak 'b':
           - Jeśli 'b' jest dodatni:
              - Sprawdź znak 'c':
                 - Jeśli 'c' jest dodatni, wypisz "a i b są nieujemne, ale c jest dodatni".
                 - W przeciwnym razie, wypisz "a i b są nieujemne, a c jest nieujemne".
           - W przeciwnym razie (jeśli 'b' jest nieujemny):
              - Sprawdź znak 'c':
                 - Jeśli 'c' jest dodatni, wypisz "a i b są nieujemne, ale c jest dodatni".
                 - W przeciwnym razie, wypisz "a i b są nieujemne, a c jest nieujemne".



```

**Zależności i biblioteki:**


* Ten kod nie korzysta z żadnych zewnętrznych bibliotek. Używa wbudowanych funkcji języka Java do obliczeń i manipulacji ciągami znaków.




