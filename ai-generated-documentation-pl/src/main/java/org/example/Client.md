![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Dokumentacja Client.java

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realnie.


---

**1. Podsumowanie:**

Ten kod Java definiuje klasę `Client`, która komunikuje się z obiektem `Service` w celu generowania powitań. Klient otrzymuje imię jako dane wejściowe i wykorzystuje usługę do sprawdzenia, czy długość imienia jest parzysta. W zależności od tego zwraca standardowe pozdrowienie lub wersję wielką litery tego powitania.

**2. Nazwa pakietu/modułu:**

org.example

**3. Nazwa klasy/pliku:**

Client.java

**4. Dokumentacja szczegółowa:**

   - **Klasa `Client`**:
     - **Opis:** Ta klasa zawiera logikę generowania powitań na podstawie podanego imienia i interakcji z obiektem `Service`.
     - **Pola:**
       - `service`: Prywatne pole typu `Service`, które przechowuje instancję usługi używanej do sprawdzania, czy liczba jest parzysta.

     - **Konstruktor `Client(Service service)`**:
       - **Opis:** Inicjalizuje nowy obiekt `Client` z podaną instancją `Service`.
       - **Parametry:**
         - `service`: Instancja klasy `Service`.
       - **Wartość zwracana:** Brak.

     - **Metoda `greeting(String name)`**:
       - **Opis:** Generuje ciąg powitania na podstawie podanego imienia i czy jego długość jest parzysta.
       - **Parametry:**
         - `name`: String reprezentujący imię, które ma być użyte w pozdrowieniu.
       - **Wartość zwracana:** Ciąg znaków zawierający wygenerowane powitanie, standardowe lub wielkie litery w zależności od długości imienia.
       - **Ważna logika:**
         - Najpierw sprawdza, czy podane `name` jest null lub puste. Jeśli tak, rzuca `IllegalArgumentException` z wiadomością "'name' nie może być null ani pustym".
         - Wywołuje metodę `isEven()` obiektu `service`, aby ustalić, czy długość `name` jest parzysta.
         - W zależności od wyniku formatuje ciąg powitania za pomocą interpolacji stringów i zwraca standardowe pozdrowienie lub jego wersję wielką literą.

**5. Pseudo kod:**


```
// Klasa: Client
// Metoda: greeting(String name)
  1. Sprawdź, czy 'name' jest null lub pusty:
    - Jeśli tak, rzuć `IllegalArgumentException` z wiadomością "'name' nie może być null ani pustym".
  2. Wywołaj metodę 'isEven()' obiektu 'service', przekazując długość 'name' jako argument wejściowy. 
  3. Zapisz wynik (prawda/fałsz) w zmiennej logicznej o nazwie 'even'.
  4. Utwórz ciąg powitania za pomocą interpolacji stringów z zmienną 'name': "Hello, %s".formatted(name).
  5. Jeśli 'even' jest prawdą:
    - Przekształć ciąg powitania na wielkie litery i zwróć go.
  6. W przeciwnym razie:
    - Zwróć oryginalny ciąg powitania. 



```

**Zależności i biblioteki:**


* **Service**: Ten kod zakłada istnienie klasy `Service` z metodą `isEven()`. W innych językach programowania można użyć odpowiednich bibliotek do operacji matematycznych lub sprawdzania wartości logicznych. Na przykład:
    * Java: Wbudowana biblioteka Math do sprawdzania parzystych liczb.
    * Python: Moduł `math` zawiera funkcje takie jak `mod`, aby sprawdzić liczby parzyste.
    * C++: Standardowa biblioteka zawiera operatorów i funkcji do operacji modulo i porównania.



