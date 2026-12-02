# Nowe zamówienie w BL (`addOrder`)

1. Zanim cokolwiek dodasz
2. Procedura (każdy typ)
3. Pola wspólne
4. D2C: zamówienie ręczne, dosyłka, wymiana, ponowna wysyłka
5. Marketingowe
6. B2B
7. Zagrożenia
8. Czego nie robisz

ID statusów, źródeł i pól: `konto.md`. Co uruchamia który status: `automaty.md`.

## 1. Zanim cokolwiek dodasz

`addOrder` zakłada prawdziwe zamówienie na żywym koncie. Hub je spakuje, magazyn firmy zdejmie towar, kurier zabierze paczkę. Zamówienia nie da się „cofnąć” przez API: anuluje je człowiek w panelu.

Najpierw ustal typ. Od typu zależy źródło, status startowy, ceny i to, kto może o zamówienie prosić. Typ niejasny → zapytaj, nie zgaduj.

| Typ | Kiedy | Kto prosi | Źródło (`custom_source_id`) | Status startowy |
| :-- | :-- | :-- | :-- | :-- |
| D2C ręczne | klientka zamawia przez telefon albo na miejscu | team e-com | pomiń pole (BL nada „osobiście/telefon”) | `360101` (wysyłka i odbiór osobisty); `313961` on hold, gdy na coś czekamy |
| D2C za 0 zł | dosyłka do zamówienia, wymiana zniszczonego kosmetyku, ponowna wysyłka opłaconego zamówienia | team e-com | pomiń pole | `360101` |
| marketingowe | paczka PR, barter, influencer, konkurs, loteria | marketing, właściciel systemów | `40194` | `341571` |
| B2B | zamówienie klienta hurtowego, komis, rozliczenie komisu | handlowiec | `39943` | **nie dodajesz przez API** (sekcja 6) |

**On hold zawsze z powodem.** Zamówienie dodane do `313961` musi mieć w uwagach, na co czekamy (np. „czeka na przelew”, „czeka na adres”, „wysyłka po 10.12”). Bez tego nikt w hubie nie wie, kiedy je ruszyć. Nie znasz powodu → zapytaj przed dodaniem.

Kolejek sklepu (`10454`, `9890`) nie używasz: są dla zamówień, które przyszły ze sklepu. Odbiór osobisty rozpoznaje się po sposobie wysyłki `Odbiór osobisty`, nie po statusie.

Źródła sklepu (`39697`) ani marketplace'ów nie używasz nigdy: zamówienie z takim źródłem wygląda jak zakup w sklepie, wysyła klientce maile i trafia do statystyk sprzedaży.

## 2. Procedura (każdy typ)

1. **Zbierz dane.** Odbiorca, sposób wysyłki, pozycje z ilościami, ceny, płatność, uwagi do pakowania. Brakuje czegoś → dopytaj osobę, która prosi. Adresu, telefonu ani cen nie uzupełniasz z domysłu ani z innego zamówienia bez potwierdzenia.
2. **Znajdź kosmetyki w katalogu.** `getInventoryProductsList` z `inventory_id: 28851` i `filter_name` albo `filter_ean`. Bierzesz `product_id`, nazwę, SKU i EAN z katalogu. Dwa pasujące kosmetyki (np. dwa dezodoranty) → zapytaj, który. Stan: `getInventoryProductsStock`; brak na stanie mówisz przed zgodą.
3. **Sprawdź duplikat.** `getOrders` z ostatnich 7 dni dla tego samego źródła, z `get_unconfirmed_orders: true` (zamówienia założone ręcznie w panelu są „niepotwierdzone” i bez tej flagi ich nie widać). Ten sam odbiorca i podobne pozycje → pokaż znalezione zamówienie i zapytaj, czy mimo to dodać.
4. **Pokaż plan i czekaj na „tak”.** Typ, źródło, status startowy, odbiorca i dostawa, tabela pozycji (kosmetyk, ilość, cena brutto), koszt dostawy, płatność, pola własne, treść uwag oraz jednym zdaniem, co się stanie dalej (sekcja 7, „po dodaniu”). Zgoda dotyczy dokładnie tego planu.
5. **Jedno wywołanie `addOrder`** przez `run_api_call_all`. Jedna zgoda = jedno zamówienie. Więcej niż 5 podobnych zamówień naraz → właściciel systemów.
6. **Błąd albo brak odpowiedzi: nie ponawiaj.** Najpierw sprawdź, czy zamówienie nie powstało: `getOrders` z `date_from` 10 minut przed wywołaniem i tym samym źródłem. Dopiero gdy go nie ma, pokaż błąd i zapytaj o ponowienie. `status: "ERROR"` z `error_message` → popraw parametry po uzgodnieniu.
7. **Sprawdź i oddaj.** `getOrders` z nowym `order_id` i `include_custom_extra_fields: true`, porównaj z planem. Podaj `order_id` i adres `orders.php#order:<order_id>`. Rozjazd z planem → nie poprawiasz przez API; opisz i przekaż do poprawy w panelu.

## 3. Pola wspólne

| Pole | Wartość |
| :-- | :-- |
| `order_status_id` | z tabeli w sekcji 1; zawsze podane (bez niego BL wrzuca zamówienie do statusu głównego konta, czyli `9886` B2B) |
| `date_add` | teraz, Unix timestamp |
| `currency` | `PLN` |
| `user_login` | imię i nazwisko odbiorcy albo nazwa (maks. 30 znaków) |
| `phone` | obowiązkowy przy każdej wysyłce (kurier, paczkomat) |
| `email` | jeśli jest; na niego idą powiadomienia przewoźnika |
| `delivery_method` | dokładnie jedna z nazw: `InPost Paczkomat 24/7`, `Kurier InPost`, `Kurier FedEx`, `DHL paleta`, `Odbiór osobisty`. Od nazwy zależy, czy BL sam utworzy przesyłkę i czy po spakowaniu ustawi status odbioru osobistego |
| `custom_extra_fields["78572"]` | ta sama nazwa co w `delivery_method` |
| `delivery_fullname`, `delivery_address`, `delivery_postcode`, `delivery_city`, `delivery_country_code` | adres dostawy; kraj `PL`. Przy paczkomacie mogą zostać puste |
| `delivery_point_id`, `delivery_point_name` | tylko paczkomat: kod punktu (np. `WRO01HO`) i `paczkomat` |
| `delivery_price` | koszt dostawy brutto; `0` przy zamówieniach za 0 zł |
| `payment_method` | `blik`, `przelew`, `gotówka`, `pobranie`; puste przy zamówieniach za 0 zł |
| `payment_method_cod` | `"1"` tylko przy pobraniu (kurier pobierze kwotę zamówienia od odbiorcy), inaczej `"0"` |
| `paid` | zawsze `"0"`; wpłatę zaznacza człowiek w panelu |
| `want_invoice` | zawsze `0` (sekcja 7, faktura) |
| `admin_comments` | uwagi do pakowania, przy on hold powód wstrzymania, na końcu ` | <SKRÓT>: dodane przez agenta`; maks. 200 znaków |
| `products[]` | `storage: "db"`, `storage_id: 0`, `product_id`, `name`, `sku`, `ean` z katalogu, `quantity`, `price_brutto`, `tax_rate: 23` |

Nie ustawiasz: `77969`, `77970`, `77620`, `78698` (zamówienia ręczne są bez punktów Moja Opcja Natura), `extra_field_1`, `extra_field_2`, pól B2B (`77836`, `77837`, `78687`).

Rzeczy spoza katalogu (katalog, ulotka, próbki, gadżet, opakowanie prezentowe „Boskie Polskie”) nie są pozycjami: wpisz je w `admin_comments`.

## 4. D2C: zamówienie ręczne, dosyłka, wymiana, ponowna wysyłka

**Zamówienie płatne (telefon, klientka na miejscu).** Ceny brutto i koszt dostawy podaje osoba, która rozmawia z klientką; możesz je podpowiedzieć z `getInventoryProductsPrices`, ale potwierdza człowiek (rabaty, zestawy, darmowa dostawa). Przelew, na który czekamy → status `313961` on hold, a w uwagach „czeka na przelew” (każdy inny powód wstrzymania też wpisujesz w uwagach). Pobranie → `payment_method: "pobranie"`, `payment_method_cod: "1"` i wyraźne pytanie w planie: „Kurier pobierze <kwota> zł. Potwierdzasz?”.

**Zamówienie za 0 zł.** Wszystkie pozycje `price_brutto: 0`, `delivery_price: 0`, puste `payment_method` i obowiązkowo dwa pola: `77056` = `nie wystawiaj paragonu` oraz `77977` z powodem:

| Sytuacja | `77977` | Dodatkowo |
| :-- | :-- | :-- |
| brakowało kosmetyku w paczce | `dosylka_do_zamowienia` | w uwagach numer pierwotnego zamówienia |
| kosmetyk dotarł zniszczony | `wymiana_zniszczonego_produktu` | w uwagach numer pierwotnego zamówienia; reklamację prowadzi team e-com |
| ponowna wysyłka opłaconego zamówienia, którego paczka jeszcze wraca | `dosylka_do_zamowienia` | w uwagach numer pierwotnego zamówienia; warunki z `przeplywy.md`, sekcja 5 |

Przed ponowną wysyłką przeczytaj `przeplywy.md`, sekcja 5: zamówienia za pobraniem nie wysyłasz ponownie, dopóki pierwsza paczka fizycznie nie wróci, a gdy stany już przywrócono, najpierw sprawdzasz, co klientce zwrócono.

Kwota 0 zł sama blokuje paragon, ale `77056` ustawiasz mimo to, żeby było to widać na zamówieniu. Pola `77977` i `77056` muszą być w `addOrder` od razu: od nich zależy, jak magazyn firmy zapisze rozchód i czy po spakowaniu wyjdzie paragon.

```json
{"method": "addOrder", "parameters": {
  "order_status_id": 360101, "date_add": 1796200000, "currency": "PLN",
  "user_login": "Anna Przykładowa", "phone": "+48600000000", "email": "anna@example.com",
  "delivery_method": "InPost Paczkomat 24/7", "delivery_price": 0,
  "delivery_point_id": "WAW000X", "delivery_point_name": "paczkomat",
  "payment_method": "", "payment_method_cod": "0", "paid": "0", "want_invoice": 0,
  "admin_comments": "dosyłka do ON-123456, brak mydła w paczce | KS: dodane przez agenta",
  "custom_extra_fields": {"77977": "dosylka_do_zamowienia", "77056": "nie wystawiaj paragonu", "78572": "InPost Paczkomat 24/7"},
  "products": [{"storage": "db", "storage_id": 0, "product_id": "856565", "name": "Mydło kokosowe",
    "sku": "mydło kokos", "ean": "5903766418070", "quantity": 1, "price_brutto": 0, "tax_rate": 23}]
}}
```

## 5. Marketingowe

Paczka, za którą nikt nie płaci: PR, barter, influencer, nagroda w konkursie, fanty.

- Źródło `40194`, status `341571`. Zespół zakłada takie paczki w panelu także ze źródłem „osobiście/telefon”, więc duplikatu szukaj w obu źródłach.
- Wszystkie pozycje `price_brutto: 0`, `tax_rate: 23`, `delivery_price: 0`, puste `payment_method`.
- `77977`: `wysylka_marketingowa` i `77056`: `nie wystawiaj paragonu` (oba zawsze), `78572`: sposób wysyłki.
- Paczka ma poczekać (np. na adres albo termin) → status `313961` zamiast `341571`, z powodem w uwagach.
- `admin_comments`: po co paczka i jak ją spakować (np. „barter Boskie Polskie, pakowanie Boskie Polskie, 2 katalogi, próbki mazidła”). To jedyna instrukcja dla osoby pakującej.
- W planie powiedz wprost: „To zdejmie ze stanu <N> kosmetyków jako wysyłkę marketingową”.
- Wysyłka zlecona już w aplikacji influencerów albo na Slacku do spakowania → zapytaj, czy ktoś nie założył jej w BL ręcznie.

```json
{"method": "addOrder", "parameters": {
  "order_status_id": 341571, "custom_source_id": 40194, "date_add": 1796200000, "currency": "PLN",
  "user_login": "Jan Przykładowy", "phone": "+48600000000", "email": "",
  "delivery_method": "Kurier InPost", "delivery_price": 0,
  "delivery_fullname": "Jan Przykładowy", "delivery_address": "Przykładowa 1/2",
  "delivery_postcode": "00-001", "delivery_city": "Warszawa", "delivery_country_code": "PL",
  "payment_method": "", "payment_method_cod": "0", "paid": "0", "want_invoice": 0,
  "admin_comments": "PR suche dłonie, pakowanie Boskie Polskie, 1 katalog | AG: dodane przez agenta",
  "custom_extra_fields": {"77977": "wysylka_marketingowa", "77056": "nie wystawiaj paragonu", "78572": "Kurier InPost"},
  "products": [{"storage": "db", "storage_id": 0, "product_id": "856557", "name": "Mazidło opatrunkowe",
    "sku": "mazidło opatrunkowe", "ean": "5903766418148", "quantity": 1, "price_brutto": 0, "tax_rate": 23}]
}}
```

## 6. B2B

**Zamówień B2B nie dodajesz przez API.** Handlowiec wysyła je z arkusza zamówień B2B („automatyzacja_b2b_toBaselinker”), bo arkusz robi rzeczy, których pojedyncze `addOrder` nie zrobi:

| Co robi arkusz | Co się psuje bez tego |
| :-- | :-- |
| pobiera dane klienta z Bigina (adresy, NIP, termin płatności, kraj, waluta) i ostrzega o dłużniku | faktura na złe dane; sprzedaż klientowi z zaległościami |
| nadaje kolejny numer `ON-B2B__<n>` z rejestru zamówień | dwa zamówienia z tym samym numerem; Bigin i faktury się mylą |
| bierze ceny netto z formularza klienta, liczy brutto, a dla klienta z UE w EUR ustawia VAT 0% | zła cena albo zły VAT na fakturze |
| ustawia `77836` (klient), `77837` (typ transakcji), `78687` (termin płatności), `extra_field_1`, `extra_field_2` | zły ruch w magazynie (sprzedaż zamiast komisu), zła seria i termin faktury, brak powiązania z Biginem |
| zapisuje zamówienie i pozycje w rejestrze zbiorczym | następne zamówienie dostaje ten sam numer; rejestr handlowca i raporty są niepełne |

Do tego samo wejście zamówienia B2B w `9886` albo `313961` od razu zakłada rekord w Biginie i wysyła powiadomienia, a po wysyłce BL sam wystawia fakturę, która trafia do KSeF i nie da się jej poprawić. Jeśli w zamówieniu jest kosmetyk, którego nie ma w produktach Bigina, rekord w Biginie nie powstanie i nikt nie dostanie błędu.

Co robisz przy B2B:

- prośba o dodanie zamówienia → odsyłasz do arkusza albo przygotowujesz dla handlowca listę pozycji z ilościami do wpisania w formularz klienta;
- po dodaniu przez handlowca możesz sprawdzić zamówienie: numer w `extra_field_2`, komplet pól `77836`, `77837`, `78687`, `want_invoice` = 1 poza komisem, testery i gratisy jako pozycje za 1,23 zł brutto, rekord w Biginie (`przeplywy.md`, sekcja 2a);
- próbki albo materiały dla klienta B2B bez faktury to zamówienie marketingowe (sekcja 5), jeśli tak zdecyduje handlowiec.

## 7. Zagrożenia

| Zagrożenie | Skąd | Jak się chronisz |
| :-- | :-- | :-- |
| podwójna paczka i podwójny rozchód | `addOrder` nie rozpoznaje powtórek; ponowienie po błędzie albo równoległe założenie w panelu | krok 3 i 6 procedury; nigdy nie ponawiasz w ciemno |
| maile do klientki, wpis w statystykach sklepu, rekord w Biginie | automaty BL patrzą na źródło i status w chwili dodania | źródło i status tylko z tabeli w sekcji 1 |
| towar zdjęty ze stanu bez powodu księgowego | zamówienie za 0 zł bez `77977` | `77977` zawsze przy 0 zł, ustawione w `addOrder` |
| drugi paragon za to samo albo paragon do paczki, która go nie powinna mieć | po spakowaniu BL wystawia paragon, gdy nie ma `77056` ani faktury | każde zamówienie za 0 zł dostaje `77056` |
| zamówienie wisi w on hold i nikt nie wie dlaczego | status `313961` bez opisu | powód wstrzymania zawsze w uwagach |
| kurier pobiera pieniądze od odbiorcy albo nie pobiera, choć powinien | `payment_method_cod` | pobranie tylko po osobnym potwierdzeniu kwoty |
| faktura z błędem w KSeF | `want_invoice` = 1 uruchamia fakturę przy wysyłce, bez możliwości poprawy | `want_invoice` zawsze 0; dane do faktury możesz wpisać w pola `invoice_*`, a znaczek „klient chce fakturę” ustawia człowiek w panelu po sprawdzeniu danych |
| paczka pod zły adres albo do złego paczkomatu | adres przepisany z rozmowy | adres i kod punktu pokazujesz w planie dosłownie; nie poprawiasz ich sam |
| pozycja bez rezerwacji i bez rozchodu | pozycja wpisana „z ręki”, bez `product_id` z katalogu | tylko kosmetyki z katalogu `28851`; reszta w uwagach |
| dane osobowe w niewłaściwym miejscu | adres i telefon przechodzą przez rozmowę | pokazujesz je tylko w planie, osobie, która je podała; w podsumowaniach sam `order_id` |

**Po dodaniu** (to mówisz w planie): zamówienie trafia do kolejki hubu; spakowanie uruchamia rozchód w magazynie firmy i, poza zamówieniami z `77056` albo fakturą, paragon; BL tworzy przesyłkę i drukuje etykietę według sposobu wysyłki; klientka dostaje powiadomienia przewoźnika. Zamówienie dodane przez API jest od razu potwierdzone i widoczne w `getOrders` bez dodatkowych flag.

## 8. Czego nie robisz

- Nie dodajesz zamówień B2B, zamówień ze źródłem sklepu ani marketplace'ów.
- Nie odtwarzasz zamówienia, które „zginęło” w sklepie albo na marketplace: to sprawa dla właściciela systemów.
- Nie zmieniasz pozycji, cen, adresu ani płatności po dodaniu; nie usuwasz i nie anulujesz zamówienia.
- Nie zakładasz zamówienia testowego „na próbę”: konto nie ma środowiska testowego.
- Nie oznaczasz wpłaty (`paid`), nie ustawiasz `want_invoice` ani punktów lojalnościowych.
