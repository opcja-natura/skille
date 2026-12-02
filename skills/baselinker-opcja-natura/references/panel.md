# Panel BL: jak zespół pracuje (odbicie strony szkoleń)

Źródło prawdy dla ludzi to strona szkoleń https://szkolenia.opcjanatura.pl, moduł „BaseLinker: obsługa zamówień”. Ten plik ma te same zasady w skrócie, z ID, żeby agent pomagał człowiekowi przy panelu i nie radził inaczej niż lekcja. Przy sprzeczności: zgłoś ją, nie wybieraj sam. Po kroki ze zrzutami odsyłaj człowieka do lekcji. Role i ścieżka pytań: `SKILL.md`.

## Pakowanie (Pick&Pack)

- Start: na co dzień **kod Pick&Pack skanowany skanerem** przy stanowisku (paczki lecą po kolei); pojedyncze zamówienie: otwarta karta + klawisz `~`. Filtrów do pakowania się nie ustawia.
- Przed włożeniem kosmetyku: data ważności i dokręcenie.
- Przyciski ✓ (zalicz pozycję) i + tylko wyjątkowo: kosmetyki bez EAN albo bez etykiety. Kosmetyku ze zniszczoną etykietą się nie wysyła.
- Pozycje bez fizycznego towaru (rabat, np. `Rabat lojalnosciowy23`; pakowanie prezentowe) BL zalicza sam.
- Nagłówek ekranu: dymek = uwagi i komentarz kupującego; `extra_field_1` (`Store, newsletter, orders: N`, N = wcześniejsze zamówienia klientki); `extra_field_2` (kupon); sposób wysyłki i moduł kuriera.
- Pakowanie prezentowe: pozycja SKU `pakowanie-swieta` + w uwagach `pakowanie-swieta_N 'Kosmetyk'xK …` = lista kosmetyków do N-tego prezentu; reszta pozycji idzie poza prezent.
- Próbek nie dokłada się do każdej paczki (brak stałej zasady). Kolejność kurierów nie jest stała.
- Brak kosmetyku na stanie: zgłoszenie wewnętrzne (Kaśka → Karina) i ustalenie z klientką; nie pakuje się „tego, co jest”.
- Po spakowaniu rozchód robi akcja automatyczna (`przeplywy.md`, sekcja 3): w karcie ✓ „Zrealizowane” i pole `77969` = TAK.

## Przesyłki i kurierzy

- Zmiana przewoźnika lub punktu po utworzeniu przesyłki: w sekcji Przesyłki **⋮ → Anuluj przesyłkę**, potem nowa przesyłka. Kurierzy liczą opłaty za realnie zeskanowane paczki.
- Liczenie paczek dla kuriera: zapisane filtry **PACZKI InPost**, **PACZKI orlen paczka**, **PACZKI fedex** (są też warianty `_WEEKEND`); kurier podaje liczbę zeskanowanych paczek, zespół zapisuje ją na liście.
- B2B: przesyłkę tworzy operator ręcznie (wymiary kartonu, waga, kurier); odbiór zamawia ręcznie: **Wtyczki → wtyczka kuriera → Zamów odbiór**. Nie każdy kurier przyjeżdża sam. Palety jeżdżą różnymi przewoźnikami.
- Awizacje B2B: ze skrzynki sklep@, szkic pisze agent, człowiek sprawdza komplet danych (`awizacje.md`).

## Gdy coś nie wyszło z drukarki

Brak etykiety albo paragonu po spakowaniu: nie pakuje się drugi raz i nie zmienia statusu. Jest przesyłka w sekcji Przesyłki → ponowny wydruk przyciskiem **ETYKIETA**; przyciski przewoźników tworzą **nową** przesyłkę. Brak przesyłki albo czerwony znak w historii akcji → lider hubu.

## Odbiór osobisty

Po spakowaniu `10475`. Paczka z karteczką z nazwiskiem na półce; klientka niczego nie podpisuje. Po wydaniu osoba wydająca ręcznie: **Zdarzenia własne → Odebrano/dostarczono** (BL nie zrobi tego sam, nie ma skanu kuriera).

## Reklamacje

Jakościowe (wada kosmetyku): Agata. Logistyczne (uszkodzenie w transporcie, zguba, braki w paczce), także u przewoźnika: team e-com (Kaśka). Folder w BL: **reklamowane**.

## Zdarzenia własne (menu w karcie)

| Zdarzenie | Kiedy |
| :-- | :-- |
| Odebrano/dostarczono | wydany odbiór osobisty |
| Ściągnij z magazynu | rozchód, gdy akcja automatyczna nie zadziałała; ponowienie przy zdjętym towarze zdejmie go drugi raz (`kontrole.md` A1) |
| Przyjęto paczkę zwrotu | paczka zwrotna fizycznie u nas |
| Wyślij webhook | techniczne |
| Przywróć stany produktów | cały towar zamówienia wraca na Central (`77970`) |
| Zgłoszenie zwrotu paragonu | zwrot paragonu przy rozliczeniu zwrotu |

## Paragon i faktura

- Paragon wystawia akcja automatyczna po pakowaniu (drukarka fiskalna); papierowy paragon idzie bezwzględnie do każdej paczki ze sklepu. `77056` „bez paragonu” = nie wystawiamy.
- Sklep www nie ma w kasie pola na fakturę (zawsze wysyła `want_invoice` 0): dane do faktury klientka podaje poza kasą (komentarz albo mail na sklep@), a znaczek „klient chce fakturę” i dane w BL ustawia hub przed wysyłką.
- Faktura: akcja automatyczna, gdy klient chce fakturę (znaczek przy danych do faktury; same dane nie wystarczą), przy wejściu w `9888` Wysłane albo `10475` Spakowano - odbiór osobisty. Przykładowa reguła B2B: typ `DIRECT_SALE`, w `extra_field_2` brak „bez fv / bez faktury / brak faktury”, wartość ≥ 0,01, `b2b_paymentDue` 30, PLN → seria „B2B SpZoo-30dni”, potem zdarzenie wysyłki maila z fakturą; błąd → zdarzenie „Błąd tworzenia faktury”.
- **Faktura idzie od razu do KSeF: po wystawieniu nic się nie zmienia.** Dane do faktury muszą być poprawne przed tym statusem.
- Seria numeracji trzyma ustawienia faktury (np. termin płatności).
- Faktura po wystawionym paragonie: paragon do tabeli anulowanych paragonów (= ewidencja zwrotów, `ewidencja-zwrotow.md`, kolumna G z powodem) → dane do faktury w BL → faktura ręcznie z właściwej serii.

## Zamówienie ręczne (telefon, klientka na miejscu)

Zakłada osoba, która rozmawia. Automaty działają tak samo jak dla zamówień z API: rozchód uruchamia status Spakowano, pozostałe akcje mają triggery kurierskie. Kolejka zamówień ręcznych: `360101` ręczne - wysyłka, odbiór. Zamówienie założone w panelu bez wybrania statusu BL wrzuca do `9886` B2B - wysyłka, odbiór (status główny konta): trzeba je przenieść do `360101`. „Potwierdź zamówienie” nie jest używane. Płatność: preferowany BLIK na terminalu; przelew → `313961` on hold do wpłaty; pobranie. Bez punktów Moja Opcja Natura. Pole `78572` „ustaw wysyłkę” = ręczne ustawienie przewoźnika.

## Wyszukiwanie, uwagi, raport

- Wyszukiwarka panelu szuka w **otwartym folderze**; wszędzie = najpierw folder „Wszystkie”. Po numerze BL: wyszukiwarka albo adres `orders.php#order:<id>`.
- Uwagi: format `PODPIS: co zrobiono; wynik; co dalej`, bez daty i godziny; każdy ma swój skrót. Limit 200 znaków, cudzych wpisów się nie kasuje.
- Zapisane filtry zespołu (tylko panel): m.in. „Klient podał komentarz”, „sprawdz realizacje magazynu spzoo”, „sprawdz wystawienie paragonow”.
- Raport dnia: liczba spakowanych paczek z BL (`raport-dzienny.md`), wartość brutto z raportu dobowego drukarki fiskalnej.
