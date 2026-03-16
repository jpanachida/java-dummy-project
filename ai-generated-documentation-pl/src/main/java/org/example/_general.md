![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---




![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczy? to rzeczywistym.

---

## Dokumentacja ogólna dla pakietu example
Pakiet example sk?ada si? z dwóch g?ównych klas, `Client` i `Service`, które wspó?pracuj? ze sob? w celu generowania spersonalizowanych powita?. Klasa `Client` wchodzi w interakcj? z klas? `Service`, aby tworzy? powitania na podstawie d?ugo?ci podanego imienia. Pakiet nale?y do przestrzeni nazw `org.example` i jest napisany w Javie.

## Spis tre?ci
- [Client.md](Client.md)
  - **Opis:** Klasa `Client` wchodzi w interakcj? z obiektem `Service` w celu generowania spersonalizowanych powita?. Posiada konstruktor, który inicjuje pole `service`, oraz metod? `greeting`, która waliduje wprowadzone imi? i generuje powitanie na podstawie jego d?ugo?ci.
- [Service.md](Service.md)
  - **Opis:** Klasa `Service` zapewnia dwie metody: `isEven` do sprawdzania, czy liczba ca?kowita jest parzysta, oraz `highComplexityMethod` do wypisywania stwierdze? na podstawie znaków trzech parametrów liczb ca?kowitych. Jest u?ywana przez klas? `Client` do okre?lania formatu powitania.
- [model/_general.md](model/_general.md)
  - **Opis:** Ten plik nie jest obecny w dostarczonej li?cie, wi?c nie ma dokumentacji ogólnej dla podpakietów.