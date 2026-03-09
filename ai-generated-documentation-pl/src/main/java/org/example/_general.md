![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---




![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistym.

---

## Dokumentacja ogólna dla pakietu example
Pakiet example składa się z dwóch głównych klas, `Client` i `Service`, które współpracują ze sobą w celu generowania spersonalizowanych powitań. Klasa `Client` wchodzi w interakcję z klasą `Service`, aby tworzyć powitania na podstawie długości podanego imienia. Pakiet należy do przestrzeni nazw `org.example` i jest napisany w Javie.

## Spis treści
- [Client.md](Client.md)
  - **Opis:** Klasa `Client` wchodzi w interakcję z obiektem `Service` w celu generowania spersonalizowanych powitań. Posiada konstruktor, który inicjuje pole `service`, oraz metodę `greeting`, która waliduje wprowadzone imię i generuje powitanie na podstawie jego długości.
- [Service.md](Service.md)
  - **Opis:** Klasa `Service` zapewnia dwie metody: `isEven` do sprawdzania, czy liczba całkowita jest parzysta, oraz `highComplexityMethod` do wypisywania stwierdzeń na podstawie znaków trzech parametrów liczb całkowitych. Jest używana przez klasę `Client` do określania formatu powitania.
- [model/_general.md](model/_general.md)
  - **Opis:** Ten plik nie jest obecny w dostarczonej liście, więc nie ma dokumentacji ogólnej dla podpakietów.