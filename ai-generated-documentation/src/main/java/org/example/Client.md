![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Dokumentacja Kodu Źródłowego

#### Opis Ogólny
Klasa `Client` jest częścią pakietu `org.example`. Reprezentuje klienta, który komunikuje się z usługą (`Service`) w celu uzyskania spersonalizowanego powitania. Klasa ta zawiera metodę `greeting`, która generuje powitanie na podstawie długości podanej nazwy.

#### Nazwa Pakietu/Modułu
`org.example`

#### Nazwa Klasy/Pliku
`Client.java`

#### Szczegółowa Dokumentacja

**Metoda: greeting(String name)**
- **Opis**: Generuje spersonalizowane powitanie na podstawie długości podanej nazwy. Jeśli długość nazwy jest parzysta, powitanie jest zwracane wielkimi literami; w przeciwnym razie zwracane jest w normalnej formie.
- **Parametry**:
  - `name` (String): Imię lub nazwa, która ma być użyta w powitaniu.
- **Zwracane Wartości**:
  - String: Spersonalizowane powitanie.
- **Ważna Logika**:
  - Sprawdza, czy `name` jest null lub puste, i rzuca wyjątek, jeśli tak.
  - Używa usługi `service` do sprawdzenia, czy długość nazwy jest parzysta.
  - Formatuje powitanie i konwertuje je na wielkie litery, jeśli długość nazwy jest parzysta.

**Metoda: Client(Service service)**
- **Opis**: Konstruktor klasy `Client`, który inicjalizuje instancję klienta z podaną usługą.
- **Parametry**:
  - `service` (Service): Instancja usługi, z którą klient będzie się komunikować.
- **Zwracane Wartości**: Brak.
- **Ważna Logika**: Przypisuje podaną usługę do pola instancyjnego `service`.

#### Kluczowe Zmienne i Struktury Danych
- `service` (Service): Instancja usługi, z którą klient się komunikuje.
- `name` (String): Parametr wejściowy dla metody `greeting`.

#### Założenia i Zależności
- Klasa `Service` jest dostarczona i implementuje metodę `isEven`, która sprawdza, czy liczba jest parzysta.
- Metoda `formatted` z pakietu `java.text` jest używana do formatowania powitania.

### Pseudokod
```plaintext
// Klasa: Client

// Metoda: greeting(name)
  1. Sprawdź, czy name jest null lub puste
    - Jeśli tak, rzuć IllegalArgumentException
  2. Uzyskaj długość nazwy
  3. Wywołaj service.isEven na długości nazwy
    - Zapisz wynik jako even
  4. Sformatuj powitanie: "Hello, %s" używając name
  5. Jeśli even jest true, przekonwertuj powitanie na wielkie litery
  6. Zwróć sformatowane powitanie

// Konstruktor: Client(service)
  1. Przypisz service do pola instancyjnego
```