![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---


![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistym.

---

1. Przegląd
Podany kod Java definiuje klasę `Client`, która współdziała z obiektem `Service` w celu generowania spersonalizowanych powitań. Klasa `Client` ma konstruktor, który przyjmuje obiekt `Service` jako parametr i inicjuje pole `service`. Klasa `Client` zawiera również metodę `greeting`, która przyjmuje nazwę jako dane wejściowe, waliduje ją i generuje powitanie na podstawie długości nazwy. Powitanie jest zapisywane wielkimi literami lub w oryginalnej formie, w zależności od tego, czy długość nazwy jest parzysta, czy nieparzysta.

2. Nazwa pakietu/modułu
```java
package org.example;
```
Kod należy do pakietu `org.example`.

3. Nazwa klasy/pliku
```java
public class Client
```
Klasa nosi nazwę `Client` i jest zdefiniowana w pliku `Client.java`.

4. Szczegółowa dokumentacja

   - Funkcja/metoda 1: Konstruktor
     - Opis: Inicjuje obiekt `Client` za pomocą obiektu `Service`.
     - Parametry: `Service service` - obiekt `Service`, którego `Client` będzie używać do generowania powitań.
     - Wartości zwracane: Brak
     - Ważna logika: Konstruktor przypisuje podany obiekt `Service` do pola `service`.

   - Funkcja/metoda 2: greeting
     - Opis: Generuje spersonalizowane powitanie na podstawie podanej nazwy.
     - Parametry: `String name` - nazwa, dla której ma zostać wygenerowane powitanie.
     - Wartości zwracane: `String` - spersonalizowane powitanie.
     - Ważna logika:
       - Waliduje wejściową nazwę, aby upewnić się, że nie jest `null` ani pusta.
       - Sprawdza, czy długość nazwy jest parzysta, używając metody `isEven` obiektu `service`.
       - Formatuje powitanie z nazwą.
       - Zwraca powitanie zapisane wielkimi literami, jeśli długość jest parzysta, w przeciwnym razie zwraca powitanie w oryginalnej formie.

5. Pseudokod
```java
// Klasa: Client

// Metoda: Client(Service service)
  1. Zainicjuj pole 'service' podanym parametrem 'service'.

// Metoda: greeting(String name)
  1. Sprawdź, czy parametr 'name' jest równy null lub pusty.
     - Jeśli true, rzuć wyjątek `IllegalArgumentException` z komunikatem "'name' nie może być null lub puste".
  2. Pobierz długość 'name' za pomocą właściwości 'length'.
  3. Wywołaj metodę 'isEven' obiektu 'service', przekazując długość nazwy jako argument.
     - Zapisz wynik w zmiennej boolean 'even'.
  4. Sformatuj ciąg powitania, używając interpolacji stringów z 'name'.
  5. Sprawdź wartość 'even'.
     - Jeśli true, przekonwertuj ciąg powitania na wielkie litery za pomocą metody 'toUpperCase'.
     - Jeśli false, pozostaw ciąg powitania bez zmian.
  6. Zwróć sformatowany ciąg powitania.
```