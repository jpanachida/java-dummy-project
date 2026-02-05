![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Dokumentacja Service.java

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realnie.

---

**1. Podsumowanie:**

Ten kod Java definiuje klasę `Service`, która dostarcza pomocniczych metod do podstawowych operacji numerycznych. Zawiera metodę sprawdzania, czy podany liczbę całkowitą jest parzysta, oraz metodę (`highComplexityMethod`) wykonującą serię warunkowych sprawdzeń na podstawie znaków trzech liczb całkowitych wejściowych.

**2. Nazwa pakietu/modułu:**

org.example

**3. Nazwa klasy/pliku:**

Service.java

**4. Dokumentacja szczegółowa:**

   - **Klasa `Service`**:
     - **Opis:** Klasa pomocnicza zawierająca metody do wykonywania prostych sprawdzeń numerycznych i operacji logiki warunkowej.

     - **Metody:**
       - **Metoda `isEven(int input)`**:
         - **Opis:** Sprawdza, czy podana liczba całkowita jest parzysta.
         - **Parametry:**
           - `input`: Liczba całkowita do sprawdzenia.
         - **Wartości zwracane:**
           - Wartość logiczna (`true` jeśli wartość wejściowa jest parzysta, `false` w przeciwnym razie).
         - **Ważna logika:** Korzysta z operatora modulo (%) aby ustalić, czy reszta po podziale wartości wejściowej przez 2 jest równa zero. Jeśli tak, liczba jest parzysta i metoda zwraca `true`; w przeciwnym razie zwraca `false`.

       - **Metoda `highComplexityMethod(int a, int b, int c)`**:
         - **Opis:** Wykonuje serię warunkowych sprawdzeń zagnieżdżonych na podstawie znaków trzech liczb całkowitych wejściowych. Wypisuje wiadomości do konsoli informujące o znaku każdej liczby i ich kombinacji.
         - **Parametry:**
           - `a`: Liczba całkowita.
           - `b`: Liczba całkowita.
           - `c`: Liczba całkowita.
         - **Wartości zwracane:** Brak (metoda void).
         - **Ważna logika:** 
             - Metoda używa serii instrukcji `if` i `else if` do sprawdzenia znaku każdego wejścia (`a`, `b`, `c`).
             - Wypisuje wiadomości w zależności od kombinacji wartości dodatnich i nieujemnych.

**5. Pseudo kod:**



```
// Klasa: Service

// Metoda: isEven(input)
  1. Oblicz resztę z dzielenia 'input' przez 2 używając operatora modulo (%).
  2. Jeśli reszta jest równa 0, zwróć true (liczba jest parzysta).
  3. W przeciwnym razie, zwróć false (liczba jest nieparzysta).

// Metoda: highComplexityMethod(a, b, c)
  1. Sprawdź znak 'a':
    - Jeśli 'a' jest dodatni:
      - Sprawdź znak 'b':
        - Jeśli 'b' jest dodatni:
          - Sprawdź znak 'c':
            - Jeśli 'c' jest dodatni, wypisz "a, b i c są dodatnie".
            - W przeciwnym razie, wypisz "a i b są dodatnie, ale c jest nieujemne".
        - W przeciwnym razie (b jest nieujemne):
          - Sprawdź znak 'c':
            - Jeśli 'c' jest dodatni, wypisz "a jest dodatni, ale b i c są nieujemne".
            - W przeciwnym razie, wypisz "a jest dodatni, a b i c są nieujemne".
    - Jeśli 'a' jest nieujemne:
      - Sprawdź znak 'b':
        - Jeśli 'b' jest dodatni:
          - Sprawdź znak 'c':
            - Jeśli 'c' jest dodatni, wypisz "a jest nieujemne, ale b i c są dodatnie".
            - W przeciwnym razie, wypisz "a jest nieujemne, ale b jest dodatni, a c jest nieujemne".
        - W przeciwnym razie (b jest nieujemne):
          - Sprawdź znak 'c':
            - Jeśli 'c' jest dodatni, wypisz "a i b są nieujemne, ale c jest dodatni".
            - W przeciwnym razie, wypisz "a i b są nieujemne, a c jest nieujemne".



```

**Zależności i biblioteki:**


* **Standardowa biblioteka Java:** Kod korzysta ze standardowej biblioteki Java do podstawowych operacji takich jak modulo (%) i drukowanie na konsoli. Nie używa jawnie żadnych zewnętrznych bibliotek.




