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
- **Opis**: Generuje spersonalizowane powitanie na podstawie długości podanej nazwy. Jeśli długość nazwy jest parzysta, powitanie jest zwracane wielkimi literami; w przeciwnym razie zwracane jest w formie oryginalnej.
- **Parametry**:
  - `name` (String): Imię lub nazwa, która ma być użyta w powitaniu.
- **Zwracane Wartości**:
  - String: Spersonalizowane powitanie.
- **Ważna Logika**:
  - Sprawdza, czy `name` jest null lub puste, i rzuca wyjątek `IllegalArgumentException`, jeśli tak jest.
  - Używa usługi `service` do sprawdzenia, czy długość nazwy jest parzysta.
  - Formatuje powitanie z użyciem podanej nazwy.
  - Zwraca powitanie wielkimi literami, jeśli długość nazwy jest parzysta; w przeciwnym razie zwraca powitanie w formie oryginalnej.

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
- Kod zakłada, że klasa `Service` istnieje i implementuje metodę `isEven(int)`, która sprawdza, czy podana liczba jest parzysta.
- Kod nie zawiera bezpośrednich zależności od zewnętrznych bibliotek poza klasą `Service`.

### Pseudokod
```plaintext
// Klasa: Client

// Metoda: greeting(name)
  1. Sprawdź, czy name jest null lub puste
    - Jeśli tak, rzuć wyjątek IllegalArgumentException
  2. Uzyskaj długość nazwy
  3. Wywołaj service.isEven na długości nazwy
     - Zapisz wynik w zmiennej even
  4. Sformatuj powitanie z użyciem name
  5. Jeśli even jest true, przekonwertuj powitanie na wielkie litery
  6. Zwróć sformatowane powitanie

// Konstruktor: Client(service)
  1. Przypisz service do pola instancyjnego
```

### Uwagi dotyczące Bezpieczeństwa
- Kod nie zawiera bezpośrednich operacji związanych z bezpieczeństwem, ale zakłada, że usługa `Service` jest bezpieczna i niezawodna.
- Wszelkie sekrety lub wrażliwe dane powinny być odpowiednio zabezpieczone po stronie usługi `Service`.

### Zależności i Biblioteki
- **Service**: Interfejs lub klasa abstrakcyjna, która implementuje metodę `isEven(int)`. W zależności od języka programowania, może to być odpowiednik metody sprawdzającej parzystość liczby.
- **String.formatted()**: Metoda formatująca stringi, dostępna w Javie. W innych językach można użyć odpowiednich metod formatowania stringów (np. `f-strings` w Pythonie).