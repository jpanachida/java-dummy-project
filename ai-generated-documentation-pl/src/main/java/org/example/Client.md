![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---


![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczy? to rzeczywistym.

---

1. Przegl?d
Podany kod Java definiuje klas? `Client`, która wspó?dzia?a z obiektem `Service` w celu generowania spersonalizowanych powita?. Klasa `Client` ma konstruktor, który przyjmuje obiekt `Service` jako parametr i inicjuje pole `service`. Klasa `Client` zawiera równie? metod? `greeting`, która przyjmuje nazw? jako dane wej?ciowe, waliduje j? i generuje powitanie na podstawie d?ugo?ci nazwy. Powitanie jest zapisywane wielkimi literami lub w oryginalnej formie, w zale?no?ci od tego, czy d?ugo?? nazwy jest parzysta, czy nieparzysta.

2. Nazwa pakietu/modu?u
```java
package org.example;
```
Kod nale?y do pakietu `org.example`.

3. Nazwa klasy/pliku
```java
public class Client
```
Klasa nosi nazw? `Client` i jest zdefiniowana w pliku `Client.java`.

4. Szczegó?owa dokumentacja

   - Funkcja/metoda 1: Konstruktor
     - Opis: Inicjuje obiekt `Client` za pomoc? obiektu `Service`.
     - Parametry: `Service service` - obiekt `Service`, którego `Client` b?dzie u?ywa? do generowania powita?.
     - Warto?ci zwracane: Brak
     - Wa?na logika: Konstruktor przypisuje podany obiekt `Service` do pola `service`.

   - Funkcja/metoda 2: greeting
     - Opis: Generuje spersonalizowane powitanie na podstawie podanej nazwy.
     - Parametry: `String name` - nazwa, dla której ma zosta? wygenerowane powitanie.
     - Warto?ci zwracane: `String` - spersonalizowane powitanie.
     - Wa?na logika:
       - Waliduje wej?ciow? nazw?, aby upewni? si?, ?e nie jest `null` ani pusta.
       - Sprawdza, czy d?ugo?? nazwy jest parzysta, u?ywaj?c metody `isEven` obiektu `service`.
       - Formatuje powitanie z nazw?.
       - Zwraca powitanie zapisane wielkimi literami, je?li d?ugo?? jest parzysta, w przeciwnym razie zwraca powitanie w oryginalnej formie.

5. Pseudokod
```java
// Klasa: Client

// Metoda: Client(Service service)
  1. Zainicjuj pole 'service' podanym parametrem 'service'.

// Metoda: greeting(String name)
  1. Sprawd?, czy parametr 'name' jest równy null lub pusty.
     - Je?li true, rzu? wyj?tek `IllegalArgumentException` z komunikatem "'name' nie mo?e by? null lub puste".
  2. Pobierz d?ugo?? 'name' za pomoc? w?a?ciwo?ci 'length'.
  3. Wywo?aj metod? 'isEven' obiektu 'service', przekazuj?c d?ugo?? nazwy jako argument.
     - Zapisz wynik w zmiennej boolean 'even'.
  4. Sformatuj ci?g powitania, u?ywaj?c interpolacji stringów z 'name'.
  5. Sprawd? warto?? 'even'.
     - Je?li true, przekonwertuj ci?g powitania na wielkie litery za pomoc? metody 'toUpperCase'.
     - Je?li false, pozostaw ci?g powitania bez zmian.
  6. Zwró? sformatowany ci?g powitania.
```