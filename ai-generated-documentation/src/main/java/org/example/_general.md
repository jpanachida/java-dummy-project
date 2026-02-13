![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

## Dokumentacja ogólna dla pakietu example
Pakiet `example` zawiera dwie klasy, `Client` i `Service`, które współpracują w celu generowania spersonalizowanych powitań na podstawie długości nazwy. Klasa `Client` komunikuje się z usługą (`Service`) w celu uzyskania informacji o parzystości długości nazwy, a następnie formatuje powitanie odpowiednio do tego wyniku. Pakiet jest prosty, ale ilustruje podstawowe koncepcje programowania obiektowego i współpracy między klasami.

## Spis treści
- [Client.md](Client.md)
  - **Opis:** Dokumentacja klasy `Client`, która reprezentuje klienta komunikującego się z usługą w celu uzyskania spersonalizowanego powitania. Zawiera opis metod `greeting` i konstruktora, a także pseudokod ilustrujący logikę działania.
- [Service.md](Service.md)
  - **Opis:** Dokumentacja klasy `Service`, która dostarcza metody do sprawdzania parzystości liczby oraz drukowania komunikatów na podstawie wartości trzech liczb całkowitych. Zawiera opis metod `isEven` i `highComplexityMethod`, a także pseudokod dla logiki tych metod.
- [model/_general.md](model/_general.md)
  - **Opis:** Ogólna dokumentacja pakietu `example`, przedstawiająca przegląd współpracy między klasami `Client` i `Service`. Zawiera informacje o celu pakietu i jego podstawowych funkcjonalnościach.