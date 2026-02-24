![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Uczyń to rzeczywistością.

---

## Dokumentacja ogólna dla pakietu example
Pakiet `example` składa się z dwóch głównych klas, `Client` i `Service`, które współpracują ze sobą w celu generowania spersonalizowanych powitań na podstawie długości wprowadzonego imienia. Klasa `Client` oddziałuje z obiektem `Service`, aby wykonać niezbędne sprawdzenia i formatowanie.

### Klasa Client
Klasa `Client` jest odpowiedzialna za generowanie spersonalizowanych powitań. W konstruktorze przyjmuje obiekt `Service`, który służy do delegowania sprawdzenia, czy długość imienia jest parzysta. Metoda `greeting` waliduje wprowadzone imię i formatuje powitanie odpowiednio. Jeśli długość imienia jest parzysta, powitanie zwracane jest wielkimi literami; w przeciwnym razie zwracane jest bez zmian.

### Klasa Service
Klasa `Service` udostępnia dwie metody: `isEven(int input)` i `highComplexityMethod(int a, int b, int c)`. Metoda `isEven` sprawdza, czy liczba całkowita jest parzysta, natomiast metoda `highComplexityMethod` wypisuje stwierdzenia na podstawie znaków trzech liczb całkowitych.

## Spis treści
- [Client.md](Client.md)
  - **Opis:** Klasa `Client` współdziała z obiektem `Service`, aby generować spersonalizowane powitania na podstawie długości wprowadzonego imienia. Zapewnia, że wprowadzone imię nie jest null ani puste i deleguje sprawdzenie, czy długość imienia jest parzysta, do obiektu `Service`. W zależności od wyniku formatuje powitanie jako wielkie litery, jeśli długość imienia jest parzysta, lub bez zmian, jeśli długość imienia jest nieparzysta.
- [Service.md](Service.md)
  - **Opis:** Klasa `Service` udostępnia metody do sprawdzania, czy liczba całkowita jest parzysta oraz wypisywania stwierdzeń na podstawie znaków trzech liczb całkowitych. Jest używana przez klasę `Client` do delegowania sprawdzenia, czy długość imienia jest parzysta.