![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczy? to rzeczywistym.

---

1. Przegl?d
Podany kod Java definiuje klas? `Client`, która wspó?dzia?a z obiektem `Service` w celu generowania spersonalizowanych powita? na podstawie d?ugo?ci wprowadzonego imienia. Metoda `greeting` sprawdza, czy imi? nie jest puste lub null, a nast?pnie okre?la, czy d?ugo?? imienia jest parzysta czy nieparzysta. Je?li d?ugo?? jest parzysta, zwraca powitanie wielkimi literami; w przeciwnym razie zwraca powitanie w oryginalnej formie.

2. Nazwa pakietu/modu?u
```java
package org.example;
```
Kod nale?y do pakietu `org.example`.

3. Nazwa klasy/pliku
```java
public class Client {
    // ...
}
```
Klasa nazywa si? `Client` i jest zdefiniowana w pliku `Client.java`.

4. Dokumentacja szczegó?owa
### Funkcja/metoda 1: Konstruktor
- Opis: Inicjuje now? instancj? klasy `Client` z referencj? do obiektu `Service`.
- Parametry:
  - `service` (Service): Obiekt us?ugi, który b?dzie u?ywany do okre?lenia, czy d?ugo?? imienia jest parzysta.
- Warto?ci zwracane: Brak
- Wa?na logika: Konstruktor przypisuje podany obiekt `Service` do pola klasy `service`.

### Funkcja/metoda 2: greeting
- Opis: Generuje spersonalizowane powitanie na podstawie wprowadzonego imienia i jego d?ugo?ci.
- Parametry:
  - `name` (String): Imi? u?ywane w powitaniu.
- Warto?ci zwracane:
  - String: Spersonalizowane powitanie, albo wielkimi literami, albo w oryginalnej formie, w zale?no?ci od d?ugo?ci imienia.
- Wa?na logika:
  1. Sprawd?, czy wprowadzone `imi?` jest puste lub null.
     - Je?li tak, rzu? wyj?tek `IllegalArgumentException` z komunikatem "'imi?' nie mo?e by? puste lub null".
  2. U?yj obiektu `service`, aby sprawdzi?, czy d?ugo?? imienia jest parzysta.
  3. Sformatuj ci?g powitania z wprowadzonym imieniem.
  4. Je?li d?ugo?? jest parzysta, przekonwertuj powitanie na wielkie litery.
  5. Zwró? sformatowane powitanie (wielkimi literami lub w oryginalnej formie).

5. Pseudokod
```java
// Klasa: Client

// Metoda: Client(Service service)
  1. Zainicjuj pole 'service' klasy, przypisuj?c podany obiekt Service.

// Metoda: greeting(String name)
  1. Sprawd?, czy wej?ciowe 'imi?' jest puste lub null
     - Je?li true, rzu? IllegalArgumentException z komunikatem "'imi?' nie mo?e by? puste lub null"
  2. U?yj us?ugi, aby sprawdzi?, czy d?ugo?? imienia jest parzysta
  3. Sformatuj ci?g powitania z wprowadzonym imieniem
  4. Je?li d?ugo?? jest parzysta, przekonwertuj powitanie na wielkie litery
  5. Zwró? sformatowane powitanie (wielkimi literami lub oryginaln? form?)
```