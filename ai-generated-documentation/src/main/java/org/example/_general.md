![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

## Dokumentacja ogólna dla pakietu example

Pakiet `example` zawiera dwie kluczowe klasy: `Client` i `Service`, które współpracują w celu dostarczenia spersonalizowanych powitań oraz operacji na liczbach całkowitych. Klasa `Client` odpowiada za komunikację z usługą (`Service`) w celu uzyskania powitania, podczas gdy klasa `Service` implementuje metody do sprawdzania parzystości liczb oraz drukowania komunikatów na podstawie wartości liczb całkowitych. Pakiet jest przeznaczony do użytku w kontekstach, gdzie wymagana jest prosta logika biznesowa i interakcja między klientem a usługą.

## Spis treści
- [Client.md](Client.md)
  - **Opis:** Dokumentacja klasy `Client`, która reprezentuje klienta komunikującego się z usługą w celu uzyskania spersonalizowanego powitania. Zawiera opis metod `greeting` i konstruktora, a także szczegóły dotyczące logiki i zależności.
- [Service.md](Service.md)
  - **Opis:** Dokumentacja klasy `Service`, która zawiera metody do sprawdzania parzystości liczb (`isEven`) oraz drukowania komunikatów na podstawie wartości trzech liczb całkowitych (`highComplexityMethod`). Opisuje logikę, zależności i przypadki brzegowe.
- [model/_general.md](model/_general.md)
  - **Opis:** Ogólna dokumentacja dla pakietów podrzędnych w ramach pakietu `example`, przedstawiająca wspólne informacje i funkcjonalności odnoszące się do wszystkich pakietów podrzędnych.