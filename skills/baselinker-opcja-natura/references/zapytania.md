# Szukanie zamówień i gotowe wywołania

1. Numery zamówień
2. Jak pytać szybko
3. Jedno zamówienie
4. Co czytać w odpowiedzi
5. Paczka i tracking
6. Kolejki i zaległości
7. Historia zamówienia
8. Stany i ceny kosmetyków

Wywołania idą przez `run_api_call_readonly` jako `{"method": "...", "parameters": {...}}`. ID: `konto.md`. Numery w przykładach są fikcyjne.

## 1. Numery zamówień

**Sklep opcjanatura.pl:** jedno zamówienie ma trzy numery.

| Numer | Wygląd | Gdzie w BL |
| :-- | :-- | :-- |
| ID BL | `359000001` | `order_id`; link w panelu `panel-d.baselinker.com/orders.php#order:<ID>` |
| numer sklepu (jest w mailach do klientki) | `ON-123456` | `user_login` („Klient (login)”) |
| UUID sklepu (ten sam co ID płatności Przelewy24) | `a1b2c3d4-…` | pole własne `77620` „transactionId” |

`shop_order_id` i `external_order_id` są w zamówieniach sklepu puste.

**B2B:**

| Numer | Wygląd | Gdzie |
| :-- | :-- | :-- |
| ID BL | `359000002` | `order_id`; w Biginie pole `baselinkerOrderId` na zamówieniu i fakturze |
| numer B2B | `ON-B2B__1234` (w danych dwa podkreślenia) | `extra_field_2`, czasem z dopiskiem na fakturę po spacji; w Biginie początek nazwy zamówienia |
| klient | ID rekordu Bigin | pole własne `77836` |

**Marketplace'y:** numer platformy w `external_order_id`, login kupującego w `user_login`.

## 2. Jak pytać szybko

Czas odpowiedzi zjadają dwie rzeczy: pytania do `ask_agent` (każde ok. 50 s, czasem bez odpowiedzi w limicie czasu) i ciężkie odczyty `getOrders` (3–15 tys. znaków na zamówienie, z adresem; dziesięć zamówień B2B zapycha rozmowę). Zanim zaczniesz, rozpisz, czego potrzebujesz do całej odpowiedzi, i wybierz najlżejsze źródło dla każdej części. Gdy żadne nie jest lżejsze, trudno: zrób to wolniej, ale powiedz, że potrwa.

| Potrzebujesz | Najszybciej | Unikaj |
| :-- | :-- | :-- |
| co się działo dziś / wczoraj: ile weszło w status, ile spakowano, które paczki utworzono | `getJournalList` (sekcja 7): jedno wywołanie oddaje do 1000 lekkich zdarzeń (ok. doby w szczycie), z `order_id`, typem i datą, bez danych osobowych; filtruj `logs_types` | `ask_agent` dzień po dniu, `getOrders` całych statusów |
| ile teraz w kolejce / statusie | `ask_agent`, wszystkie statusy w **jednym** pytaniu (liczba osobno dla każdego); wynik od 90 w statusie → po dniach (sekcja 6) | osobne pytanie na każdy status |
| lista `order_id` w statusie | `ask_agent` z prośbą o same `order_id` | `getOrders` tylko po to, żeby zebrać numery |
| tracking wielu paczek | `getCourierPackagesStatusHistory` z listą `package_ids` (maks. 100) w jednym wywołaniu (ID paczek z dziennika, `log_type` 9, albo z `getOrderPackages`) | `getOrderPackages` / historia paczka po paczce dla całego statusu |
| od kiedy zamówienie w statusie | dziennik (`log_type` 18, ostatnie 3 dni); starsze: `date_in_status` z `getOrders` tylko dla kandydatów | `getOrders` wszystkich zamówień w statusie |
| szczegóły jednego zamówienia (pozycje, uwagi, pola) | `getOrders` z `order_id` | |
| jak coś zrobić w panelu | `panel.md` (nasze zasady pracy); funkcja BL, której tam nie ma: `ask_agent` | |

Zasady:
- **Niezależne odczyty wysyłaj równolegle**, nie jeden po drugim. Limit 100 zapytań na minutę jest daleko; `ask_agent` najwyżej 2 naraz i 5 na minutę.
- **`ask_agent` bez odpowiedzi w limicie czasu albo „nie mogę ustalić”:** nie ponawiaj tego samego pytania. Zawęź je (krótszy okres) albo przejdź na API (dziennik, `getOrders` z filtrem).
- **Zawężaj, zanim dociągniesz szczegóły:** najpierw lekka lista kandydatów (dziennik, `ask_agent`), potem `getOrders` / tracking tylko dla tych ponad progiem.
- `ask_agent` liczy po swojej stronie, ale przegląda ok. 100 rekordów naraz i zbiorczych podziałów według cech zamówień (np. paczki według kurierów) nie liczy pełnie: licz krokami. Prośba zawsze „same liczby i order_id, bez danych klientów”. Pojedyncze numery sprawdzaj przez `getOrders` tylko wtedy, gdy od liczby zależy decyzja albo ktoś o to prosi.
- `ask_agent`: nowy temat = bez `conversation_id`. Nie widzi konfiguracji konta (automatycznych akcji, szablonów, zapisanych filtrów) i na takie pytania odsyła do panelu.

## 3. Jedno zamówienie

| Masz | Wywołanie |
| :-- | :-- |
| ID BL | `{"method": "getOrders", "parameters": {"order_id": 359000001, "include_custom_extra_fields": true}}` |
| numer sklepu `ON-…` | `ask_agent`: „order_id zamówienia ze źródła personal 39697 z user_login ON-123456” (`filter_shop_order_id` nic nie znajdzie) |
| e-mail / telefon klientki | `getOrdersByEmail` (`email`) / `getOrdersByPhone` (`phone`) |
| numer z marketplace'u | `getOrders` z `filter_external_order_id` |
| numer `ON-B2B__…` | Bigin: zamówienie o tej nazwie → `baselinkerOrderId`; bez Bigina: `ask_agent` „order_id zamówienia z polem dodatkowym 2 ON-B2B__1234”; potem `getOrders` z `order_id` |

## 4. Co czytać w odpowiedzi `getOrders`

| Pole | Znaczenie |
| :-- | :-- |
| `order_status_id` | status (`konto.md`) |
| `date_add`, `date_confirmed`, `date_in_status` | złożenie, potwierdzenie, od kiedy w obecnym statusie |
| `order_source`, `order_source_id` | kanał |
| `delivery_method`, `delivery_package_module`, `delivery_package_nr` | sposób wysyłki, kurier, numer ostatniego listu (pusty = brak listu w BL) |
| `payment_done`, `payment_method_cod` | zapłacona kwota, pobranie |
| `admin_comments` | uwagi zespołu i handlowca (skrót osoby na początku), maks. 200 znaków |
| `extra_field_1`, `extra_field_2`, `custom_extra_fields` | zależnie od kanału (`konto.md`) |
| `pick_state`, `pack_state` | skompletowano / spakowano (1 = tak) |
| `products[]` | `name`, `sku`, `ean`, `quantity`, `price_brutto`, `tax_rate`, `product_id` |

Wartość netto pozycji: `price_brutto × quantity / (1 + tax_rate/100)`. W B2B pozycja za 1,23 zł brutto to tester albo gratis.

## 5. Paczka i tracking

`{"method": "getOrderPackages", "parameters": {"order_id": 359000001}}` zwraca aktualne paczki zamówienia: `package_id`, `courier_code`, `account_id`, `courier_package_nr`, `tracking_status`, `tracking_status_date` (data **bieżącego** statusu), `tracking_url`, `is_return`. Paczki usunięte (np. przy ponownym wygenerowaniu etykiety) nie wracają.

Historia ruchów wielu paczek naraz: `getCourierPackagesStatusHistory` z `package_ids` (lista). Datę nadania bierz stąd: pierwsza pozycja z kodem 2 (albo, gdy go brak, pierwsza z kodem innym niż 0, 1, 10).

| Kod | Znaczenie | Kod | Znaczenie |
| :-- | :-- | :-- | :-- |
| 0 | nieznany | 7 | awizo |
| 1 | etykieta utworzona | 8 | czeka w punkcie |
| 2 | nadana | 9 | zagubiona |
| 3 | niedoręczona | 10 | anulowana |
| 4 | w doręczeniu | 11 | w drodze |
| 5 | doręczona | 12 | wyjątek (błąd sortowni, reklamacja) |
| 6 | zwrot | 13 | przekazana za granicę |

Kody nie są uporządkowane. „Kurier zabrał paczkę” = w historii jest jakikolwiek kod poza 0, 1 i 10.

## 6. Kolejki i zaległości

**Ile dziś do spakowania.** Jedno pytanie do `ask_agent`, bez sprawdzania numerów przez `getOrders`:

> „Ile zamówień potwierdzonych od <data sprzed 7 dni> jest TERAZ w statusie 10454, ile w 342066, ile w 9886? Osobno: ile zamówień (potwierdzonych i niepotwierdzonych) jest TERAZ w statusie 341571 i ile w 360101? Same liczby osobno dla każdego statusu.”

| Status | Kolejka |
| :-- | :-- |
| `10454` | sklep www, wysyłka |
| `342066` | Allegro |
| `341571` | wysyłki marketingowe (zakładane ręcznie, więc także niepotwierdzone) |
| `360101` | zamówienia ręczne D2C: telefon, dosyłka, wymiana (także niepotwierdzone) |
| `9886` | B2B (wysyłka i odbiór) |

Odpowiedź: liczba dla każdego statusu i suma, plus zakres („zamówienia potwierdzone od dd.mm”). Wynik od 90 w statusie (w praktyce sklep `10454` w szczycie) → zapytaj o ten status osobno dla każdego dnia okna, który może mieć zamówienia (zwykle wczoraj i dziś; starsze dni jednym pytaniem), i zsumuj. Pytaj o konkretne dni („potwierdzonych <dd.mm.rrrr>, cały dzień”), nie „od … do teraz”: na takie agent Base potrafi odpowiedzieć „nie mogę ustalić”. Liczba w kolejce sklepu spada w trakcie dnia, bo hub pakuje: podaj godzinę stanu. Pozostałe kolejki (odbiór osobisty `9890`, Amazon, TEMU, TikTok, dropshipping) tylko na prośbę. To liczba zamówień, nie paczek (jedno zamówienie B2B bywa kilkoma kartonami albo paletą).

**Okno operacyjne.** Pytanie o bieżącą pracę ograniczasz do zakresu, w którym problem może się dziś pokazać. Zamówienie starsze niż okno albo już zostało obsłużone, albo jest sprawą zwrotów i reklamacji, a nie kolejki. Zakres podajesz w filtrze (`date_confirmed_from` w `getOrders`, data w pytaniu do `ask_agent`) i w odpowiedzi („sprawdziłam zamówienia z ostatnich 7 dni”).

| Pytanie | Okno (od dziś wstecz, po dacie potwierdzenia) | Próg „za długo” |
| :-- | :-- | :-- |
| co wisi w `9888` Wysłane | 7 dni | ponad 2 pełne dni robocze w statusie |
| etykieta bez odbioru (`10455`) | 3 dni | od poprzedniego dnia roboczego |
| co czeka w kolejkach wejściowych, spóźnione wysyłki | 7 dni | sklep: złożone do 12:00 i niespakowane tego dnia; paleta: 3 dni robocze |
| rozchód magazynu | 14 dni z konektorem analityk, 3 dni bez niego (tyle sięga historia zdarzeń) | |
| rozjazd z Biginem | 3 dni | |
| `313961` on hold, zwroty w toku | 30 dni | on hold: 5 dni roboczych; zwrot w drodze: 7 dni bez ruchu |
| awizacje do wysłania | 14 dni | |

Szersze okno (do 3 miesięcy, limit API) tylko na prośbę albo przy szukaniu konkretnego zamówienia.

Przykłady pytań do `ask_agent` (zawsze z zakresem):
- „Które zamówienia potwierdzone od <data sprzed 7 dni> są teraz w statusie 9888 (Wysłane) dłużej niż 2 pełne dni robocze? Same order_id i data wejścia w status.”
- „Ile zamówień potwierdzonych od <data sprzed 7 dni> czeka w statusach 10454, 342066, 356786, 348458, 329445? Same liczby.”
- „Ile zamówień weszło <dnia> w status 10476? Sama liczba.”

Samodzielnie: `getOrders` z `status_id` i `date_confirmed_from` (początek okna); maks. 100 na stronę, kolejna od `date_confirmed` ostatniego + 1.

## 7. Historia zamówienia

`{"method": "getJournalList", "parameters": {"order_id": 359000001, "last_log_id": 1}}`: tylko ostatnie 3 dni. Bez `order_id`, z `logs_types` (lista), zwraca zdarzenia całego konta od `last_log_id` włącznie, od najstarszych, do 1000 na stronę (ok. doby przy [18, 9]); stronicuj od ostatniego `log_id` + 1.

| `log_type` | Zdarzenie | `object_id` |
| :-- | :-- | :-- |
| 1 | utworzenie zamówienia | |
| 3 | płatność | |
| 7 / 8 | faktura / paragon | ID dokumentu |
| 9 / 10 | utworzenie / usunięcie paczki | ID paczki |
| 16 | edycja danych zamówienia (także przez automat) | |
| 18 | zmiana statusu | nowy status |
| 22 | zmiana statusu paczki | ID paczki |

Starsza historia, także automatycznych akcji z komunikatami błędów, jest tylko w panelu.

## 8. Stany i ceny kosmetyków

Produkt po nazwie albo EAN: `getInventoryProductsList` z `inventory_id: 28851` i `filter_name` / `filter_ean`. Stany i ceny: `getInventoryProductsStock` / `getInventoryProductsPrices` z `inventory_id` i `filter_id` (bez filtra zwracają cały katalog). Pełne dane (`getInventoryProductsData`) tylko dla 1 do 3 produktów, gdy ktoś pyta o treść karty w BL.

Stan magazynu BL to osobna ewidencja, nie stan firmy (`przeplywy.md`, sekcja 3). Cenę i opis dla klientki sprawdzaj w danych sklepu (`produkty-lookup`).
