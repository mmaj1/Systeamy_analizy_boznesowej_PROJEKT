# Dashboard Power BI (część 4)

Plik: `SAB_projekt.pbip`. Strony w kolejności:

1. **Dashboard – strategiczny**: porównanie 15 miast dla komitetu inwestycyjnego.
2. **Dashboard – analityczny**: segmenty, cel drill-through z miasta.
3. **EDA – rozkłady** i 4. **EDA – rentowność**: strony robocze z etapu 2.

Pustą „Strona 1” z szablonu usunąłem.

## Strona 1: Dashboard – strategiczny

| Element | Typ | Pytanie klienta | Rola |
|---|---|---|---|
| Filtry: Miesiąc, Segment metrażu, Województwo | fragmentatory (lista rozwijana) | wszystkie | zawężenie analizy |
| 5 kart KPI: rentowność, cena m², czynsz m², obciążenie płacy, nowa podaż | karty | P1, P3 | najważniejsze liczby na jednym ekranie |
| Ranking miast wg rentowności (zielone ≥ 6%, szare poniżej) | wykres słupkowy, kolor z miary `Kolor rentownosci` | P1 | które 3 miasta |
| Rentowność × obciążenie płacy, bąbelek = liczba ofert najmu, czerwone > 30% | wykres punktowy (bąbelkowy) | P1, P3 | zastępuje mapę z wireframe'u |
| Trend ceny i czynszu za m² jako indeks (08.2023 = 100, 11.2023 = 100) | wykres liniowy | P1 (kontekst) | ceny rosną szybciej niż czynsze |
| Macierz ryzyka: obciążenie płacy × nowa podaż | wykres punktowy | P3 | gdzie ryzyko pustostanów |

Interakcje:
- **kliknięcie miasta** filtruje resztę strony,
- **prawy przycisk na mieście → Przejdź do → Dashboard – analityczny** (drill-through),
- **podpowiedzi** na rankingu pokazują liczbę ofert najmu i sprzedaży.

## Strona 2: Dashboard – analityczny

| Element | Typ | Pytanie klienta |
|---|---|---|
| Filtry: Miasto, Miesiąc; przycisk „Wróć” | fragmentatory, przycisk | – |
| Karty: rentowność, liczba ofert najmu, zmiana czynszu, zmiana ceny | karty | P1 |
| Heatmapa rentowności miasto × metraż | macierz z formatowaniem warunkowym | P2 |
| Rentowność wg odległości od centrum (zielone ≥ 6%) | wykres kolumnowy | P2 |
| Wpływ cech na czynsz i cenę za m² (tabela `D_Cecha`) | wykres słupkowy, 2 serie | P2 (pytanie analityczne 6) |
| Szczegóły miast: rentowność, ceny, obciążenie, saldo migracji, podaż, liczba ofert | tabela | P1, P2 |

## Zmiany w modelu dla dashboardu

- `D_Cecha`: tabela rozłączna (7 cech) do wykresu wpływu cech.
- Miary:
  - `Indeks ceny m2` i `Indeks czynszu m2`,
  - `Kolor rentownosci` i `Kolor ryzyka` (formatowanie kolorów),
  - `Premia czynszu` i `Premia ceny`.
- Poprawka w `Zmiana ceny m2 %` i `Zmiana czynszu m2 %`: dodane `REMOVEFILTERS(D_Kalendarz)`. Bez tego filtr miesiąca dawał puste wartości.
- `Obciazenie placy` zawsze liczy czynsz mieszkania 40–60 m², niezależnie od filtra segmentu.

## Wartości kontrolne (bez filtrów)

Policzone w Pythonie tymi samymi definicjami. W Power BI powinny wyjść takie same.

| Wizualizacja | Wartość |
|---|---|
| Karta: rentowność brutto | 5,85% |
| Karta: cena za m² / czynsz za m² | 12 989 zł / 65,94 zł |
| Ranking: najwyższa / najniższa | Radom 7,49% / Kraków 4,90% |
| Obciążenie płacy > 30% | Warszawa 35,5%, Wrocław 30,8% |
| Trend 06.2024 | indeks ceny 123,0, indeks czynszu 98,5 |
| Rentowność wg odległości (wszystkie miasta) | < 2 km 6,54%, 2–5 km 5,96%, 5–10 km 5,64%, > 10 km 5,60% |
| Premia czynszu / ceny (wszystkie miasta) | stan premium +28,0% / +29,9%; winda +18,6% / +31,9%; uczelnia < 1 km +7,7% / +0,9%; ochrona +2,7% / +17,1% |

Premie liczone łącznie dla wszystkich miast mieszają efekt miasta (np. więcej wind w droższej Warszawie). Interpretuj je po wybraniu jednego miasta: drill-through albo filtr Miasto.

## Test użyteczności (do wykonania i opisania w raporcie 1.0)

- [ ] Czy każde z pytań P1–P3 da się odczytać w 30–60 s bez pomocy zespołu?
- [ ] Czy filtr Miesiąc nie „psuje” kart (rentowność przed 11.2023 = pusta, bo nie ma najmu)?
- [ ] Czy drill-through z rankingu i z macierzy ryzyka przenosi wybrane miasto?
- [ ] Czy wartości kart zgadzają się z tabelą kontrolną powyżej?
- [ ] Czy podpis „ceny ofertowe, nie transakcyjne” jest widoczny na obu stronach?
