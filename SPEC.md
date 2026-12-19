# Kalkulator formatu arkusza – specyfikacja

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
| Składka / liczba użytków | (automatycznie) | domyślnie program wybiera **największą składkę mieszczącą się w maszynie**; pokazuje też pozostałe warianty |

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

Składka może mieć kilka wariantów ułożenia (k stron wzdłuż szerokości – przez
grzbiet, × r stron wzdłuż wysokości – główkami). Program liczy każdy wariant
i wybiera ten, który daje mniejszy arkusz mieszczący się w maszynie:

| Składka | Warianty k × r |
|---|---|
| 4 | 2 × 1 |
| 8 | 2 × 2 |
| 12 | 2 × 3 |
| 16 | 4 × 2, **2 × 4** |
| 24 (2 składki po 12) | 4 × 3, 2 × 6 |
| 32 | 4 × 4 (innych układów się nie stosuje – nieefektywne) |
| 64 | 8 × 4, 4 × 8 |

Przykład wariantu 2 × 4: strona 297 × 210 (oprawa wzdłuż krótszego boku),
składka 16 – zeszytowa **616 × 864**, klejona **620 × 864**
(4 × 210 + 3 × 6 + 2 × 3 = 864; 2 × 297 [+ 2 × 2 frez] + 2 × 11 = 616 [620]).
Potwierdzone przez zamawiającego 2026-12-13.

Przykład: strona 235 × 135 (oprawa wzdłuż krótszego boku), klejona, składka 32 (4 × 4):
po szerokości 4 × 235 + 2 × 4 frez + 4 × 3 spad = **960**, po wysokości
4 × 135 + 3 × 6 + 2 × 11 = **580** → arkusz **580 × 960**. Potwierdzone 2026-12-13.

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
| Zewnętrzne krawędzie układu | spad mieści się w marginesie maszyny – **nie dodaje się go osobno** | – |
| Akcydens – między użytkami | – | 4 mm (optymalnie 6 mm) |

## 5. Maszyna drukarska

| Parametr | Wartość domyślna |
|---|---|
| Maksymalny format arkusza | **720 × 1020 mm** (zawsze zakładany) |
| Chwyt (na dłuższym boku arkusza) | **11 mm** |
| Margines na przeciwległym długim boku | **11 mm** (maszyna 8-kolorowa – stałe martwe pole, razem 22 mm) |
| Marginesy boczne (krótsze boki) | **min. 3 mm** każdy |

Guma na obwodzie cylindra ma 700 mm, więc 11 mm chwytu obejmuje już ok. 1 mm spadu
na zewnętrznej krawędzi układu.

Sposób druku (z dwóch form / na odwracanie) i liczba arkuszy na nakład
**nie są uwzględniane** (ewentualnie w przyszłości).

### Kierunek oprawy
Wynika z **kolejności wymiarów** formatu strony: szerokość × wysokość, grzbiet
zawsze wzdłuż **wysokości** (drugiej liczby). Bez osobnego przełącznika.

- 210 × 297 – oprawa wzdłuż dłuższego boku (pionowa),
- 297 × 210 – oprawa wzdłuż krótszego boku (pozioma, album); rozkładówki szerokie,
  włókno wzdłuż krótszego boku strony.

Przykład: 235 × 165 – zeszytowa 700 × 952, klejona 700 × 960 (składka 32),
włókno wzdłuż boku 700.

## 6. Kierunek włókna

Włókno musi biec **równolegle do grzbietu** (przy oprawie pionowej wzdłuż
dłuższego boku strony, przy poziomej – wzdłuż krótszego).
Program w wyniku zawsze podaje, wzdłuż którego boku arkusza ma biec włókno.
Dla akcydensu kierunek włókna nie jest pilnowany.

## 7. Obliczenia

Oznaczenia: W, H – format netto strony; s – wycinek na stronę (3 mm); f – frez
na stronę (2 mm dla klejonej, 0 dla zeszytowej); k × r – kolumny × rzędy
(k – w kierunku szerokości strony, r – w kierunku wysokości / grzbietu).

### Krok 1 – układ stron bez zewnętrznych krawędzi

Zeszytowa i klejona (k parzyste – k/2 rozkładówek):

- `A = k × W + (k/2) × 2f + (k/2 − 1) × 2s` – grzbiety rozkładówek + rozcinki przód–przód
- `B = r × H + (r − 1) × 2s` – wycinki między główkami/stopkami

Akcydens:

- `A = k × W + (k − 1) × 2s`
- `B = r × H + (r − 1) × 2s`

### Krok 2 – zewnętrzne marginesy

Na zewnętrznych krawędziach margines = **większa z wartości: spad albo margines
maszyny** (nie suma). Martwe pole 2 × 11 mm leży wzdłuż **dłuższych boków**
arkusza, marginesy boczne 2 × 3 mm – wzdłuż krótszych:

- orientacja 1: (A + 2 × 11) × (B + 2 × 3)
- orientacja 2: (A + 2 × 3) × (B + 2 × 11)
- orientacja jest poprawna, jeśli wymiar z dodanym 2 × 11 mm jest **krótszym** bokiem;
- arkusz musi się zmieścić w maszynie: krótszy bok ≤ 720, dłuższy ≤ 1020;
- optymalna jest **największa składka** (dla akcydensu: największa liczba użytków),
  która spełnia te warunki; przy kilku poprawnych – ta o mniejszej powierzchni.

## 8. Wynik

Dla składek wyniki są pokazywane **równolegle: oprawa zeszytowa obok oprawy
klejonej** – użytkownik nie musi wybierać oprawy przed liczeniem. Akcydens to
osobny tryb (użytki zamiast składek).

Dla każdej oprawy:

- minimalny format arkusza (mm) i bok, wzdłuż którego ma biec włókno,
- informacja, czy mieści się w maszynie 720 × 1020,
- tabela wszystkich składek (4/8/16/32) z minimalnym arkuszem dla każdej,
- rysunek rozmieszczenia stron, wycinków i chwytu na arkuszu,
- wykorzystanie papieru (powierzchnia netto stron / powierzchnia arkusza).

## 9. Przykład kontrolny

Strona 165 × 235, oprawa klejona. Optymalna jest składka **32-stronicowa** (4 × 4):

- A = 4 × 165 + 2 × 4 (frez) + 1 × 6 (rozcinka w środku) = **674 mm**
- B = 4 × 235 + 3 × 6 (wycinki między główkami) = **958 mm**
- arkusz = (674 + 2 × 11) × (958 + 2 × 3) = **696 × 964 mm**, włókno wzdłuż boku
  **964 mm** (równolegle do grzbietu); mieści się w 720 × 1020.
- składka 64-stronicowa (8 × 4) wymaga A = 8 × 165 + 4 × 4 + 3 × 6 = 1354 mm – nie mieści się.

Dla porównania:

- ta sama strona, oprawa zeszytowa, składka 32: **688 × 964 mm**
- oprawa klejona, składka 16 (4 × 2): **680 × 498 mm**, włókno wzdłuż boku 498

### Przykład 2 – strona 226 × 326, składka 16 (4 × 2)

- klejona: A = 4 × 226 + 2 × 4 + 6 = 918, B = 2 × 326 + 6 = 658
  → arkusz **680 × 924 mm**, włókno wzdłuż boku **680** (krótszego)
- zeszytowa: A = 4 × 226 + 6 = 910 → arkusz **680 × 916 mm**, włókno wzdłuż 680
- składka 32 nie mieści się (B = 4 × 326 + 3 × 6 = 1322) – 16 to optimum
- np. arkusz 700 × 1000 pasuje tylko z włóknem wzdłuż boku 700

*(wynik potwierdzony przez zamawiającego 2026-12-13)*

## 10. Poza zakresem (na później)

- liczba arkuszy na egzemplarz / nakład,
- sposób druku (odwracanie),
- narastanie w zeszytach, zakładka dla zbieraczko-szywarki.

## 11. Plan funkcji (kolejność ważności)

### F1 – Minimalny arkusz *(etap 1 – zrobione, `index.html`)*
Funkcja podstawowa: minimalny format arkusza dla danej produkcji, wg p. 1–9.

### F2 – Arkusz optymalny (komfortowy) *(etap 2 – w budowie)*
Arkusz, na którym produkcja wykona zlecenie **płynnie, z założoną wydajnością**.
Program pokazuje oba poziomy: przełącznik „Minimalny / Optymalny”, a przy wyniku
i w tabeli – drugi poziom do porównania.

Wartości optymalne (domyślne, do zmiany w programie):

| Miejsce | Minimalnie | Optymalnie |
|---|---|---|
| Przód strony – klejona (spad) | 3 mm | **8 mm** na stronę (między rozkładówkami 16) |
| Przód – zeszytowa | 3 mm | margines **5 mm** + **przefalc 10 mm** (min. 8–9) |
| Wycinka główek (łącznie) | 6 mm | **8 mm** |
| Brzeg arkusza przy główkach/stopkach skrajnych stron | 3 mm (margines maszyny) | **połowa wycinki główek = 4 mm** (składka po złożeniu równa) |
| Łapki (długie boki) | 2 × 11 mm | **2 × 13 mm** |

**Przefalc (oprawa zeszytowa)** – różnica marginesu brutto przodu pierwszej i ostatniej
strony składki; po złamaniu jedna połowa składki jest dłuższa o przefalc.
Przy układzie 4 stron po szerokości: rozcinka środkowa = 2 × (margines + przefalc),
np. 2 × (5 + 10) = 30 mm → po złożeniu z tyłu 15 mm, z przodu 5 mm.
Przy układzie 2 stron po szerokości: zewnętrzne krawędzie nierówne – margines
i margines + przefalc.

Przykład potwierdzony (2026-12-13): 210 × 297, składka 16 (4 × 2):

- klejona: 4 × 210 + 2 × 4 frez + 4 × 8 spad = **880**; 2 × 297 + 8 + 2 × 13 = **628** → **628 × 880**
- zeszytowa: 4 × 210 + 30 rozcinka + 2 × 5 margines = **880**; 628 → **628 × 880**, przefalc 10 mm

(łapki 13 mm w arkuszu optymalnym – ustalone 2026-12-13 po przykładzie; pierwotnie liczone z 11 mm → 624)

**Przód strony przy łapkach** (zeszytowa, ≥ 4 strony po szerokości): arkusz
„na równo” – równe rozcinki, bez przefalcu (rozcinka = 2 × 13, krawędzie 13 mm);
arkusze cząstkowe po rozcięciu obraca się tak, by tył składki był po stronie
większego marginesu papieru. Np. 165 × 235, składka 32: 4 × 165 + 26 + 2 × 13 = **712 × 974**.
Przy 2 stronach po szerokości – krawędzie nierówne: 13 i 13 + 10 (np. 297 × 210 →
**630 × 872**; potwierdzone, po zmianie brzegów przy główkach na 4 mm).

Brzegi arkusza w wariancie optymalnym wynikają z zasad wycinek (przód klejonej 8 mm,
przód zeszytowej 5 mm, główki 4 mm), nie mniej niż minimalny margines maszyny 3 mm.
Przykład (2026-12-13): 295 × 205 – po wysokości 4 × 205 + 3 × 8 + 2 × 4 = **852**.

**Akcydens** (ustalone 2026-12-13):

| | Minimalnie | Optymalnie |
|---|---|---|
| Wycinka między użytkami (łącznie) | **4 mm** | **6 mm** |
| Łapki (długie boki) | 2 × 11 mm | 2 × 13 mm (potwierdzone) |
| Boki arkusza | 2 × 3 mm | 2 × 3 mm |

Przykład: 226 × 326, 9 użytków (3 × 3) – minimalny 3 × 226 + 2 × 4 + 2 × 11 = **708** ×
3 × 326 + 2 × 4 + 2 × 3 = **992**; optymalny **716 × 996**.

### F3 – Kontrola zbyt dużego arkusza *(etap 3)*
Czy posiadany papier nie jest **za duży** dla danej produkcji: zbyt duże wycinki /
odpady przekraczają ograniczenia sprzętu i automatyzacja procesu nie może być
zachowana. Wtedy program informuje, że arkusz wymaga **przycięcia (oczyszczenia)
do mniejszego formatu**, i podaje ten format.

Do ustalenia: ograniczenia sprzętu (np. maks. odpad / wycinek na boku, formaty
falcerek, przekrawacza).

### Akcydens na zadanym arkuszu *(zrobione 2026-12-15 – Akcydens → „Zadany arkusz”)*
- Dane: format użytku i wymiar arkusza (wpisany albo z listy 500×700, 610×860, 640×900,
  700×1000, 720×1020).
- Pole robocze: arkusz − 2 × łapki (11 / 13) po krótszym boku − 2 × 3 mm boki; wycinka między
  użytkami 4 / 6 mm (min / opt). Włókno dowolne.
- Program szuka **największej liczby użytków** w układzie gilotynowym (dającym się rozciąć
  prostymi cięciami), także **mieszanym** – część użytków obrócona o 90°. Pokazuje rysunek,
  wykorzystanie arkusza, zysk względem najlepszego układu jednolitego i porównanie z innymi arkuszami.
- Przykład: 148 × 210 na 700 × 1000 → 19 użytków (15 + 4 obrócone); jednolicie 18 (6 × 3).

### F5 – Rozpis montażowy *(zrobione 2026-12-17 – zakładka „Rozpis montażowy”)*
Odwrotny kierunek: **zadany arkusz** dla każdego elementu zlecenia → rozmieszczenie i wycinki
gotowe do montażu.
- Elementy: **środek** (zawsze), **okładka**, **naklejki**, **wszywka** (zeszytowa) /
  **wklejka** (klejona) o zadanej liczbie stron (zwykle 4–8). Każdy na własnym arkuszu
  (naklejki zwykle 610 × 430 lub 700 × 500).
- Na arkuszu: największa składka / najwięcej użytków, które się mieszczą.
- **Wycinki stałe** (minimalne lub optymalne), **łapki od dołu stałe**; nadmiar papieru
  idzie na górę arkusza i po równo na boki – do odpadu.
- **Zgodność wycinki głowy (rozcinki górnej):** środek, naklejki, wszywka/wklejka
  i okładka zeszytowa mają tę samą wycinkę główek; okładka klejona +2 mm na stronę.
- Naklejki zeszytowe: rozkładówka 2 × szer. × wys.; **prawa strona rozkładówki przy krawędzi arkusza**
  – brzeg po rozcięciu daje **tylny przefalc** (min. 8 mm / opt. 10 mm + przód). Najwyżej dwie
  rozkładówki w rzędzie; lewa obrócona o 180°, między nimi przody (2 × 3 / 2 × 5 mm).
  Przy jednej rozkładówce prawa strona od strony większego nadmiaru papieru (góra arkusza).
- Naklejki: Klejona – każda naklejka po rozcięciu ma
  **frez po lewej** (zadruk z przodu po otwarciu). Na arkuszu **parami frezem do siebie**: co druga
  naklejka obrócona o 180° (na rysunku strzałka wskazuje główkę), między parą 2 × frez (4 mm) – **jedno cięcie gilotyną**; między parami
  przód (2 × 3 / 2 × 8 mm).
- Wynik: rysunek i **rozpis** po obu osiach (element · wymiar · pozycja od krawędzi):
  od łapek (dół → góra) oraz od lewej do prawej.
- **Poziom optymalny na zadanym arkuszu:** liczba stron / użytków **jak przy minimalnym** (nigdy
  mniejsza składka tylko dla wycinek). Wycinki powiększane w obrębie arkusza – najpierw między
  elementami, potem brzegi – najwyżej do wartości optymalnych, zaokrąglone w dół do 0,5 mm;
  osobno dla każdej osi. Np. 165 × 235 zeszytowa na 700 × 1000: składka 32, rozcinka 18 mm
  (zamiast 6), wycinka główek 8 mm (optymalna).
- **Kontrola brzegów:** przy każdym elemencie program podaje brzegi arkusza (dół = łapki, góra, lewy,
  prawy) i sprawdza, czy przy krawędziach, do których zwrócone są główki/stopki (także obróconych
  naklejek), jest co najmniej wycinka główki (min. 3 / opt. 4 mm). Góra arkusza ma zawsze martwe
  pole maszyny 8-kolorowej (≥ 11 / 13 mm), więc główki zwrócone do góry mają dość papieru.
- **Naklejki drukowane jednostronnie:** łapki tylko na dole (11 / 13 mm), na górze arkusza
  wystarczy margines „góra” (3 mm, jak przy okładce) – nie mniej niż wycinka przy tej krawędzi.
  Np. 165 × 235, arkusz 700 × 500, optymalnie: klejona 8 naklejek (wcześniej 4), zeszytowa 4 (wcześniej 2).
- Plakaty (wszywki rozkładane) – pominięte.

Przykład: 165 × 235, klejona, minimalne – środek na 700 × 1000: składka 32 (4 × 4), od łapek
11 · 165 · 4 · 165 · 6 · 165 · 4 · 165 · góra 15 (4 odpadu); od lewej 21 · 235 · 6 · 235 · 6 · 235 · 6 · 235 · 21.

### F4 – Arkusz okładkowy (oprawa klejona) *(zrobione 2026-12-14 – tryb „Okładka (klejona)”)*
- Dane: format strony, **objętość środka** (liczba stron), papier i gramatura środka,
  opcjonalnie **grubość kartki wpisana ręcznie**, liczba okładek na arkuszu.
- Okładka rozłożona: **2 × szerokość strony + grzbiet** × wysokość strony (bez bigów
  i innych naddatków).
- **Grzbiet = (strony / 2) × grubość kartki + 1,5 mm.** Grubość kartki z tabeli średnich
  wartości wg gramatury (interpolacja). *Wartości orientacyjne – do sprawdzenia przez zamawiającego:*

  | g/m² | 60 | 70 | 80 | 90 | 100 | 115 | 130 | 150 | 170 | 200 | 250 | 300 |
  |---|---|---|---|---|---|---|---|---|---|---|---|---|
  | kreda [mm] | 0,056 | 0,063 | 0,071 | 0,079 | 0,087 | 0,099 | 0,112 | 0,130 | 0,150 | 0,180 | 0,230 | 0,285 |
  | offset [mm] | 0,075 | 0,088 | 0,100 | 0,110 | 0,120 | ~0,131 | ~0,153 | 0,175 | 0,198 | 0,235 | 0,295 | 0,355 |

- Wycinki jak w arkuszu środka (minimalny / optymalny), **góra i dół okładki +2 mm**:
  minimalnie 3 + 2 = 5 mm na krawędź, optymalnie 4 + 2 = 6 mm. Przód – spad jak strony
  (3 / 8 mm, potwierdzone). Włókno równolegle do grzbietu (potwierdzone).
- Okładka drukowana na maszynie 5-kolorowej z obracaniem przez mierzycę: łapki tylko na
  dole arkusza, na górze minimum 3 mm.
- **Uszlachetnianie okładki** (brzeg arkusza = większa z wartości: wycinka albo margines):

  | Uszlachetnianie | Góra arkusza | Boki | Dół (łapki) |
  |---|---|---|---|
  | brak / lakier UV całościowy | 3 mm | 3 mm | 11 / 13 mm (min / opt) |
  | folia | 8 / 10 mm (min / opt) | 8 / 10 mm | 11 / 13 mm |
  | folia + lakier UV wybiórczy | 8 / 10 mm | 8 / 10 mm | **18 / 20 mm** |

- **Pełny format / pół formatu** (wybór): pełny format = najwięcej okładek mieszczących się
  w maszynie, w dowolnym układzie kolumn × rzędów (np. 1 × 3 – okładki „leżące”). **Pół formatu
  = najwyżej połowa użytków pełnego formatu, na arkuszu do 510 × 720** (zwykle od 430 × 610).
  Np. 165 × 235: pełny 8 (698,8 × 980), pół 4 (496 × 690,8); 210 × 297: pełny 4, pół 2;
  280 × 250 zeszytowa: pełny **3** okładki 1 × 3 (574 × 768), pół 1.

Przykład: 165 × 235, 160 str., kreda 115 g → grzbiet 80 × 0,099 + 1,5 = 9,4 mm,
okładka 339,4 × 235; 4 okładki (2 × 2):

| Uszlachetnianie | Minimalny | Optymalny |
|---|---|---|
| brak / UV całościowy | 496 × 690,8 | 501 × 710,8 |
| folia | 499 × 700,8 | 505 × 714,8 |
| folia + UV wybiórczy | 506 × 700,8 | 512 × 714,8 |

### F4b – Arkusz okładkowy (oprawa zeszytowa) *(zrobione 2026-12-14 – tryb „Okładka” → Zeszytowa)*
- Okładka rozłożona: **2 × szerokość strony** × wysokość strony (bez grzbietu).
- Wycinki **jak w arkuszu środka** dla oprawy zeszytowej (minimalny / optymalny), **bez +2 mm**:
  minimalnie główka 3 mm i przód 3 mm na krawędź; optymalnie główka 4 mm i przód 5 mm
  (przód 5 mm potwierdzony). Na brzegu arkusza obowiązuje większa z wartości:
  wycinka albo margines wynikający z uszlachetniania (np. folia: boki 8 / 10 mm).
- Uszlachetnianie, łapki, góra arkusza, boki i liczba okładek (4 / 8) – jak w oprawie klejonej.

Przykład: 165 × 235, 4 okładki, bez uszlachetniania → minimalny **490 × 672**, optymalny **495 × 680**;
folia → 495 × 682 / 501 × 690; folia + UV wybiórczy → 502 × 682 / 508 × 690.

### Sprawdzanie papieru resztkowego (łączy F2 i F3)
Produkcja często pracuje na papierach resztkowych. Użytkownik wpisuje wymiar
posiadanego arkusza (i kierunek włókna), a program odpowiada:

- czy praca się mieści, a jeśli tak – jaka największa składka / ile użytków,
- czy kierunek włókna jest zgodny z grzbietem,
- ile zostaje zapasu na każdym boku,
- na jakim poziomie: minimum / komfort (F2) / za duży – do przycięcia (F3).

### Do wzbogacenia F2/F3 (zasady do ustalenia)
- **Przefalc** w składce oprawy zeszytowej – różnica marginesu między pierwszą
  (przednią) a ostatnią stroną składki.
- **Gramatura papieru** – *zrobione 2026-12-14*. Dane wejściowe: rodzaj papieru
  (kreda / offset) i gramatura (zawsze znana; wolumen nie zawsze). Największa składka
  do falcowania (potwierdzone):

  | Papier | Gramatura | Największa składka do falcowania |
  |---|---|---|
  | Kreda | do 115 g | 32 |
  | Kreda | 130 g (do < 150) | 16 |
  | Kreda | 150–170 g | 8 |
  | Kreda | od 200 g (np. 210) | **4** *(granica 200 g – założenie)* |
  | Offset | do 90 g | 32 |
  | Offset | 100–115 g | 16 (32 „nie zawsze” – ostrzeżenie) |
  | Offset | 120 g | 16 *(między progami – założenie)* |
  | Offset | 130 g – < 200 g | 8 |
  | Offset | od 200 g | 4 *(założenie – do potwierdzenia)* |

  Program liczy arkusz dla największej składki mieszczącej się w maszynie; jeśli
  papier jest za gruby, informuje, na ile części arkusz jest rozcinany do falcowania
  (np. kreda 150 g, arkusz 16 → 2 × 8). Wymiar arkusza bez zmian *(założenie)*.
  Arkusz 64 zawsze rozcinany (min. 2 × 32). Składka 12 jest **zawsze falcowana z 12** – niezależnie od gramatury (potwierdzone).

## 12. Decyzje i stan prac

- 2026-12-13: wyniki dla oprawy zeszytowej i klejonej pokazywane obok siebie.
- 2026-12-15: widok rozdzielony – zakładki „Oprawa klejona”, „Oprawa zeszytowa”, „Akcydens”; w oprawach przełącznik „Środek (składki) / Okładka”. Każdy widok pokazuje tylko wybraną oprawę (zastępuje wyniki obok siebie).
- 2026-12-13: wzory potwierdzone na przykładach 165 × 235 i 226 × 326.
- 2026-12-13: plan funkcji F1–F3 (p. 11); F1 – minimalny arkusz – ma pierwszeństwo.

- 2026-12-13: zbudowana F1 – `index.html` (jeden plik, działa w przeglądarce offline).
- 2026-12-13: kierunek oprawy wynika z kolejności wymiarów (szer. × wys., grzbiet wzdłuż wysokości).
- 2026-12-13: dodany wariant ułożenia składki 2 × 4 (i 4 × 8).
- 2026-12-13: dodane składki 12 i 24 (2 × 12), np. dla formatu 210 × 210
  (optimum 24: zeszytowa 664 × 852, klejona 664 × 860).
- 2026-12-13: arkusz 64-stronicowy jest **zawsze rozcinany** na mniejsze części –
  na 2 × 32, a przy wyższej gramaturze jeszcze drobniej (gramatura → F2). Program
  pokazuje „rozcinany na 2 × 32” i linię rozcięcia na rysunku. Do decyzji po obejrzeniu.
- 2026-12-13: dylemat 12 vs 16 dotyczy formatów zbliżonych do kwadratu (np. 210 × 210,
  228 × 228). Program wskazuje największą składkę, a gdy jest nią 12/24, podpowiada
  „Do rozważenia: składka 16 → …” (i odwrotnie). Wynik 210 × 210 potwierdzony.
- 2026-12-13: F2 – arkusz optymalny (klejona: spad 8 mm; zeszytowa: przefalc 10 mm; główki 8 mm).
- 2026-12-13: F2 – łapki w arkuszu optymalnym 2 × 13 mm (minimalny bez zmian: 2 × 11).
- 2026-12-13: F2 – brzeg przy główkach = połowa wycinki główek (4 mm), bez osobnego marginesu 5 mm.
- 2026-12-13: akcydens – wycinka 4 mm (minimalnie) / 6 mm (optymalnie).

Następny krok: sprawdzenie F1 na prawdziwych zleceniach; potem F2 (arkusz optymalny).

- **Strzałki główki (rysunki):** na każdej stronie środka, na każdej połowie okładki (tył i przód) oraz na naklejkach i wszywkach/wklejkach jest niebieska strzałka wskazująca główkę. Niebieskie paski przy główkach zostają. Akcydens nie ma strzałek. Ustalenie 2026-12-17.
- **Rozpis montażowy – środek i wszywka/wklejka na zadanym arkuszu (2026-12-19):** druk na maszynie 8-kolorowej, więc łapki u góry i u dołu takie same, min. 11 mm. Liczba stron jak przy arkuszu minimalnym (na obu poziomach). Wolne miejsce: najpierw wycinki między stronami – najwyżej do wartości optymalnych, żeby oprawa nie była utrudniona; wycinka główek najwyżej taka, przy której okładka (ta sama wycinka, w klejonej +2 mm na stronę) mieści się na swoim arkuszu z tą samą liczbą okładek – w razie potrzeby wycinka środka jest zmniejszana. Potem brzegi do optymalnych, a reszta po równo na oba brzegi każdej osi (zapas). Okładka i naklejki bez zmian: nadmiar na górę arkusza i po równo na boki.
- **Okładka a złożona składka (2026-12-19):** brzegi arkusza środka (łapki 11 mm i więcej, marginesy) zostają przy złożonej składce i wliczają się do jej główki/stopki. Okładka klejona musi mieć główkę i stopkę o 2 mm większe niż złożona składka (zeszytowa – nie mniejsze). Program liczy główkę i stopkę składki (brutto) i z nich wymagane brzegi okładki; okładka ma rzędy na przemian (główka–główka, stopka–stopka). Jeśli na papierze okładkowym mieści się przez to mniej okładek, program ostrzega i podaje potrzebny arkusz okładki (albo przycięcie arkusza środka).
- Środek: nadmiar na osi główek idzie równo na stopki (brzegi i wycinka stopka–stopka), żeby stopka składki – a więc i okładka – była jak najmniejsza. Przykład 165×235 na 1000×700: brzegi 11, wycinka stopek 22, główki 8 → składka 4 / 11 mm; okładka klejona 6 / 13 mm – 4 okładki wymagają arkusza ≥ 508 × 690,8 (na 500 × 700 tylko 2).
- **Zmiana 2026-12-19 (przykład zamawiającego) – zastępuje rozkład „najpierw wycinki do optymalnych” i „reszta na stopki”:** w rozpisie montażowym wolny papier środka idzie **po równo na marginesy wszystkich stron** danej osi (brzeg = jeden margines, wycinka między stronami = dwa); frez stały; łapki ≥ 11 mm, góra = dół. W oprawie zeszytowej po równo tylko główki i stopki (przody – z przefalcem jak wcześniej).
  Okładka: każda okładka ma główkę i stopkę = margines złożonej składki środka + 2 mm (klejona); to, co zostaje na osi główek, idzie po równo na brzegi arkusza okładki; przody okładek po równo.
  Przykład: 210×297 klejona, środek na 900×650: szerokość 4 × 210 + 2 × 4 frez = 848, (900 − 848) / 4 = 13 mm na przód; wysokość 2 × 297 = 594, (650 − 594) / 4 = 14 mm na główkę/stopkę (łapki 14, wycinka 28). Okładka 2 × 210 + 4 grzbiet = 424 × 297 na 900×670: przody (900 − 848) / 4 = 13; główka/stopka 14 + 2 = 16; brzegi (670 − 2 × (16 + 297 + 16)) / 2 + 16 = 22, wycinka 32. Papier okładkowy musi być na wysokość o 4 × 2 = 8 mm większy niż środek (2 rzędy okładek).
- **Przefalc okładki zeszytowej (2026-12-19):** rozkładówka okładki ma na jednym przodzie przefalc (min. 8, opt. 10 mm; przód 3 / 5 mm). Rozkładówki układane są tak, żeby przód z przefalcem leżał przy krawędzi arkusza i wykorzystywał martwe pole łapek (brzeg = większa z wartości: przód + przefalc albo margines); dwie rozkładówki obok siebie – przefalcami na zewnątrz, między nimi zwykły spad. Przy jednej rozkładówce przefalc przy łapkach (dół), u góry sam przód. Przykład 165×235: pełny format 8 okładek (2 × 4) 688 × 964 – przefalce na łapkach 11 + 11; pół formatu 4 okładki 490 × 688.
- Pół formatu: program szuka układu mieszczącego się w 510 × 720 wśród wszystkich ułożeń (nie tylko najmniejszego).
- **Pierwszeństwo przefalcu na łapkach (2026-12-19, decyzja zamawiającego dla 148×210):** okładka zeszytowa – układ z rozkładówkami w poprzek łapek (przefalc na łapkach) ma pierwszeństwo, jeśli daje najwyżej o 1 okładkę mniej niż układ z przefalcem przy bokach arkusza; inaczej program bierze więcej okładek. Program zawsze pisze, gdzie wypada przefalc i ile okładek dałby drugi wariant. Przykłady: 148×210 pełny format 8 (620 × 864) zamiast 9; pół formatu 3 (310 × 648) zamiast 4; 165×235 pół formatu 4 z przefalcem przy bokach (na łapkach tylko 2). Tak samo w rozpisie montażowym.
- **Ułożenie okładek zeszytowych (2026-12-19):** w rzędzie rozkładówek (wzdłuż grzbietu) wszystkie okładki leżą tak samo – przefalcem do tej samej krawędzi arkusza; rozkładówki po drugiej stronie są obrócone o 180°. Przykład 148×210, 2 × 4 na 620 × 864: górny rząd główką w prawo (przefalc u góry arkusza), dolny w lewo (przefalc na łapkach). Główka = kierunek przefalcu obrócony o 90° w prawo (przefalc na przodzie tylnej okładki). Między okładkami w rzędzie wycinka główka–stopka.
- **Przefalc okładki na zadanym arkuszu (2026-12-19):** wolny papier na osi przodów idzie po równo na przody, a przody z przefalcem rosną razem z nimi – przefalc (przód z przefalcem − przód tej samej rozkładówki) celuje w ok. 10 mm i nie maleje przy rozkładaniu nadmiaru. Wcześniej nadmiar szedł tylko na przody w rozcince i przefalc spadał (np. 15 − 9 = 6 mm). Program pokazuje przefalc okładki; poniżej 6 mm – ostrzeżenie, poniżej 10 mm – informacja. Przykład 148×210 na 700×500: przody z przefalcem 32, rozcinka 44 (2 × 22) → przefalc 10 mm.
- Przefalc okładki poniżej 6 mm: tylko ostrzeżenie, liczba okładek bez zmian (decyzja zamawiającego 2026-12-19).
- **Maksymalny przefalc 13 mm (2026-12-19, parametr „Przefalc – maksymalny”):** przefalc okładki zeszytowej nie może przekroczyć 13 mm. Gdy brzeg z przefalcem jest duży (np. łapki 18–20 mm przy folii + UV wybiórczym), przody bez przefalcu są podnoszone do (brzeg − 13). Przykład 148×210, folia + UV wybiórczy, arkusz minimalny: łapki 18 z przefalcem, rozcinka 10 (2 × 5) → przefalc 13 i 6 mm, arkusz 631 × 874. W rozpisie przefalc powyżej 13 mm – ostrzeżenie; przy naklejkach zeszytowych nadmiar ponad 13 mm do odcięcia.
- **Przefalc – progi (2026-12-19, korekta zamawiającego):** okładki do szycia montujemy zawsze tak, żeby **tył był dłuższy od przodu** (przefalc > 0). 10 mm to cel, nie minimum; **8 mm to granica klasycznego przefalcu** – poniżej program wyraźnie ostrzega (⚠), przy 0 – ostrzeżenie, że tył nie jest dłuższy. Maksimum 13 mm. Gdy program podnosi przody z powodu maksimum, podnosi też przefalc pozostałych rozkładówek do co najmniej 8 mm (min.) / 10 mm (opt.). Przykład 148×210, folia + UV wybiórczy, minimalny: 18 łapki z przefalcem · 10 rozcinka · 13 przód z przefalcem → przefalc 13 i 8 mm, arkusz 633 × 874. Opis przefalcu także w zakładce „Okładka”.
- **Wyniki bez zaokrąglania** (decyzja 2026-12-19).
- **Obwód cylindra (2026-12-19, parametr „Zadruk po obwodzie cylindra”, domyślnie 696 mm):** guma na cylindrze ma 700 mm obwodu, po wypracowaniu (ok. 2 mm) odbija realnie ok. 696 mm. Na osi łapek (krótszy bok arkusza) strony i wycinki między łapkami muszą zmieścić się w 696 mm – sprawdzane przy arkuszu minimalnym i optymalnym (środki, okładki, naklejki, akcydens); na zadanym arkuszu wycinki na tej osi rosną najwyżej do tej granicy, reszta papieru idzie na łapki. Przykład 190×227, 3 rzędy na arkuszu 720: 3 × 227 + 2 × 7,5 = 696, łapki 2 × 12 (wcześniej wycinki 8,5 → 698 – za dużo).
- **Obwód cylindra – progi (2026-12-19):** zadruk do 696 mm – normalnie; 696–700 mm – układ dopuszczalny, ale z wyraźnym ostrzeżeniem („uprzedź maszynistę i sprawdź, czy obecnie da się drukować więcej niż 696 mm”); powyżej 700 mm – zadruk się nie mieści (komunikat mówi o zadruku, nie o arkuszu; arkusz na tej osi może mieć do 720 mm). Parametry „Zadruk po obwodzie cylindra” (696) i „Obwód cylindra – maksimum” (700). Papier na tej osi najwyżej 720 mm. Na zadanym arkuszu program sam nie przekracza 696 mm (wycinki rosną najwyżej do tej granicy); jeśli już minimalne wycinki dają więcej – ostrzeżenie. Przykład 190×228,5, składka 24 (3 rzędy): 3 × 228,5 + 2 × 6 = 697,5 mm → arkusz 719,5 × 780 z ostrzeżeniem.
