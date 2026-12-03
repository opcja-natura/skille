# Automatyczne akcje i zdarzenia własne BL (mapa)

Odczyt z panelu: Zamówienia → Automatyczne akcje (`orders_macros.php`, 101 akcji w grupach) i Zdarzenia własne (`orders_macro_triggers.php`). API ani `ask_agent` tej konfiguracji nie widzą. Jeśli akcja zachowuje się inaczej niż tu opisano, sprawdź panel, bo konfiguracja mogła się zmienić.

Skróty: **BO** = webhook backoffice (adresu celowo tu nie ma; agent nigdy nie wywołuje go sam, tylko przez zdarzenia BL). Rodzaje wywołań: rozchód, przywrócenie stanów, zmiana statusu B2B (Bigin), doręczenie (punkty lojalnościowe). **[WYŁ]** = akcja wyłączona. „NIEPOPRAWNY STATUS” = akcja wskazuje na usunięty status i nie działa.

## 0. Webhooki: jak działają i kto za nie odpowiada

BL nie zmienia magazynu firmy, Biginu ani punktów sam. Robi to backoffice (aplikacja sklepu), do którego BL wysyła powiadomienie akcją „Wywołaj URL”:

1. Zdarzenie w BL (status, zdarzenie własne) uruchamia akcję z adresem backoffice i numerem zamówienia BL.
2. Backoffice od razu odpowiada „przyjęte” i wkłada zgłoszenie do kolejki. Odpowiedź znaczy tylko tyle, że zgłoszenie dotarło, a nie że rozchód się udał.
3. Osobny proces bierze zgłoszenie z kolejki, czyta zamówienie z API BL i robi właściwą pracę: rozchód albo przywrócenie stanów w magazynie firmy, rekord w Biginie, punkty lojalnościowe.
4. Nieudane zgłoszenie jest ponawiane kilka razy, a potem trafia do kolejki błędów (alarm na Slacku). Błąd samego wywołania widać w BL: zdarzenie „błąd magazynu” i wiadomość na `#baselinker-bot`.

Co z tego wynika:
- Pole `77969` = TAK ustawia BL po przyjęciu zgłoszenia, więc nie dowodzi rozchodu. Dowodem jest magazyn firmy (konektor analityk, `kontrole.md` A1).
- Backoffice nie sprawdza, czy rozchód dla zamówienia już był. Przed podwójnym zdjęciem chroni tylko warunek `77969` w akcjach BL, dlatego webhooka nie wywołuje się nigdy z pominięciem BL.
- Adresy i parametry webhooków celowo nie są opisane w skillu.

| Za co | Kto |
| :-- | :-- |
| konfiguracja automatycznych akcji w BL (warunki, kolejność, które zdarzenie wywołuje który webhook) | Daniel (właściciel systemów) |
| kod backoffice: odbiór webhooka, kolejka, rozchód, Bigin, punkty, alarmy | Marek (programista backoffice); zgłasza mu Daniel |
| ponowienie rozchodu na jednym zamówieniu | lider hubu w panelu albo agent według `zapisy.md`, sekcja 4 |

## 1. Zdarzenia własne (ID = `trigger_id` w `runOrderMacroTrigger`)

| ID | Zdarzenie | Przycisk w karcie | Rola |
| :-- | :-- | :-- | :-- |
| `332` | Odebrano/dostarczono | tak | zamknięcie zamówienia bez skanu kuriera (sekcja 2) |
| `21866` | Ściągnij z magazynu | tak | rozchód (sekcja 2) |
| `51019` | wyślij sms przypominający 1 | tak | SMS do klientki + dopisek `sms_przyp_1: <data>` w Polu dodatkowym 1 (sekcja 2) |
| `30691` | Przyjęto paczkę zwrotu | tak | zwroty |
| `45540` | Przywróć stany produktów | tak | → `38110` |
| `49109` | Zgłoszenie zwrotu paragonu | tak | |
| `42120` | wyślij ponownie punkty lojalnościowe | tak („Wyślij hook dla pkt lojalnościowych”) | BO, gdy `loyaltyMember` zawiera TAK |
| `37401` | Wyślij webhook | tak | BO (status B2B → Bigin) |
| `37233` | Otwórz asystenta pakowania | tak | interfejs |
| `38111` | magazyn - zdejmij stany | nie (wewnętrzne) | właściwy rozchód |
| `38110` | magazyn - przywróć stany | nie | właściwe przywrócenie |
| `41214` | wystaw paragon spZoo | nie | paragon |
| `48184` | poczekaj_i_wyslij_mailFv | nie | 2 h opóźnienia → mail B2B z fakturą |
| `331` | Dostarczono do Kamix | nie | martwe (NIEPOPRAWNY STATUS) |
| `25996`, `29460`, `31901`, `33175`, `38097`, `41270` | błędy: przesyłka, etykieta, paragon, faktura, magazyn, punkty | nie | komunikat w panelu; `38097` i `41270` także Slack `#baselinker-bot` |
| `38109`, `38112`, `38116`, `38117`, `38153`, `40623` | „informacja - …” | nie | tylko komunikat w panelu |

## 2. Trzy zdarzenia, które agent może uruchomić (zasady: `zapisy.md`, sekcja 4)

**`21866` Ściągnij z magazynu**
1. Warunek: `77969` „zrealizowano magazyn spZoo” ≠ TAK. Wtedy wywołuje `38111`.
2. `38111` (ten sam warunek): BO (rozchód) → ustawia `77969` = TAK → „Zrealizuj zamówienie” (zdejmuje rezerwację i stan w BL). Błąd URL → `38097` „błąd magazynu” (komunikat + Slack).

Blokadą przed podwójnym rozchodem jest **tylko pole `77969`**. Backoffice nie sprawdza, czy rozchód już był: każde dotarcie webhooka zdejmuje towar jeszcze raz. Dlatego `77969` ustawione ręcznie albo webhook wywołany z pominięciem BL (np. `curl`) mogą zdublować rozchód.

**`332` Odebrano/dostarczono**
- Sposób płatności pusty: tylko komunikat „Brak sposobu płatności…”, nic się nie zmienia.
- Źródło inne niż B2B, sposób płatności niepusty: status `10468` Odebrane/dostarczone + komunikat „sprawdź stany”.
- Źródło B2B: status `10468`.
- Dalej działa łańcuch statusu `10468`:
  - `loyaltyMember` = TAK: BO (punkty lojalnościowe w sklepie),
  - B2B: BO (status B2B → Bigin) (Bigin: „Zamówienie dostarczone”) i e-mail do klienta „B2B - zam. wysłane + fv (2025)”.

Nie da się tego cofnąć: punkty i mail wychodzą od razu.

**`51019` wyślij sms przypominający 1**
- **Brak warunków w BL**: SMS „paczka czeka przypomnienie 1” („Dzień dobry tu Opcja Natura. Piszemy z przypomnieniem o czekającej paczce…”) wychodzi dla każdego zamówienia, na którym się go uruchomi. SMS jest płatny i nie da się go cofnąć.
- Po wysłaniu automat **dopisuje** do Pola dodatkowego 1 (`extra_field_1`) tekst `sms_przyp_1: <data wysłania>`; to, co było w polu, zostaje. Ślad powstaje też wtedy, gdy zdarzenie uruchomi człowiek w panelu, więc to jedyne pewne źródło „czy przypomnienie już szło”. Zamówienia sprzed wdrożenia (grudzień 2026) go nie mają: tam zostają dopiski zespołu w uwagach („przypomnienie sms 30,11”).
- BL nie widzi SMS-ów ani rozmów z telefonu firmowego: o nie zawsze pytasz osobę.
- Warunki pilnuje agent (`zapisy.md`, sekcja 4). Najlepiej działa przy paczce czekającej w punkcie; przy kurierze można, ale lepiej zadzwonić.
- Automatyczny SMS „SMS InPost/Orlen – paczka czeka w punkcie” idzie sam przy statusie kuriera „Oczekuje w punkcie” (sklep, paczkomat/Orlen); `51019` to ręczne przypomnienie po nim.

## 3. Mapa automatów według etapu (grupy z panelu)

Wyłączonych jest 13 ze 101 akcji (m.in. drugi mail „Allegro przyjęto”, przesyłki Allegro/Kaufland/TikTok po spakowaniu, cała grupa TedMark, martwe statusy). Tabela opisuje akcje włączone, chyba że ma [WYŁ].

| Grupa | Zdarzenie → warunki | Akcje |
| :-- | :-- | :-- |
| bez grupy | ustawiono status `10455` [WYŁ] | wydruk etykiety |
| | `37401` Wyślij webhook | BO (status B2B → Bigin) |
| | `49109` Zgłoszenie zwrotu paragonu | status „zwrot - środki do zwrotu” + Google Apps Script (ewidencja zwrotów) |
| POBRANO_ZAMOWIENIE | pobrano, sklep odbiór / do wysyłki | mail „dziękujemy za zamówienie” (osobiste / wysyłka) |
| | pobrano, Amazon / sklep / Allegro | Slack `transactions_notifications` |
| | pobrano, B2B w `9886` | BO + Slack `drogerie_zamowienia` + Zapier |
| | pobrano, B2B w Rozliczenie komisu | BO + Slack `#baselinker-bot` |
| spakowano | spakowano, przesyłka bez „odbiór osobisty” | status `10476` → `21866` |
| | spakowano, przesyłka „osobisty/odbiór” | status `10475` → `38111` (bezpośrednio) |
| | spakowano, bez Amazona, bez faktury, bez `77056` | `41214` paragon |
| | status `10476` + rodzaj przesyłki, źródło sklep/osobiście | przesyłka InPost Paczkomaty / Kurier / FedEx / ORLEN |
| | utworzono przesyłkę po spakowaniu | wydruk etykiety + status `10455` |
| wysyłka | `10455` + kurier „przekazano kurierowi” | status `9888` |
| | `9888`, sklep / Allegro | mail „paczka wysłana” |
| | kurier „dostarczono” przy `9888` | status `17910` |
| | `9888` 3 dni robocze | Slack `#baselinker-bot` |
| odbiór osobisty | status `10475`, nie B2B, nie Allegro | mail „paczka czeka na odbiór” |
| | `332` ręcznie | sekcja 2 |
| koniec | `17910` lub `10468` + `loyaltyMember` = TAK | BO (punkty) |
| SMS | kurier „wydano do doręczenia”, sklep, kurier | SMS „kurier dziś przyjedzie” |
| | kurier „oczekuje w punkcie”, sklep, paczkomat/Orlen | SMS „paczka czeka w punkcie” |
| zwroty | kurier „Zwrot” | status „zwrot - zarej. u kuriera” + Slack |
| | `30691` przy „zwrot - zarej. u kuriera” | mail „Paczka zwrócona” + status „zwrot - wysłany @” |
| | „zwrot - wysłany @” 2 dni | status „środki do zwrotu” + Slack |
| | status „zwrot - wypakowano” | anuluj zamówienie + `38110` |
| | `45540` | `38110` (gdy `77970` ≠ TAK): BO (przywrócenie stanów), ustawia `77970` i `77969`, komunikat |
| B2B | `10455` + `SHIPMENT` | mail „Drogeria – wysyłka w komis” |
| | „przekazano kurierowi” + `SHIPMENT` | status „wysłane w komis” |
| | `9888` / `10475` / `17910` / `10468`, źródło B2B | BO (status B2B → Bigin) (Bigin); przy `10468` też mail z fakturą |
| | [WYŁ] `9888` + `DIRECT_SALE` + faktura w wFirma, `b2b_client_id` różny od `427926000000764019` | 2 h → mail z fakturą |
| | usunięto zamówienie B2B | BO |
| | `10475` lub `9888` + chce fakturę + `DIRECT_SALE` + bez „bez fv” + ≥ 0,01 + PLN | faktura wg `b2b_paymentDue` (7/14/21/30/60, pobranie, puste = 14) → `48184`. Uwaga: przy „pobranie” są dwie włączone akcje o tych samych warunkach (seria 14 dni i seria pobranie) |
| sklep faktury | pobrano odbiór osobisty bez faktury | paragon |
| | `10455` + FV imienna / sklep z NIP / bez NIP | faktura w odpowiedniej serii |
| Allegro, Kaufland, TikTok, Amazon, TedMark | pobrano / spakowano | maile, status nieopłacone, przesyłki, Zapier; Amazon AFN: faktura + `38111` |
| tworzenie wysyłek | zmieniono `78572` | ustaw sposób wysyłki + komunikat `40623` |
