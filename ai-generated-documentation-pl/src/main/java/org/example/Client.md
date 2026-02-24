![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Dokumentacja Client.java

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realnie.


---

**1. Podsumowanie:**

Klasa `Client` demonstruje proste interakcje z usługą. Przyjmuje obiekt `Service` jako argument i oferuje metodę `greeting`, która generuje spersonalizowane powitanie na podstawie podanego imienia. Format powitania różni się w zależności od parzystości lub nieparzystości długości imienia.

**2. Nazwa pakietu/modułu:**

org.example

**3. Nazwa klasy/pliku:**

Client.java

**4. Dokumentacja szczegółowa:**

   - **Klasa `Client`**:
     - **Opis:** Ta klasa zawiera logikę klienta do interakcji z usługą. Zawiera odniesienie do obiektu `Service` i oferuje metodę generowania spersonalizowanych powitań.
     - **Konstruktor `Client(Service service)`**:
       - **Opis:** Inicjalizuje nowy obiekt `Client`, łącząc go z podanym obiektem `Service`.
       - **Parametry:**
         - `service`: Obiekt `Service` odpowiedzialny za obsługę parzystości/nieparzystości.
     - **Metoda `greeting(String name)`**:
       - **Opis:** Generuje spersonalizowane powitanie na podstawie podanego imienia `name`. Format powitania różni się w zależności od parzystości lub nieparzystości długości imienia.
       - **Parametry:**
         - `name`: String reprezentujący imię odbiorcy.
       - **Wartości zwracane:**
         - String zawierający wygenerowane powitanie, w formacie wielkim (jeśli długość imienia jest parzysta) lub małym (jeśli długość imienia jest nieparzysta).
       - **Ważna logika:**
         - Waliduje, czy podane `name` nie jest null ani puste. Jeśli tak, wyrzuca `IllegalArgumentException`.
         - Wywołuje metodę `isEven()` obiektu `Service`, aby określić, czy długość `name` jest parzysta.
         - Formatuje ciąg powitania za pomocą interpolacji stringów.
         - Zwraca sformatowane powitanie w formacie wielkim, jeśli długość imienia jest parzysta, w przeciwnym razie zwraca je w formacie małym.

**5. Kod pseudo:**


```
// Klasa: Client
// Metoda: greeting(name)

  1. Sprawdź, czy 'name' nie jest null ani pusty:
     - Jeśli tak, wyrzuć "IllegalArgumentException" z wiadomością "'name' musi być różny od null lub pustego".
  2. Wywołaj metodę 'isEven()' obiektu 'Service', przekazując długość 'name' jako argument. 
     - Zapisz wynik (prawda jeśli parzysta, fałsz jeśli nieparzysta) w zmiennej o nazwie 'isEven'.
  3. Sformatuj ciąg powitania za pomocą interpolacji stringów: "Witaj, %s" z zastąpieniem 'name'.
  4. Jeśli 'isEven' jest prawdą:
     - Przekształć sformatowane powitanie na wielkie litery i zwróć je.
  5. W przeciwnym razie (jeśli 'isEven' jest fałszem):
     - Zwróć sformatowane powitanie bez zmian. 


```



**Zależności i biblioteki:**

* Kod zakłada istnienie interfejsu lub klasy `Service` z metodą `isEven()`. To można zaimplementować przy użyciu różnych bibliotek w zależności od celu języka programowania. Na przykład:
    * **Java:** Brak konkretnej zależności bibliotecznej, ale możesz użyć wbudowanych funkcji Java do sprawdzania parzystości/nieparzystości.
    * **Python:** Możesz użyć funkcji `modf()` z modułu `math` do sprawdzenia, czy reszta długości podzielona przez 2 jest równa 0.



