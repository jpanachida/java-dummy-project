![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Capgemini Logo
![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistością.

---

1. Przegląd
Dostarczony kod Java definiuje klasę `Client`, która współdziała z obiektem `Service` w celu generowania spersonalizowanych powitań na podstawie długości wprowadzonego imienia. Klasa `Client` zapewnia, że wprowadzone imię nie jest null ani puste, a następnie deleguje sprawdzenie parzystości długości imienia do obiektu `Service`. W zależności od wyniku, formatuje i zwraca powitanie wielkimi literami, jeśli długość imienia jest parzysta, lub tak jak jest, jeśli długość imienia jest nieparzysta.

2. Nazwa pakietu/modułu
```java
package org.example;
```
Kod należy do pakietu `org.example`.

3. Nazwa klasy/pliku
```java
public class Client
```
Klasa nazywa się `Client`, a plik również nazywa się `Client.java`.

4. Szczegółowa dokumentacja
### Funkcja/Metoda 1: Client(Service service)
- Opis: Konstruktor inicjuje obiekt `Client` z referencją do obiektu `Service`.
- Parametry:
  - `Service service`: Obiekt `Service`, który będzie używany do generowania powitań.
- Wartości zwracane: Brak
- Ważna logika: Konstruktor przypisuje podany obiekt `Service` do pola klasy `service`.

### Funkcja/Metoda 2: greeting(String name)
- Opis: Generuje spersonalizowane powitanie na podstawie długości wprowadzonego imienia.
- Parametry:
  - `String name`: Imię, dla którego zostanie wygenerowane powitanie.
- Wartości zwracane:
  - `String`: Sformatowane powitanie.
- Ważna logika:
  1. Sprawdź, czy 'name' jest null lub puste.
     - Jeśli true, rzuć wyjątek `IllegalArgumentException`.
  2. Pobierz długość wprowadzonego 'name'.
  3. Deleguj sprawdzenie parzystości długości do obiektu Service.
     - Wywołaj `service.isEven(name.length())`.
  4. Sformatuj powitanie za pomocą wprowadzonego 'name'.
     - Utwórz ciąg powitania: "Hello, %s".
  5. Sprawdź wynik z obiektu Service.
     - Jeśli true (parzysta długość), przekonwertuj powitanie na wielkie litery.
     - Jeśli false (nieparzysta długość), pozostaw powitanie bez zmian.
  6. Zwróć sformatowane powitanie.

5. Pseudokod
```java
// Klasa: Client

// Metoda: greeting(String name)
  1. Sprawdź, czy 'name' jest null lub puste
     - Jeśli true, rzuć wyjątek IllegalArgumentException
  2. Pobierz długość wprowadzonego 'name'
  3. Deleguj do obiektu Service w celu sprawdzenia, czy długość jest parzysta
     - Wywołaj service.isEven(name.length())
  4. Sformatuj powitanie za pomocą wprowadzonego 'name'
     - Utwórz ciąg powitania: "Hello, %s"
  5. Sprawdź wynik z obiektu Service
     - Jeśli true (parzysta długość), przekonwertuj powitanie na wielkie litery
     - Jeśli false (nieparzysta długość), pozostaw powitanie bez zmian
  6. Zwróć sformatowane powitanie
```