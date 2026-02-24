![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Dokumentacja ogólna dla pakietu example
Pakiet `example` zawiera dwie główne klasy, `Client` i `Service`, które współpracują w celu generowania spersonalizowanych powitań na podstawie długości wprowadzonego imienia. Klasa `Client` interaktywnie komunikuje się z obiektem `Service`, aby określić, czy długość imienia jest parzysta czy nieparzysta i odpowiednio formatuje powitanie.

## Spis treści
- [Client.md](Client.md)
  - **Opis:** Klasa `Client` interaktywnie komunikuje się z obiektem `Service` w celu generowania spersonalizowanych powitań na podstawie długości wprowadzonego imienia. Zapewnia, że wprowadzone imię nie jest null ani puste i deleguje sprawdzenie parzystości długości imienia do obiektu `Service`. W zależności od wyniku formatuje powitanie wielkimi literami, jeśli długość imienia jest parzysta, lub pozostawia je bez zmian, jeśli długość imienia jest nieparzysta.
- [Service.md](Service.md)
  - **Opis:** Klasa `Service` zapewnia dwie metody: `isEven(int input)` do sprawdzenia, czy liczba całkowita jest parzysta oraz `highComplexityMethod(int a, int b, int c)` do wyświetlania stwierdzeń na podstawie znaków trzech liczb całkowitych. Wspomaga klasę `Client` w określeniu, czy długość imienia jest parzysta czy nieparzysta.
```