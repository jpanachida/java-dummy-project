![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Dokumentacja Service.java

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realnie.


---

**1. Podsumowanie:**

Ten kod Java definiuje klasę `Service`, która dostarcza pomocniczych metod do podstawowych operacji matematycznych i logiki warunkowej. Zawiera metodę sprawdzania parzystości liczby oraz inną metodę z złożonymi zagnieżdżonymi instrukcjami warunkowymi. 

**2. Nazwa pakietu/modułu:**

org.example

**3. Nazwa klasy/pliku:**

Service.java

**4. Dokumentacja szczegółowa:**

   - **Klasa `Service`**:
     - **Opis:** Ta klasa zawiera pomocnicze metody do sprawdzania parzystości liczb i wykonywania złożonych operacji logicznych warunkowych.

     - **Metoda `isEven(int input)`**:
       - **Opis:** Określa, czy liczba całkowita jest parzysta.
       - **Parametry:**
         - `input`: Liczba całkowita do sprawdzenia.
       - **Wartość zwracana:** Wartość logiczna (`true`, jeśli wprowadzona wartość jest parzysta, `false` w przeciwnym razie).
       - **Ważna logika:** Korzysta z operatora modulo (`%`) aby sprawdzić, czy reszta z dzielenia `input` przez 2 jest równa zero. Jeśli tak, liczba jest parzysta i zwracany jest `true`; w przeciwnym razie zwracany jest `false`.

     - **Metoda `highComplexityMethod(int a, int b, int c)`**:
       - **Opis:** Wykonuje złożone operacje logiczne na podstawie znaków trzech liczb całkowitych. Wypisuje komunikaty do konsoli informujące o znaku każdej liczby i ich kombinacji.
       - **Parametry:**
         - `a`: Liczba całkowita.
         - `b`: Liczba całkowita.
         - `c`: Liczba całkowita.
       - **Wartość zwracana:** Brak (metoda bez wartości zwracanej).
       - **Ważna logika:** 
         - Korzysta z zagnieżdżonych instrukcji warunkowych `if-else` aby sprawdzić znaki `a`, `b` i `c`.
         - Wypisuje komunikaty na podstawie kombinacji wartości dodatnich i nieujemnych dla `a`, `b` i `c`.

**5. Pseudo kod:**



```
// Klasa: Service
// Metoda: isEven(int input)
  1. Oblicz resztę z dzielenia 'input' przez 2 używając operatora modulo (%).
  2. Jeśli reszta jest równa 0, zwróć true (liczba jest parzysta).
  3. W przeciwnym razie, zwróć false (liczba jest nieparzysta).

// Metoda: highComplexityMethod(int a, int b, int c)
  1. Sprawdź znak 'a':
    - Jeśli 'a' jest dodatni:
      - Sprawdź znak 'b':
        - Jeśli 'b' jest dodatni:
          - Sprawdź znak 'c':
            - Jeśli 'c' jest dodatni: Wypisz "a, b i c są dodatnie".
            - W przeciwnym razie: Wypisz "c jest nieujemne".
        - W przeciwnym razie: Wypisz "b jest nieujemne".
    - Jeśli 'a' jest nieujemne:
      - Sprawdź znak 'b':
        - Jeśli 'b' jest dodatni:
          - Sprawdź znak 'c':
            - Jeśli 'c' jest dodatni: Wypisz "a, b i c są dodatnie".
            - W przeciwnym razie: Wypisz "c jest nieujemne".
        - W przeciwnym razie: Wypisz "b jest nieujemne".



```

**Zależności i biblioteki:**


* **Brak**: Ten kod nie korzysta z żadnych zewnętrznych bibliotek. Funkcjonalność jest realizowana za pomocą wbudowanych funkcji języka Java. 




