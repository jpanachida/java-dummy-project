![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Ogólna dokumentacja pakietu example
Pakiet **example** dostarcza minimalny, lecz ilustracyjny przykład w języku Java, który demonstruje wstrzykiwanie zależności, walidację danych wejściowych oraz prostą logikę biznesową. W jego rdzeniu znajdują się dwie klasy, `Client` i `Service`, obie znajdujące się w przestrzeni nazw `org.example`.

`Client` działa jako fasada: przyjmuje nazwę podaną przez użytkownika, sprawdza, czy nazwa nie jest `null` ani pusta, a następnie deleguje do instancji `Service`, aby ustalić, czy długość nazwy jest parzysta. W zależności od tego wyniku, tworzy łańcuch powitalny – w normalnym formacie lub w pełni wielkimi literami – i zwraca go. Klasa jest celowo lekka, nie posiada zewnętrznych zależności poza JDK i pokazuje, jak prosty serwis można wstrzyknąć i wykorzystać do sterowania logiką warunkową.

`Service` to bezstanowa utilita, która oferuje dwie operacje. Pierwsza, `isEven(int)`, po prostu sprawdza, czy podana liczba całkowita jest podzielna przez dwa przy użyciu operatora modulo. Druga, `highComplexityMethod(int, int, int)`, demonstruje rozbudowaną, głęboko zagnieżdżoną strukturę `if‑else`, która wypisuje komunikaty diagnostyczne opisujące znak (dodatni, zero lub nie‑dodatni) każdego z jej trzech parametrów całkowitych. Chociaż zagnieżdżona logika jest celowo nadmiarowa w celach ilustracyjnych, podkreśla, jak skomplikowane rozgałęzienia mogą stać się nieporęczne i wskazuje możliwości refaktoryzacji.

Razem te klasy ilustrują powszechne wzorce w małych aplikacjach Java: jasne rozdzielenie odpowiedzialności, prostą walidację oraz wykorzystanie prostych metod pomocniczych do enkapsulacji logiki. Pakiet jest w pełni udokumentowany, z szczegółowymi tabelami metod, pseudokodem i równoważnikami niezależnymi od języka, co czyni go przydatnym odniesieniem dla programistów uczących się praktyk czystego kodu i podstawowych funkcji języka Java.

## Spis treści
- [Client.md](Client.md)
  - **Opis:** Ten plik dokumentuje klasę `Client`, fasadę, która weryfikuje nazwę użytkownika, deleguje sprawdzenie parzystości długości do implementacji `Service` i zwraca łańcuch powitalny, który jest albo w normalnym formacie, albo w pełnych wielkich literach w zależności od wyniku. Zawiera konstruktor, metodę `greeting(String)`, szczegółowe opisy parametrów i zwracanych wartości, obsługę przypadków brzegowych oraz pseudokod ilustrujący przepływ walidacji, delegacji serwisu i formatowania łańcucha. Dokumentacja obejmuje również założenia, zależności oraz równoważne implementacje w innych językach programowania.

- [Service.md](Service.md)
  - **Opis:** Ten plik opisuje klasę `Service`, bezstanową utilitę udostępniającą dwie metody publiczne: `isEven(int)` do sprawdzania parzystości liczby całkowitej oraz `highComplexityMethod(int, int, int)`, która wypisuje komunikaty diagnostyczne dotyczące znaku każdego parametru wejściowego. Dokumentacja szczegółowo opisuje głęboko zagnieżdżoną logikę `if‑else`, brak stanu lub zewnętrznych zależności oraz efekt uboczny metody polegający na zapisie do `System.out`. Zawiera również pseudokod, rozważania dotyczące przypadków brzegowych oraz równoważniki niezależne od języka dla programistów pragnących zrozumieć lub przenieść logikę do innych środowisk.