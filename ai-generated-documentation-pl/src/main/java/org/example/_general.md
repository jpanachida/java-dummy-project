![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Dokumentacja ogólna dla pakietu example
Pakiet `example` sk?ada si? z dwóch g?ównych klas, `Client` i `Service`, które wspó?pracuj? ze sob? w celu dostarczania spersonalizowanych powita? na podstawie d?ugo?ci wprowadzonych imion. Klasa `Client` oddzia?uje z obiektem `Service`, aby okre?li?, czy d?ugo?? imienia jest parzysta czy nieparzysta i odpowiednio sformatowa? powitanie.

## Spis tre?ci
- [Client.md](Client.md)
  - **Opis:** Klasa `Client` wspó?pracuje z obiektem `Service`, aby generowa? spersonalizowane powitania na podstawie d?ugo?ci wprowadzonego imienia. Sprawdza, czy imi? nie jest puste lub null i okre?la, czy jego d?ugo?? jest parzysta czy nieparzysta, zwracaj?c powitanie wielkimi literami lub w oryginalnej formie odpowiednio.
- [Service.md](Service.md)
  - **Opis:** Klasa `Service` oferuje dwie metody: `isEven`, aby sprawdzi?, czy podana liczba ca?kowita jest parzysta oraz `highComplexityMethod`, która wypisuje stwierdzenia na podstawie znaków trzech wprowadzonych liczb ca?kowitych. Pomaga klasie `Client` w okre?leniu parzysto?ci d?ugo?ci imienia.

---

### Klasa: Client
#### Metoda: isNotEmpty(String name)
- **Opis:** Sprawdza, czy podane imi? nie jest puste ani null.
- **Parametry:**
  - `name` (String): Imi? do sprawdzenia.
- **Warto?ci zwracane:**
  - boolean: Prawda, je?li imi? nie jest puste ani null, w przeciwnym razie fa?sz.

#### Metoda: getGreeting(String name)
- **Opis:** Generuje spersonalizowane powitanie na podstawie d?ugo?ci wprowadzonego imienia.
- **Parametry:**
  - `name` (String): Imi?, dla którego generowane jest powitanie.
- **Warto?ci zwracane:**
  - String: Spersonalizowane powitanie w zale?no?ci od parzysto?ci d?ugo?ci imienia.

---

### Klasa: Service
#### Metoda: isEven(int number)
- **Opis:** Sprawdza, czy podana liczba ca?kowita jest parzysta.
- **Parametry:**
  - `number` (int): Liczba ca?kowita do sprawdzenia.
- **Warto?ci zwracane:**
  - boolean: Prawda, je?li liczba jest parzysta, w przeciwnym razie fa?sz.

#### Metoda: highComplexityMethod(int a, int b, int c)
- **Opis:** Wypisuje stwierdzenia na podstawie znaków trzech wprowadzonych liczb ca?kowitych.
- **Parametry:**
  - `a` (int): Pierwsza liczba ca?kowita.
  - `b` (int): Druga liczba ca?kowita.
  - `c` (int): Trzecia liczba ca?kowita.
- **Warto?ci zwracane:** Brak (wypisuje stwierdzenia).

---

### Przyk?ad u?ycia
```java
public class Main {
    public static void main(String[] args) {
        Client client = new Client();
        Service service = new Service();
        
        String name = "Anna";
        String greeting = client.getGreeting(name);
        System.out.println(greeting); // WYNIK: HELLO ANNA! (d?ugo?? imienia "Anna" jest parzysta)
    }
}
```