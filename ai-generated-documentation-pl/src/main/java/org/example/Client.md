![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---


![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyñ to rzeczywistym.

---

1. Przegl¹d
Podany kod Java definiuje klasê `Client`, która wspó³dzia³a z obiektem `Service` w celu generowania spersonalizowanych powitañ na podstawie d³ugoœci wprowadzonego imienia. Klasa `Client` zapewnia, ¿e wprowadzone imiê nie jest null ani puste, a nastêpnie deleguje sprawdzenie parzystoœci d³ugoœci imienia do obiektu `Service`. W zale¿noœci od wyniku, formatuje i zwraca powitanie wielkimi literami, jeœli d³ugoœæ imienia jest parzysta, lub tak jak jest, jeœli d³ugoœæ imienia jest nieparzysta.

2. Nazwa pakietu/modu³u
`org.example`

3. Nazwa klasy/pliku
`Client.java`

4. Szczegó³owa dokumentacja
   - Funkcja/Metoda 1: Konstruktor Client
     - Opis: Inicjuje nowy egzemplarz klasy `Client` z obiektem `Service`.
     - Parametry: 
       - service: Obiekt `Service` u¿ywany do sprawdzania, czy d³ugoœæ imienia jest parzysta.
     - Wartoœci zwracane: Brak
     - Wa¿na logika: Konstruktor przechowuje podany obiekt `Service` w zmiennej instancyjnej do póŸniejszego u¿ycia.
   - Funkcja/Metoda 2: greeting(String name)
     - Opis: Generuje spersonalizowane powitanie na podstawie wprowadzonego imienia i jego d³ugoœci.
     - Parametry: 
       - name: Ci¹g znaków reprezentuj¹cy imiê, które ma zostaæ pozdrowione.
     - Wartoœci zwracane: 
       - Ci¹g znaków zawieraj¹cy spersonalizowane powitanie, albo wielkimi literami, albo tak jak jest.
     - Wa¿na logika:
       - Waliduje wprowadzone imiê, sprawdzaj¹c, czy nie jest null ani puste, rzuca wyj¹tek `IllegalArgumentException`, jeœli tak.
       - Sprawdza, czy d³ugoœæ imienia jest parzysta za pomoc¹ obiektu `Service`.
       - Formatuje ci¹g powitania i zwraca go wielkimi literami, jeœli d³ugoœæ imienia jest parzysta, w przeciwnym razie tak jak jest.

5. Pseudokod
```python
// Klasa: Client

// Metoda: Client(Service service)
  1. Zainicjuj zmienne
     - service: Przechowuje podany obiekt Service do póŸniejszego u¿ycia.

// Metoda: greeting(String name)
  1. SprawdŸ, czy nazwa jest wa¿na
     - Jeœli null lub puste, rzuæ wyj¹tek IllegalArgumentException
  2. Pobierz d³ugoœæ nazwy
  3. Deleguj sprawdzenie parzystej d³ugoœci do obiektu Service
     - Wywo³aj service.isEven() z d³ugoœci¹ imienia jako parametrem
  4. Sformatuj ci¹g powitania
     - U¿yj String.formatted() do wstawienia imienia do szablonu powitania
  5. Okreœl format wyjœciowy na podstawie wyniku parzystoœci
     - Jeœli parzyste, przekonwertuj ci¹g powitania na wielkie litery
     - W przeciwnym razie pozostaw ci¹g powitania bez zmian
  6. Zwróæ sformatowany ci¹g powitania
```