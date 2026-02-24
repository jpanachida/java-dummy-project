![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Capgemini Logo
![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyñ to rzeczywistym

---

## Dokumentacja ogólna dla pakietu example
Pakiet `example` sk³ada siê z dwóch g³ównych klas, `Client` i `Service`, które wspó³pracuj¹ ze sob¹ w celu generowania spersonalizowanych powitañ na podstawie d³ugoœci wprowadzonego imienia. Klasa `Client` oddzia³uje z obiektem `Service`, aby okreœliæ, czy d³ugoœæ imienia jest parzysta czy nieparzysta, i odpowiednio formatuje powitanie - wielkimi literami, jeœli d³ugoœæ imienia jest parzysta, lub bez zmian, jeœli jest nieparzysta.
### Plik: Client.md
Podany kod Java definiuje klasê `Client`, która wspó³dzia³a z obiektem `Service` w celu generowania spersonalizowanych powitañ. Klasa `Client` zapewnia, ¿e wprowadzone imiê nie jest null ani puste i deleguje sprawdzenie parzystoœci d³ugoœci imienia do obiektu `Service`. W zale¿noœci od wyniku formatuje i zwraca powitanie wielkimi literami, jeœli d³ugoœæ imienia jest parzysta, lub bez zmian, jeœli jest nieparzysta.
### Plik: Service.md
Podany kod Java definiuje klasê `Service` z dwiema metodami: `isEven(int input)` i `highComplexityMethod(int a, int b, int c)`. Metoda `isEven` sprawdza, czy podana liczba ca³kowita jest parzysta, natomiast metoda `highComplexityMethod` wypisuje stwierdzenia na podstawie znaków trzech liczb ca³kowitych.

## Spis treœci
- [Client.md](Client.md)
  - **Opis:** Klasa `Client` wspó³dzia³a z obiektem `Service` w celu generowania spersonalizowanych powitañ na podstawie d³ugoœci wprowadzonego imienia. Zapewnia, ¿e wprowadzone imiê nie jest null ani puste i deleguje sprawdzenie parzystoœci d³ugoœci imienia do obiektu `Service`. W zale¿noœci od wyniku formatuje i zwraca powitanie wielkimi literami, jeœli d³ugoœæ imienia jest parzysta, lub bez zmian, jeœli jest nieparzysta.
- [Service.md](Service.md)
  - **Opis:** Klasa `Service` zapewnia dwie metody: `isEven(int input)` do sprawdzenia, czy podana liczba ca³kowita jest parzysta, oraz `highComplexityMethod(int a, int b, int c)` do wypisywania stwierdzeñ na podstawie znaków trzech liczb ca³kowitych.