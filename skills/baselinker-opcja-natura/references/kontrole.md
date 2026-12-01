# Kontrole: nieprawidłowe przepływy

Każda kontrola: **reguła → jak sprawdzić → wyjątki → komu przekazać** (role w `SKILL.md`; „zwroty” i „pakowanie” to osoby z teamu e-com, które prowadzą daną sprawę, a przy wątpliwości lider hubu).

- Kontrolę robisz na prośbę, w oknie operacyjnym (`zapytania.md`, sekcja 6; np. Wysłane: 7 dni), chyba że ktoś prosi o szerszy zakres, albo z harmonogramu jako **kontrolę codzienną** (sekcja F).
- Na prośbę: najpierw liczby i numery przez `ask_agent`, potem szczegóły pojedynczych zamówień. `ask_agent` bez uprawnień do pól własnych: `getOrders` z `include_custom_extra_fields: true`, po statusie i oknie.
- Dni robocze liczysz w kalendarzu polskim (bez weekendów i świąt), od `date_in_status`.
- Wyniki nie trafiają same do arkuszy hubu.

Wynik: tabela `order_id | numer (ON-… / ON-B2B__…) | kanał | status od kiedy | co jest nie tak | dowód | do kogo`, bez adresów i telefonów. Link do zamówienia: `zapytania.md`, sekcja 1. Oddziel „błąd” (reguła złamana, dowód w danych) od „do sprawdzenia” (sygnał). Niczego nie poprawiasz w trakcie kontroli.

## A. Magazyn

| # | Reguła | Jak sprawdzić | Wyjątki | Do kogo |
| :-- | :-- | :-- | :-- | :-- |
| A1 | Zamówienie spakowane lub dalej (`10476`, `10475`, `10455`, `9888`, `294156`, `17910`, `10468`) ma rozchód | z konektorem analityk: ID BL kandydatów w jednym wywołaniu `analityk_rozchod_zamowien` (`od` pomiń, domyślnie 14 dni; maks. 1000 ID na wywołanie); `ma_rozchod = false` to brak rozchodu w magazynie firmy (na żywo). Zanim zgłosisz, sprawdź to zamówienie w `getOrders` (wyjątki, pole `77969`). Bez konektora: `ask_agent` „order_id w statusie X bez pola 77969 = TAK”, potwierdzenie w historii (brak `log_type` 16 kilka sekund po zmianie na Spakowano, ostatnie 3 dni). Ponowienie „Ściągnij z magazynu” (`21866`): agent tylko według `zapisy.md`, sekcja 4 (`77969` puste i brak rozchodu w konektorze analityk), po zgodzie, raz; lider hubu w panelu, gdy produkty są nadal zarezerwowane (klepsydra), a historia akcji pokazuje błąd. Bez tych śladów ponowienie grozi podwójnym rozchodem. **Wiele zamówień naraz od jednej godziny = awaria webhooków: nie ponawiaj, idź do `awaria-webhookow.md`** | Amazon FBA (`338916`); zamówienia bez pozycji; same próbki za 0 zł; rozliczenie komisu `294244` | lider hubu; gdy ponowienie nie pomoże albo nie ma klepsydry → właściciel systemów |
| A2 | Zwrot zamknięty (`324032`, `325481`) ma `77970` = TAK | pole w `getOrders` | paczka zaginiona (nie wróciła) | zwroty |
| A3 | Zwrot wysłany ponownie tym samym zamówieniem nie ma przywróconych stanów | zamówienie po statusie zwrotu znów w kolejce wejściowej albo `9888` (historia, `log_type` 18) z `77970` = TAK | | zwroty: po przywróceniu stanów wysyłka musi iść nowym zamówieniem |
| A4 | Częściowy zwrot albo uszkodzenie ma korektę magazynu po przywróceniu stanów | `77970` = TAK, w uwagach mowa o części albo uszkodzeniu, a brak wzmianki o korekcie (zdjęcie sztuk u klientki, kasacja, outlet) | | zwroty |
| A5 | Zamówienie cofnięte po rozchodzie ma wyjaśniony towar | `77969` = TAK, a zamówienie wróciło do `313961`, kolejki wejściowej albo `9889`; w historii `log_type` 10 (usunięta paczka) | wstrzymanie z towarem odłożonym, opisane w uwagach | lider hubu: towar zszedł ze stanu firmy, a nie wyjechał; anulowanie wymaga przywrócenia stanów |
| A6 | Rezerwacje produktu w BL nie przekraczają stanu | `getInventoryProductsStock` (`inventory_id` 28851, bez filtra): `reservations` większe niż `stock` w magazynie `bl_37121`. Dla takich produktów nazwa i EAN z `getInventoryProductsList` (`filter_id`), stan firmy w konektorze analityk (`analityk_produkt` po EAN). Sprawa produktu: nazwa, stan BL, rezerwacje, stan firmy. Które zamówienia rezerwują, API nie pokazuje (tylko panel) | produkty techniczne ze stale ujemnym stanem: „Pakowanie święta”, „pakowanie uniwersalne” | lider hubu (wstrzymanie sprzedaży albo zamówień do dostawy ustala z właścicielem systemów) |

## B. Wysyłka i tracking

| # | Reguła | Jak sprawdzić | Wyjątki | Do kogo |
| :-- | :-- | :-- | :-- | :-- |
| B1 | Rano brak niewyjaśnionych zamówień w `10455` z poprzedniego dnia roboczego | `ask_agent` o order_id w `10455` sprzed dziś; `getOrderPackages`: kod 1 = kurier nie zabrał | paleta z uzgodnionym odbiorem; paczki spakowane po ostatnim odbiorze | lider hubu |
| B2 | `9888` krócej niż 2 pełne dni robocze | jak wyżej dla `9888`; pilne kody: 3, 7, 8, 9, 12 | komis `294156`; zagranica | zwroty (kontakt z klientką) |
| B3 | Status zgodny z trackingiem (Wysłane ustawia skan kuriera, Dostarczone informacja o doręczeniu z API przewoźnika) | tylko `10455` i `9888`: `9888` przy kodzie 5 = doręczenie nie dotarło do BL; `10455` przy kodzie innym niż 0, 1, 10 = skan nie przestawił statusu. Tracking jednym `getCourierPackagesStatusHistory` na 100 paczek. Statusów `17910` i `10468` nie sprawdzasz: paczki doręczone nie są sprawą kolejki | odbiór osobisty (bez trackingu) | właściciel systemów |
| B4 | Zamówienie w `9888` ma list w BL | `delivery_package_nr` pusty i brak paczek w `getOrderPackages` | odbiór osobisty, dowóz własny | lider hubu: paczka nadana poza zamówieniem, automatyczne wiadomości nie poszły |
| B5 | Kurier zgodny z wymaganiami klienta B2B | wymagania klienta (Bigin / wiadomość na `#baselinker-bot`) vs `courier_code` paczki | brak zapisanego wymagania klienta: wtedy nie zgłaszasz. Sama różnica między metodą wysyłki w zamówieniu a kurierem paczki nie jest błędem | lider hubu przed nadaniem |
| B6 | Paleta spakowana w 3 dni robocze | B2B w `9886` z dostawą paletową starsze niż 3 dni robocze | termin uzgodniony z klientem | lider hubu |
| B7 | Sklep: opłacone do 12:00 wychodzi tego dnia (pakowalnia 12:15, BL sprawdzany do ok. 12:30) | `10454` z `date_add` dziś przed 12:00, po południu nadal bez paczki | brak towaru w uwagach, weekend, święto | lider hubu |

## C. Zwroty

| # | Reguła | Jak sprawdzić | Do kogo |
| :-- | :-- | :-- | :-- |
| C1 | `284070` nie stoi ponad 7 dni bez ruchu | paczka zwrotna: data ostatniego statusu w `getOrderPackages` | zwroty (reklamacja u przewoźnika) |
| C2 | `320112` nie czeka bez decyzji | `ask_agent`: order_id w `320112` starsze niż 3 dni robocze | zwroty (team e-com, także zwrot pieniędzy) |
| C3 | Nowa paczka za 0 zł ma `77977` i `77056` przed spakowaniem | zamówienia z sumą pozycji 0 zł w kolejkach wejściowych | zwroty / pakowanie |
| C4 | Nieopłacone pobranie nie trafia do wypłaty | `320112` z `payment_method_cod` = 1 i `payment_done` = 0 | zwroty: rozliczenie tylko magazynowe |
| C5 | Zwrot z Allegro rozlicza Allegro | `320112` z `order_source` = `allegro` | zwroty: zwrot w panelu Allegro |

## D. B2B

| # | Reguła | Jak sprawdzić | Do kogo |
| :-- | :-- | :-- | :-- |
| D1 | Każde zamówienie B2B z BL ma rekord w Biginie | numery B2B z BL (źródło `39943`, ostatnie 3 dni; szerzej na prośbę) vs Bigin po `baselinkerOrderId` (jeśli masz Bigin). Najczęstsza przyczyna braku: kosmetyk z zamówienia nie istnieje w produktach Bigina | właściciel systemów |
| D2 | Numer `ON-B2B__n` jest unikalny | dwa zamówienia z tym samym numerem w `extra_field_2` | właściciel systemów |
| D3 | Waluta, VAT i kraj spójne | `currency` EUR przy `tax_rate` 23 albo kraj inny niż PL przy PLN | handlowiec przed fakturą |
| D4 | Typ transakcji zgodny ze ścieżką | `77837` = `SHIPMENT` z fakturą albo poza ścieżką komisu; `SALE` bez `294244` | handlowiec |
| D5 | Awizacja wysłana na czas | `awizacje.md`, „Przegląd zaległych awizacji” | lider hubu |
| D6 | `313961` on hold nie wisi bez powodu | order_id w `313961` starsze niż 5 dni roboczych; powód w uwagach | handlowiec |
| D7 | Klient wymagający XML faktury ma fakturę | wymóg z Bigina / wiadomości na kanale + `getInvoices` po `order_id` | lider hubu |
| D8 | Etap w Biginie zgodny ze statusem BL | dla zamówień B2B z ostatnich dni: status BL vs `Stage` rekordu w Biginie po `baselinkerOrderId` (mapowanie: `przeplywy.md`, sekcja 2a). Typowy rozjazd: BL `313961` on hold, Bigin „Spakowano” albo „Przekazano do realizacji” | właściciel systemów: naprawa trybem `bigin` z listą numerów (`awaria-webhookow.md`) |
| D9 | Zamówienie B2B po odbiorze przez kuriera ma fakturę (wystawia ją akcja automatyczna przy wejściu w `9888`, przy odbiorze osobistym `10475`; `panel.md`, „Paragon i faktura”) | źródło `39943` w `9888`, `17910`, `10468`, `10475` z ostatnich 3 dni roboczych → `getInvoices` po `order_id`; brak faktury albo w historii zdarzenie „Błąd tworzenia faktury” | komis `294156`; „bez fv / bez faktury / brak faktury” w `extra_field_2`; wartość 0 zł | handlowiec (faktura trafia od razu do KSeF: nowej nie wystawia się bez sprawdzenia danych) |

## E. Sklep

| # | Reguła | Jak sprawdzić | Do kogo |
| :-- | :-- | :-- | :-- |
| E1 | `341284` duplikaty rozstrzygnięte w ciągu dnia | liczba i wiek w statusie | lider hubu (rozstrzyga duplikaty) |
| E2 | Opłacone P24 ma pełną płatność | `payment_method` = `p24`, `payment_done` mniejsze niż pozycje + dostawa; pomiń zamówienia z bonami lub kuponami (uwagi „BONY”, kod kuponu w `extra_field_2`) | właściciel systemów |
| E3 | Zamówienie ze sklepu ma numer i UUID | brak `user_login` `ON-…` albo pola `77620` | właściciel systemów |

## F. Kontrola codzienna (z harmonogramu)

Kontrola codzienna nie przechodzi całych okien od nowa: błąd widać w dniu, w którym się zdarzył, a powtarzanie tysięcy zamówień kosztuje czas i limit. Źródłem jest **dziennik BL** (`getJournalList`, `zapytania.md`, sekcja 7) z `logs_types` [18, 9, 7]: zmiany statusu (`object_id` = nowy status), utworzone paczki (`object_id` = ID paczki), faktury. Doba to ok. 1000 zdarzeń, czyli jedna strona.

**Zakres:** od początku poprzedniego dnia roboczego do teraz, nie dalej niż sięga dziennik (3 dni). Start: `log_id` z ostatniej linii poprzedniego raportu („dziennik od log_id <n>”, czyli początek jego zakresu) albo `last_log_id: 1` i odrzucenie starszych zdarzeń. Raport kończysz linią „dziennik od log_id <n>” z pierwszym zdarzeniem poprzedniego dnia roboczego. W poniedziałek dziennik nie sięga piątku rano: napisz to w raporcie.

Z dziennika budujesz dla każdego zamówienia **ostatni status w zakresie** i jego datę; to jest stan bieżący bez `getOrders`.

| Reguła | Kandydaci |
| :-- | :-- |
| A1, A5 | wszystkie zamówienia, które weszły w zakresie w `10476`, `10475`, `10455`, `9888`, `294156`, oraz te, które wróciły do kolejki wejściowej, `313961`, `9889` → unikalne `order_id`, **jedno** `analityk_rozchod_zamowien` ze `skrot: true` (oddaje tylko zamówienia bez rozchodu, z ruchem cofniętym i listę B2B). Spakowane bez rozchodu = A1; wróciły do kolejki, a nie ma ich wśród bez rozchodu ani cofniętych = A5. Lista B2B z odpowiedzi analityka (`nr_b2b`) służy do D9 |
| A2 | wejścia w `324032` → `getOrders` tylko tych zamówień, pole `77970` |
| B1, B3 | ostatni status `10455` z datą sprzed dziś (B1) oraz ostatni status `9888` (B3): ID paczek z `log_type` 9 → `getCourierPackagesStatusHistory` po 100 paczek. Kod inny niż 0, 1, 10 w `10455` albo kod 5 w `9888` = sprawa |
| B4 | wejścia w `9888` bez `log_type` 9 w zakresie → `getOrderPackages` tylko dla nich |
| B6 | kolejka B2B jest krótka: `getOrders` ze `status_id` 9886 i `date_confirmed_from` sprzed 14 dni; dostawa paletowa i `date_in_status` starsze niż 3 dni robocze |
| D9 | B2B (z odpowiedzi analityka) z wejściem w `9888` albo `10475` bez `log_type` 7 w zakresie → `getInvoices` po `order_id` tylko dla nich |
| A6 | jedno `getInventoryProductsStock`, potwierdzenie w analityku |
| sprawy z poprzedniego raportu | tylko te numery: czy problem nadal jest („2. dzień”, „3. dzień”) |

Poza kontrolą codzienną (tylko na prośbę): A3, A4, B2, B5, B7, C, D1–D8, E. Cel: ok. 15–30 wywołań. W zadaniu z harmonogramu nie pytasz o zgodę na liczbę wywołań (zasada 6 w `SKILL.md`); gdy przekraczasz 30, sprawdź najpierw najstarsze sprawy i napisz w raporcie, czego nie sprawdziłeś.
