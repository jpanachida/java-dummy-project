![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistym.

---

1. Przegląd
Podany kod Java definiuje klasę `Client`, która współdziała z obiektem `Service` w celu generowania spersonalizowanych powitań na podstawie długości wprowadzonego imienia. Metoda `greeting` sprawdza, czy imię nie jest puste lub null, a następnie określa, czy długość imienia jest parzysta czy nieparzysta. Jeśli długość jest parzysta, zwraca powitanie wielkimi literami; w przeciwnym razie zwraca powitanie w oryginalnej formie.

2. Nazwa pakietu/modułu
```java
package org.example;
```
Kod należy do pakietu `org.example`.

3. Nazwa klasy/pliku
```java
public class Client {
    // ...
}
```
Klasa nosi nazwę `Client` i jest zdefiniowana w pliku `Client.java`.

4. Dokumentacja szczegółowa
### Funkcja/metoda 1: Konstruktor
- Opis: Inicjuje nowy obiekt klasy `Client` z referencją do obiektu `Service`.
- Parametry:
  - `service` (Service): Obiekt usługi, który będzie używany do określenia, czy długość imienia jest parzysta.
- Wartości zwracane: Brak
- Ważna logika: Konstruktor przypisuje podany obiekt `Service` do pola klasy `service`.

### Funkcja/metoda 2: greeting
- Opis: Generuje spersonalizowane powitanie na podstawie wprowadzonego imienia i jego długości.
- Parametry:
  - `name` (String): Imię używane w powitaniu.
- Wartości zwracane:
  - String: Spersonalizowane powitanie, albo wielkimi literami, albo w oryginalnej formie w zależności od długości imienia.
- Ważna logika:
  1. Walidacja wprowadzonego imienia: Jeśli jest puste lub null, rzuć wyjątek `IllegalArgumentException`.
  2. Sprawdź, czy długość imienia jest parzysta, używając metody `isEven` obiektu `Service`.
  3. Sformatuj ciąg powitania z użyciem wprowadzonego imienia.
  4. Zwróć powitanie wielkimi literami, jeśli długość imienia jest parzysta; w przeciwnym razie zwróć powitanie w oryginalnej formie.

5. Pseudokod
```java
// Klasa: Client

// Metoda: greeting(String name)
  1. Sprawdź, czy name jest puste lub null
     - Jeśli true, rzuć IllegalArgumentException
  2. Pobierz długość imienia
  3. Wywołaj service.isEven z długością imienia
     - Zapisz wynik w zmiennej boolean o nazwie even
  4. Sformatuj ciąg powitania za pomocą name
  5. Jeśli even jest true, przekonwertuj powitanie na wielkie litery
  6. Zwróć powitanie
```