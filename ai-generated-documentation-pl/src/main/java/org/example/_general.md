![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

Oto przetłumaczona dokumentacja zgodnie z podanymi wytycznymi:

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistym.

---

## Dokumentacja ogólna dla pakietu example
Pakiet `example` jest biblioteką Java zawierającą dwie główne klasy, `Client` i `Service`, które współpracują ze sobą w celu zapewnienia spersonalizowanych powitań na podstawie długości wprowadzonych imion. Klasa `Client` oddziałuje z obiektem `Service`, aby określić, czy długość nazwy jest parzysta lub nieparzysta i formatować powitanie odpowiednio.

## Spis treści
- [Client.md](Client.md)
  - **Opis:** Klasa `Client` oddziałuje z obiektem `Service`, aby generować spersonalizowane powitania na podstawie długości wprowadzonego imienia. Sprawdza, czy nazwa nie jest pusta lub null i określa, czy jej długość jest parzysta czy nieparzysta, zwracając powitanie wielkimi literami lub oryginalną wersją w zależności od wyniku.
- [Service.md](Service.md)
  - **Opis:** Klasa `Service` udostępnia dwie metody: `isEven`, aby sprawdzić, czy podana liczba całkowita jest parzysta oraz `highComplexityMethod`, która wypisuje stwierdzenia na podstawie znaków trzech wprowadzonych liczb całkowitych. Pomaga klasie `Client` określić format powitania.