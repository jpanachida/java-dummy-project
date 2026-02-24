![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realnie.


---

## Ogólna dokumentacja dla pakietu example

Niniejsza dokumentacja zapewnia kompleksowy przegląd pakietu "example", opisując jego strukturę, funkcjonalności i wytyczne dotyczące użycia. Pakiet składa się z dwóch głównych komponentów: `Client` i `Service`. 

Klasa `Client` demonstruje sposób interakcji z usługą poprzez zaoferowanie metody (`greeting`), która generuje spersonalizowane powitania na podstawie podanego imienia. Korzysta z klasy `Service`, aby ustalić, czy długość imienia jest parzysta lub nieparzysta, co wpływa na formatowanie powitania. Klasa `Service` oferuje pomocnicze metody do podstawowych obliczeń i manipulacji ciągami znaków. Zawiera metodę `isEven`, która sprawdza, czy podany licznik całkowity jest parzysty, oraz bardziej złożoną metodę `highComplexityMethod`, która wykonuje sprawdzenia warunkowe na podstawie znaków trzech podanych liczb całkowitych.

Ten pakiet stanowi podstawowy przykład demonstrujący fundamentalne koncepcje takie jak interakcja klient-serwer, walidacja danych i logika warunkowa.


## Spis treści
- [Client.md](Client.md) 
  - **Opis:** W tym pliku opisana jest klasa `Client`, wyjaśniając jej cel, metody oraz sposób interakcji z klasą `Service` w celu generowania spersonalizowanych powitań. Zawiera szczegółowe opisy konstruktora i metody `greeting`, wraz z pseudo kodem ilustrującym przepływ logiki.

- [Service.md](Service.md) 
  - **Opis:** W tym pliku opisana jest klasa `Service`, przedstawiając jej pomocnicze metody do sprawdzania parzystości/nieparzystości (`isEven`) oraz wykonywania logiki warunkowej (`highComplexityMethod`). Zawiera podsumowanie funkcjonalności każdej metody, parametrów, wartości zwracanych i ważnych rozważań dotyczących logiki.



