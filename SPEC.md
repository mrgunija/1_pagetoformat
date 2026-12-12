# Kalkulator minimalnego arkusza – specyfikacja

Program wylicza **minimalny format arkusza** potrzebny do wydrukowania publikacji
o zadanym formacie strony w druku offsetowym arkuszowym, z uwzględnieniem
rodzaju oprawy, układu stron, wycinków technologicznych, marginesów maszyny
i kierunku włókna.

Program **nie wybiera arkusza z listy** – podaje minimalny wymiar. Konkretny arkusz
dobiera użytkownik według dostępności w papierni lub możliwości przekrawacza.

## 1. Dane wejściowe

| Pole | Przykład | Uwagi |
|---|---|---|
| Format netto strony (szer × wys) | 165 × 235 mm | wymiar po obcięciu |
| Rodzaj oprawy | zeszytowa / klejona / akcydens | patrz p. 2 |
| Składka / liczba użytków | 16 stron | patrz p. 3; program pokazuje też wszystkie warianty |

Wartości technologiczne (p. 4 i 5) mają wartości domyślne, z możliwością zmiany.

## 2. Rodzaje oprawy

| Oprawa | Grzbiet | Naddatek przy grzbiecie (na stronę) | Złamywanie |
|---|---|---|---|
| **Zeszytowa** (szyta drutem) | złam, nieobcinany | 0 mm | tak |
| **Klejona** | frezowany | **frez 2 mm** (w rozkładówce razem 4 mm) | tak |
| **Akcydens** (bez oprawy) | brak | – | nie – pojedyncze użytki |

## 3. Układ stron na arkuszu

### Zeszytowa i klejona – składki
Strony leżą rozkładówkami (parami przy złamie), w rzędach główka do główki.
Liczone są strony na **jednej stronie arkusza**:

| Stron na stronę arkusza | Układ (kolumny × rzędy) | Składka |
|---|---|---|
| 2 | 2 × 1 | 4-stronicowa |
| 4 | 2 × 2 | 8-stronicowa |
| 8 | 4 × 2 | 16-stronicowa |
| 16 | 4 × 4 | 32-stronicowa |

Kolumny biegną w kierunku szerokości strony, rzędy w kierunku wysokości (grzbietu).

### Akcydens – użytki
Dowolna siatka kolumny × rzędy dla zadanej liczby użytków. Program wybiera
siatkę dającą najmniejszy arkusz mieszczący się w maszynie.

## 4. Wycinki technologiczne

| Miejsce | Wartość domyślna (na stronę) | Między sąsiednimi stronami |
|---|---|---|
| Grzbiet – zeszytowa | 0 mm | 0 mm |
| Grzbiet – klejona (frez) | 2 mm | 4 mm |
| Główka / stopka strony | min. 3 mm | 6 mm |
| Przód (krawędź boczna) strony | 3 mm | 6 mm |
| Zewnętrzne krawędzie układu | 3 mm | – |
| Akcydens – każda krawędź użytku | 3 mm | 6 mm |

## 5. Maszyna drukarska

| Parametr | Wartość domyślna |
|---|---|
| Maksymalny format arkusza | **720 × 1020 mm** (zawsze zakładany) |
| Chwyt (na dłuższym boku arkusza) | **min. 11 mm** |
| Margines przeciwległy do chwytu | 5 mm *(do potwierdzenia)* |
| Marginesy boczne | 5 mm każdy *(do potwierdzenia)* |

Sposób druku (z dwóch form / na odwracanie) i liczba arkuszy na nakład
**nie są uwzględniane** (ewentualnie w przyszłości).

## 6. Kierunek włókna

Włókno musi biec **równolegle do grzbietu**, czyli wzdłuż wysokości strony.
Program w wyniku zawsze podaje, wzdłuż którego boku arkusza ma biec włókno.
Dla akcydensu włókno nie jest wymuszane *(do potwierdzenia)*.

## 7. Obliczenia

Oznaczenia: W, H – format netto strony; s – spad/wycinek (3 mm); f – frez
(2 mm dla klejonej, 0 dla zeszytowej); k × r – kolumny × rzędy.

- szerokość zadruku `A = k × (W + s + f)`
- wysokość zadruku `B = r × (H + 2s)`
- akcydens: `A = k × (W + 2s)`, `B = r × (H + 2s)`

Do wymiaru zadruku dodawane są marginesy maszyny. Chwyt leży na **dłuższym boku**
arkusza, więc dodawany jest do tego wymiaru, który daje krótszy bok:

- arkusz = (A + 2 × bok) × (B + chwyt + margines przeciwległy), albo w drugiej
  orientacji (A + chwyt + margines przeciwległy) × (B + 2 × bok);
- wybierana jest poprawna orientacja (chwyt na dłuższym boku) o mniejszej powierzchni;
- wynik musi się zmieścić w 720 × 1020 mm.

## 8. Wynik

- minimalny format arkusza (mm) i bok, wzdłuż którego ma biec włókno,
- informacja, czy mieści się w maszynie 720 × 1020,
- tabela wszystkich składek (4/8/16/32) z minimalnym arkuszem dla każdej,
- rysunek rozmieszczenia stron, wycinków i chwytu na arkuszu,
- wykorzystanie papieru (powierzchnia netto stron / powierzchnia arkusza).

## 9. Przykład kontrolny

Strona 165 × 235, oprawa klejona, składka 16-stronicowa (4 × 2):

- A = 4 × (165 + 3 + 2) = **680 mm**
- B = 2 × (235 + 6) = **482 mm**
- arkusz = (680 + 10) × (482 + 11 + 5) = **690 × 498 mm**, włókno wzdłuż boku **498 mm**
  (równolegle do grzbietu); mieści się w 720 × 1020.

Wniosek praktyczny: na typowym 610 × 860 ta składka się zmieści, ale tylko
przy włóknie wzdłuż krótszego boku (610).

## 10. Poza zakresem (na później)

- liczba arkuszy na egzemplarz / nakład,
- sposób druku (odwracanie),
- narastanie w zeszytach, zakładka dla zbieraczko-szywarki.
