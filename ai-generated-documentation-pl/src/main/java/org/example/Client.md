![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

Oto przet?umaczone dokumentacja i pseudokod w j?zyku polskim, zgodnie z podanymi wytycznymi:

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczy? to rzeczywistym.

---

1. Przegl?d
Podany kod Java definiuje klas? `Client`, która wspó?dzia?a z obiektem `Service` w celu generowania spersonalizowanych powita? na podstawie d?ugo?ci wprowadzonego imienia. Metoda `greeting` sprawdza, czy d?ugo?? imienia jest parzysta, i zwraca powitanie wielkimi literami, je?li tak, w przeciwnym razie w oryginalnej formie.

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

4. Szczegó?owa dokumentacja

   - Funkcja/metoda 1: Konstruktor
     - Opis: Inicjuje now? instancj? klasy `Client` z podanym obiektem `Service`.
     - Parametry: 
       - `service` (Service): Obiekt us?ugi do wykorzystania w generowaniu powita?.
     - Warto?ci zwracane: Brak
     - Wa?na logika: Przypisuje podany obiekt `Service` do pola `service`.

   - Funkcja/metoda 2: greeting(String name)
     - Opis: Generuje spersonalizowane powitanie na podstawie d?ugo?ci wprowadzonego imienia. Je?li d?ugo?? jest parzysta, powitanie jest zwracane wielkimi literami; w przeciwnym razie w oryginalnej formie.
     - Parametry: 
       - `name` (String): Imi?, dla którego ma zosta? wygenerowane powitanie.
     - Warto?ci zwracane: 
       - String: Spersonalizowane powitanie.
     - Wa?na logika:
       1. Waliduje, czy wprowadzone `imi?` jest null lub puste.
       2. Sprawdza, czy d?ugo?? imienia jest parzysta za pomoc? metody `isEven` obiektu `Service`.
       3. Formatuje powitanie z wprowadzonym imieniem.
       4. Zwraca powitanie wielkimi literami, je?li d?ugo?? imienia jest parzysta, w przeciwnym razie w oryginalnej formie.

5. Pseudokod
```java
// Klasa: Client

// Metoda: Client(Service service)
  1. Zainicjuj pole 'service' podanym obiektem Service.

// Metoda: greeting(String name)
  1. Sprawd?, czy wprowadzone 'imi?' jest null lub puste.
     - Je?li true, rzu? wyj?tek IllegalArgumentException.
  2. U?yj obiektu 'service', aby sprawdzi?, czy d?ugo?? 'imienia' jest parzysta.
  3. Sformatuj powitanie z wprowadzonym 'imieniem'.
  4. Je?li d?ugo?? 'imienia' jest parzysta:
      - Przekonwertuj powitanie na wielkie litery.
  5. Zwró? sformatowane powitanie.
```