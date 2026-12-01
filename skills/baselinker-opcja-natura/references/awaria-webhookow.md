# Awaria webhooków BL → backoffice: rozpoznanie i naprawa

BL wywołuje backoffice akcją „Wywołaj URL” (`automaty.md`, sekcja 0). Kiedy to wywołanie nie dochodzi, BL działa dalej normalnie: statusy, etykiety i maile idą, ale trzy rzeczy stają:

| Co staje | Hook backoffice | Skutek |
| :-- | :-- | :-- |
| rozchód w magazynie firmy | `UPDATE_WAREHOUSE` | spakowane zamówienia nie schodzą ze stanu, `77969` puste |
| etap zamówienia B2B w Biginie | `STATUS_UPDATE` | Bigin stoi na starym etapie albo zamówienia w nim nie ma |
| punkty lojalnościowe | `ORDER_DELIVERED` | klientka z `78698` = TAK nie dostaje punktów po doręczeniu |

## 1. Jak rozpoznać

Wystarczą dwa z tych objawów naraz:

- zamówienia w statusach po spakowaniu (`10476`, `10475`, `10455`, `9888`, `17910`, `10468`) z pustym `77969`, a w magazynie firmy bez rozchodu (kontrola A1 w `kontrole.md`);
- seria alertów na `#baselinker-bot`: „Błąd podczas przyznania punktów lojalnościowych dla zamówienia numer: …” albo „błąd wywołania URL magazynu”;
- zamówienia B2B ze świeżą zmianą statusu, a w Biginie stary etap albo brak dealu (kontrola D8);
- wykrzyknik przy „Ściągnij z magazynu” w historii automatycznych akcji wielu zamówień naraz.

Pojedyncze zamówienie z pustym `77969` to zwykle sprawa dla lidera hubu (A1). Awaria to **wiele zamówień od jednej godziny**.

## 2. Czego nie robić w czasie awarii

- **Nie klikać „Ściągnij z magazynu” (`21866`) masowo ani nie ponawiać go agentem.** Wywołuje ten sam niedziałający URL, a po naprawie BL grozi podwójnym rozchodem.
- **Nie ustawiać `77969` ręcznie.** To pole ustawia naprawa dopiero po potwierdzeniu rozchodu w magazynie firmy.
- **Nie wołać webhooka backoffice z pominięciem workflow naprawczego** (np. `curl`). Workflow ma zabezpieczenia przed podwójnym rozchodem, a goły webhook ich nie ma.

## 3. Kto naprawia i czym

Naprawę robi właściciel systemów workflow n8n `baselinker_awaria_hooki`. Ten workflow woła **ten sam** endpoint backoffice, który powinien był wywołać BL, sprawdza skutek w magazynie firmy i w punktach, a potem zapisuje ślad w BL:

- `77969` = TAK (tylko gdy rozchód naprawdę zszedł);
- **gwiazdka 5**: lider hubu filtruje po niej i robi „Zrealizuj zamówienie” (zdjęcie rezerwacji w BL, czego API nie umie);
- w uwagach sprzedawcy dopisek „DA: magazyn poprawiony przez API (awaria BL …)”, żeby operator wiedział, że mimo wykrzyknika w historii zamówienie jest załatwione.

Tryby naprawy:

| Tryb | Co naprawia | Statusy BL | Warunki |
| :-- | :-- | :-- | :-- |
| `magazyn` | rozchód + `77969`, gwiazdka, uwaga | `10476, 10475, 10455, 9888, 17910, 10468` | `77969` puste, są produkty, nie Amazon FBA, brak rozchodu w magazynie firmy |
| `bigin` | etap B2B w Biginie | B2B w statusach z mapy etapów (`przeplywy.md`, 2a) | ten sam status nie idzie drugi raz |
| `punkty` | punkty lojalnościowe | `17910, 10468` | `78698` = TAK, punkty za zamówienie niepotwierdzone |
| `wszystko` | wszystkie trzy | | |

Zabezpieczenia: workflow nie wyśle drugi raz rozchodu dla zamówienia, które ma już rozchód albo dla którego hook już poszedł. Ponowne uruchomienie jest bezpieczne.

## 4. Co robi agent

**Każdy agent (bez dostępu do workflow):**

1. Rozpoznaje awarię (sekcja 1) i podaje zakres: od kiedy, ile zamówień w każdej kategorii.
2. Zbiera **numery zamówień BL** według trybu, np. numery z alertów punktów na `#baselinker-bot` dla trybu `punkty`, B2B z rozjazdem w Biginie dla trybu `bigin`.
3. Przekazuje listę właścicielowi systemów z trybem i oknem czasowym. Niczego nie naprawia sam.

**Agent z dostępem do workflow** (dziś tylko Claude Code właściciela systemów; adres i klucz w jego lokalnej konfiguracji, nigdy w czacie ani w plikach):

1. **Sprawdź:** wywołanie z `dry_run: true`, trybem i `tylko_id` (lista numerów) albo `okno_od` (data, czas PL). Odpowiedź przychodzi od razu: plan (zamówienie, akcja, powód), problemy, ostrzeżenia.
2. **Pokaż plan człowiekowi** i poczekaj na zgodę. Plan musi pasować do trybu, np. w trybie `punkty` same `ORDER_DELIVERED`.
3. **Napraw:** to samo wywołanie z `dry_run: false`. Odpowiedź „naprawa w toku” z `execution_id`. Rozchód czeka w kolejce backoffice, więc wynik sprawdzasz po ok. 3 minutach.
4. **Zweryfikuj** w `baselinker.akcje` po `execution_id`: każde `UPDATE_WAREHOUSE` ma `KONTROLA ok` „rozchód widoczny…”, każde `ORDER_DELIVERED` ma „punkty CONFIRMED”. Bigin sprawdź w Biginie po `baselinkerOrderId`.
5. Jeśli coś czeka na rozchód (`czeka_na_rozchod`), uruchom ponownie później. Hook nie pójdzie drugi raz, dojdą tylko pola i gwiazdka.

## 5. Ślad i otwarte problemy

Workflow zapisuje wszystko w bazie on_brain, schemat `baselinker`:

- `baselinker.akcje`: każde wywołanie i jego wynik (kto, kiedy, `execution_id`, `incydent`);
- `baselinker.v_problemy`: zamówienia z otwartymi problemami, ostatni znany stan.

Kody problemów:
- magazyn: `brak_rozchodu`, `czeka_na_rozchod`, `pole_77969_puste`, `blad_hooka_magazyn`, `blad_zapisu_bl`, `zwrot_bez_przywrocenia`;
- Bigin: `bigin_do_synchronizacji`, `blad_hooka_bigin`;
- punkty: `punkty_niepotwierdzone`, `brak_pozycji_punktow`, `blad_hooka_punkty`.

## 6. Po awarii

- Lider hubu: filtr gwiazdki 5 → „Zrealizuj zamówienie”.
- Alerty BL o punktach, które przyszły **po** naprawie danego zamówienia, można zignorować, jeśli punkty są już potwierdzone.
- Rozjazdy w Biginie sprzed awarii (kontrola D8) naprawia się tym samym trybem `bigin` z `tylko_id`.
