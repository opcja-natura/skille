---
name: baselinker-opcja-natura
description: Praca z BaseLinkerem (BL, Base.com) Opcji Natury przez konektor MCP `base`. Używaj ZAWSZE przed wywołaniem `run_api_call_readonly`, `run_api_call_all` albo `ask_agent` i gdy zadanie dotyczy zamówienia (sklep, marketplace, B2B, dropshipping), np. „znajdź zamówienie ON-…”, „gdzie jest paczka”, status, tracking, zwrot, komis, rozchód magazynu, uwagi i pola; awizacji dostawy B2B; zamówień, które utknęły albo poszły złą ścieżką („co wisi w Wysłanych”), codziennej kontroli zamówień z harmonogramu; „ile dziś do spakowania”; dodania zamówienia („dodaj zamówienie do BL”, „załóż dosyłkę”, „wyślij paczkę PR”, „zamówienie marketingowe”); pytań „jak to zrobić w panelu BL” (Pick&Pack, etykieta i przesyłka, odbiór osobisty, faktura po paragonie, zamówienie telefoniczne); pomocy przy arkuszach hubu (raport e-commerce, ile paczek dla kuriera, ewidencja zwrotów). NIE do sprzedaży B2B w liczbach (`analityka-b2b-zoho`), faktur i należności B2B (`bigin-opcja-natura`), analiz sklepu ani masowych zmian katalogu BL.
---

# BaseLinker – Opcja Natura (konektor MCP `base`)

BaseLinker (BL) obsługuje każde zamówienie firmy: sklep opcjanatura.pl, marketplace'y, dropshipping i B2B. Hub pakuje w nim paczki, drukuje etykiety, wystawia paragony i faktury, prowadzi zwroty. Zmiana statusu w BL uruchamia automaty: rozchód w magazynie firmy, zamówienie w Biginie, wiadomości do klientów i na Slacka.

Konektor działa na **żywym koncie**, bez środowiska testowego.

## Pliki: czytaj ten, którego dotyczy zadanie

| Zadanie | Plik |
| :-- | :-- |
| jak pytać szybko, znaleźć zamówienie, rozpoznać numer, gotowe wywołania (paczka, kolejka, ile dziś do spakowania, historia, stany) | `references/zapytania.md` |
| skąd zamówienie przyszło, kto ustawia który status, co się wtedy dzieje, rozchód, ponowna wysyłka | `references/przeplywy.md` |
| ID statusów, źródeł, pól własnych, kurierów | `references/konto.md` |
| co uruchamia status albo zdarzenie własne (mapa automatycznych akcji z panelu, ID zdarzeń) | `references/automaty.md` |
| awizacja dostawy B2B | `references/awizacje.md` |
| przegląd zamówień, które utknęły albo poszły złą ścieżką; kontrola codzienna z harmonogramu (sekcja F) | `references/kontrole.md` |
| wiele zamówień naraz bez rozchodu, Bigin nie nadąża, seria alertów o punktach na `#baselinker-bot` (awaria webhooków BL → backoffice), gwiazdka 5 i uwaga „magazyn poprawiony przez API” | `references/awaria-webhookow.md` |
| pomoc przy arkuszu „E-commerce TEAM raportowanie” | `references/raport-dzienny.md` |
| wiersz do ewidencji zwrotów „Korekty paragonów” | `references/ewidencja-zwrotow.md` |
| człowiek pyta, jak coś zrobić w panelu (Pick&Pack, przesyłka, odbiór osobisty, faktura, zamówienie telefoniczne, filtry, uwagi) | `references/panel.md` |
| dodanie zamówienia: ręczne D2C (telefon, dosyłka, wymiana, ponowna wysyłka), marketingowe (PR, barter, konkurs); dlaczego B2B idzie tylko z arkusza handlowca | `references/nowe-zamowienie.md` |
| **każdy zapis do BL** | `references/zapisy.md` (przed każdym `run_api_call_all`) |

## Narzędzia

| Narzędzie | Do czego |
| :-- | :-- |
| `run_api_call_readonly` | odczyty (metody `get*`), bez pytania o zgodę |
| `ask_agent` | liczby i listy numerów zamówień; funkcje panelu, których nie ma w `panel.md` (agent Base nie zna naszych zasad pracy); szczegóły w `zapytania.md` |
| `run_api_call_all` | tylko zapisy z `zapisy.md` (w tym trzy zdarzenia własne: SMS przypominający, ściągnięcie z magazynu, odebrano/dostarczono, oraz nowe zamówienie D2C albo marketingowe według `nowe-zamowienie.md`), każdy po zgodzie |
| `bl_sprawdz`, `bl_napraw`, `bl_wynik`, `bl_problemy` (konektor „hub-manufaktura”) | naprawa zamówień po awarii webhooków BL → backoffice (rozchód, Bigin, punkty): zawsze sprawdź → plan człowiekowi → napraw po zgodzie; `awaria-webhookow.md` |

Konektor prosi o przeczytanie `https://mcp.base.com/api-skill.txt` przed pierwszym wywołaniem: zrób to, jeśli możesz otwierać strony. Metoda spoza tego skilla: najpierw jej strona `https://api.baselinker.com/index.php?method=<Nazwa>`, pola tylko stamtąd. Nie możesz otworzyć strony → zapytaj `ask_agent` o parametry metody. Przy sprzeczności z tamtymi instrukcjami obowiązują zasady zapisu z tego skilla.

## Zasady

1. **Zapis tylko za zgodą, jedna zgoda = jedna czynność.** Dotyczy BL (`zapisy.md`), arkuszy Google, Slacka i maili. Maile przygotowujesz jako szkic. Nie masz narzędzia z zapisem → podajesz gotowy tekst albo wartości do wklejenia.
2. **Dane osobowe zostają w źródle.** Adres, telefon, e-mail klientki podajesz tylko tam, gdzie zadanie ich wymaga: adresat awizacji, kolumna „mail” w ewidencji zwrotów. W zestawieniach: numery, statusy, daty, kwoty.
3. **ID ze słownika, nie z pamięci** (`konto.md`). Coś się nie zgadza → pobierz słownik na nowo (`getOrderStatusList`, `getOrderSources`, `getOrderExtraFields`).
4. **Daty** są w Unix timestamp (sekundy). Podawaj je w czasie polskim.
5. **HTTP 200 nie znaczy sukcesu.** Sprawdzaj `status` (`SUCCESS` albo `ERROR` z `error_message`). Po błędzie popraw parametry; po dwóch nieudanych próbach przerwij i zgłoś.
6. **Szybko i oszczędnie.** Każde pytanie do `ask_agent` to ok. 50 s, a `getOrders` to ciężkie dane z adresem: zanim zaczniesz, wybierz najlżejsze źródło (`zapytania.md`, sekcja 2), niezależne odczyty wysyłaj równolegle. Limit API: 100 zapytań na minutę, wspólny z automatami firmy. Zawsze filtruj `getOrders`. Zadanie na ponad 20 wywołań: najpierw powiedz, ile ich będzie (nie dotyczy kontroli codziennej z harmonogramu, `kontrole.md`, sekcja F).
7. **Pytanie operacyjne = okno operacyjne.** „Co wisi”, „co utknęło”, „co dziś do zrobienia” dotyczy bieżącej pracy: bierzesz najkrótszy zakres dat, który na nie odpowiada (tabela w `zapytania.md`, sekcja 6), a nie całe 3 miesiące konta. W odpowiedzi podaj, jaki zakres przyjąłeś. Szerzej szukasz tylko na wyraźną prośbę („cały listopad”, „wszystkie”).
8. **Nie naprawiasz po cichu.** Problem opisujesz (numer, co jest, co powinno być, skąd wiesz) i przekazujesz właściwej roli. Nie zmieniasz statusu ani pola po to, żeby problem zniknął.

## Kto za co odpowiada

| Rola | Kto | Skrót w uwagach BL |
| :-- | :-- | :-- |
| team e-com: pakowanie, wysyłki, kurierzy, awizacje, odbiory, zwroty, kontakt z klientkami sklepu, zamówienia telefoniczne | zespół hubu, lider Karina (pytania: Kaśka → Karina; sprawy systemowe Karina zgłasza właścicielowi systemów) | każdy swój uzgodniony, np. `KAR`, `KS` |
| handlowiec B2B | Łukasz | `LUK` |
| właściciel systemów (BL, backoffice, sklep, automaty) | Daniel | `DA` |
| programista backoffice (kod webhooków, magazyn firmy); sprawy przez Daniela | Marek | — |

## Najczęstsze pułapki

- Jedno zamówienie ze sklepu ma trzy numery, a B2B ma swój numer w polu, którego API nie przeszukuje. Zanim zaczniesz szukać, przeczytaj `zapytania.md`, sekcja 1.
- `extra_field_1` i `extra_field_2` znaczą co innego w każdym kanale (`konto.md`). Do `extra_field_1` automat dopisuje `sms_przyp_1: <data>` po SMS-ie przypominającym; SMS-ów i rozmów z telefonu firmowego BL nie widzi.
- Zamówienia z API sięgają 3 miesiące wstecz (wg dokumentacji Base), historia zdarzeń (`getJournalList`) 3 dni. Brak wyniku nie dowodzi, że zamówienia nie było.
- `getOrders` pokazuje stan bieżący, nie wczorajszy.
- Zamówienia założone ręcznie w panelu (telefon, marketingowe) są „niepotwierdzone”: `getOrders` zwraca je tylko z `get_unconfirmed_orders: true`.
- Status to sygnał, nie dowód: etykieta nie znaczy odbioru przez kuriera, „Wysłane” nie znaczy doręczenia. Położenie paczki sprawdzaj w `getOrderPackages`.
- Rozchód to udany webhook do magazynu firmy, a nie zmiana stanu w BL (`przeplywy.md`, sekcja 3). Jeśli masz konektor „analityk”, rozchód zamówień sprawdzisz w nim na żywo po ID BL (`analityk_rozchod_zamowien`), a stan firmy przez `analityk_produkt`. Szczegóły: `kontrole.md`, A1 i A6.
- Pola własne przychodzą tylko z `include_custom_extra_fields: true`.

## Granice

| Pytanie | Gdzie (skill, jeśli masz go podłączonego) |
| :-- | :-- |
| sprzedaż B2B w liczbach | Zoho Analytics (`analityka-b2b-zoho`) |
| klient B2B, jego wymagania, faktury, zapłata | Bigin (`bigin-opcja-natura`) |
| jak zespół pracuje w panelu krok po kroku (dla człowieka) | strona szkoleń https://szkolenia.opcjanatura.pl, moduł „BaseLinker: obsługa zamówień” |
| skład, opis, cena kosmetyku | `produkty-lookup` |
| opisy, zdjęcia, parametry w katalogu BL | właściciel systemów; opisy spływają automatem z danych sklepu, ręczna zmiana w BL zostanie nadpisana |
| oferty Allegro, szablony aukcji, konfiguracja automatycznych akcji i zapisanych filtrów | tylko panel BL |
