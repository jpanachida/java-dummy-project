![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

## Dokumentacja ogólna dla pakietu example
Pakiet `example` zawiera dwie kluczowe klasy: `Client` i `Service`, które współpracują w celu dostarczenia spersonalizowanych powitań oraz obsługi złożonych operacji na liczbach całkowitych. Klasa `Client` odpowiada za komunikację z usługą (`Service`) i generowanie powitań, podczas gdy klasa `Service` dostarcza metody do sprawdzania parzystości liczb oraz drukowania komunikatów na podstawie wartości trzech liczb całkowitych. Pakiet jest zaprojektowany z myślą o prostocie i elastyczności, umożliwiając łatwe rozszerzanie funkcjonalności.

## Spis treści
- [Client.md](Client.md)
  - **Opis:** Dokumentacja klasy `Client`, która reprezentuje klienta komunikującego się z usługą w celu uzyskania spersonalizowanego powitania. Klasa zawiera metodę `greeting` generującą powitanie na podstawie długości nazwy oraz konstruktor inicjalizujący instancję klienta z podaną usługą.
- [Service.md](Service.md)
  - **Opis:** Dokumentacja klasy `Service`, która zawiera metody `isEven` do sprawdzania parzystości liczb oraz `highComplexityMethod` drukującą komunikaty na podstawie wartości trzech liczb całkowitych. Klasa jest samowystarczalna i nie wymaga zewnętrznych zależności.
- [model/_general.md](model/_general.md)
  - **Opis:** Ogólna dokumentacja dla pakietów podrzędnych, przedstawiająca wspólne informacje i funkcjonalności odnoszące się do wszystkich pakietów podrzędnych w ramach pakietu `example`.