# Format arkusza

Kalkulator minimalnego i optymalnego formatu arkusza do druku offsetowego. Dla podanego formatu
netto strony liczy najmniejszy arkusz dla oprawy **zeszytowej** i **klejonej**
(obok siebie) albo dla **akcydensu**, z wycinkami, frezem, martwym polem maszyny
i kierunkiem włókna zgodnym z grzbietem.

## Jak uruchomić

Pobierz plik `index.html` (przycisk *Code → Download ZIP* albo otwórz plik i *Download raw file*)
i otwórz go dwuklikiem w przeglądarce. Nie wymaga instalacji ani internetu
(bez internetu użyje zastępczej czcionki).

## Zasady obliczeń

Opisane w [SPEC.md](SPEC.md). Domyślne wartości (można zmienić w programie,
sekcja *Parametry technologiczne*):

| Parametr | Wartość |
|---|---|
| Wycinka na stronę | 3 mm (między stronami 6 mm) |
| Frez na stronę (klejona) | 2 mm (w rozkładówce 4 mm) |
| Martwe pole długich boków | 2 × 11 mm |
| Margines krótszych boków | 2 × 3 mm |
| Maszyna | 720 × 1020 mm |
