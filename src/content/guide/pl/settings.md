---
title: Ustawienia
description: Wszystkie ustawienia Fret prostymi słowami. Wszystko działa bez restartu.
order: 9
---

Ustawienia otwiera się kołem zębatym w prawym górnym rogu. Każda zmiana działa **bez ponownego uruchamiania Fret**. Jeśli sekcja ma przycisk zapisu, należy go kliknąć.

## Skrajnia

**Skrajnia** to maksymalna prędkość całej rampy, dzielona między pobierania. Można wybrać proponowaną wartość, **Bez limitu** albo **inna**, by wpisać własną. Trwające pobierania od razu zwalniają lub przyspieszają.

> **Dobrze wiedzieć** Aby zostawić miejsce na łączu, warto wybrać skrajnię nieco poniżej przepustowości. [Godziny pracy rampy](/pl/guide/dock) mogą też obniżać ją tylko o określonych porach.

## Bramy rampy

- **Bramy rampy**: ile paczek podróżuje jednocześnie, od 1 do 12. Domyślnie: 3.
- **Segmenty na paczkę**: na ile kawałków naraz pobierany jest duży plik, od 1 do 16. Domyślnie: 4. Niektóre usługi przyjmują mniej: Fret pracuje dalej z połączeniami, które przyjmują.
- **Rampa otwarta**: wyłączona, nic nie wyjeżdża, a paczki w drodze wracają na rampę, zachowując to, co odebrały.
- **Torrenty przewozi**: spedytor lub klient torrent, gdy oba są połączone. Każda przesyłka może wybrać inaczej. Patrz [Torrenty i usenet](/pl/guide/torrents-usenet).

## Godziny pracy rampy

Tygodniowe przedziały, by zamknąć rampę, zmniejszyć skrajnię lub otworzyć przedział przesyłek **Nocna**. Patrz [Śledzenie paczek na rampie](/pl/guide/dock).

## Odkładaj doręczone przesyłki

Jak długo w pełni doręczona przesyłka zostaje na rampie, zanim trafi do [magazynu](/pl/guide/warehouse): 1 godzina, 6 godzin, 1 dzień (domyślnie), 3 dni, 7 dni albo **Nigdy**.

**Zapominaj odłożone przesyłki**: po 30 dniach, 90 dniach, 1 roku albo **Nigdy** (domyślnie). Czyszczony jest tylko [rejestr](/pl/guide/warehouse), pliki zostają.

## Alejki

Nazwane foldery, których reguły sortują przesyłki. Kolejność ma znaczenie: wygrywa pierwsza pasująca alejka. Patrz [Magazyn](/pl/guide/warehouse#alejki). Na koniec należy kliknąć **Zapisz alejki**.

## Odbiór i rozpakowywanie

- **Odbiór (Click'n'Load)**: przyjmowanie linków ze stron i rozszerzeń. Patrz [Wysyłanie z przeglądarki](/pl/guide/browser).
- **Potwierdzaj odebrane przesyłki**: odebrane przesyłki czekają na rampie na Państwa zgodę. Domyślnie włączone i najlepiej tak zostawić.
- **Automatyczne rozpakowywanie** i **Wyrzucaj kartony**: patrz [Rozpakowywanie](/pl/guide/unpacking).
- **Zapisane hasła**: po jednym w wierszu, próbowane po haśle przesyłki.

## Powiadomienia

Jedna wiadomość na przesyłkę, gdy nic się już w niej nie rusza, łącznie z rozpakowywaniem: doręczona albo ile paczek się nie udało. Paczka wstrzymana ręcznie to nie błąd: wiadomość na nią czeka.

- **ntfy**: należy zainstalować aplikację ntfy na telefonie, zasubskrybować temat i wpisać ten sam w polu **Temat**. Na publicznym serwerze każdy, kto zna temat, czyta wiadomości: najlepiej wybrać nazwę nie do odgadnięcia.
- **Webhook**: adres, który otrzymuje wynik, dla własnych narzędzi.
- **S.O.K Server**: jego adres i **Klucz sortowania**, utworzony w S.O.K w sekcji „Automatyczne sortowanie”. To, co doręczono, trafia wtedy od razu do Państwa biblioteki.

Po zapisaniu przycisk **Wyślij test** pozwala sprawdzić, czy wiadomość dociera.

## Wygląd

Te ustawienia dotyczą tylko **tej przeglądarki**:

- **Motyw**: **Rampa nocą** (ciemny), **Rampa za dnia** (jasny) lub **Auto**, by podążać za systemem;
- **Język**: domyślnie język przeglądarki.

## Dostęp do rampy

**Zmień hasło**: należy wpisać obecne, a potem nowe, o długości co najmniej 8 znaków. Każde urządzenie musi zalogować się ponownie, również to.

## Tokeny API

Tokeny pozwalają wierszowi poleceń i skryptom korzystać z Fret bez przeglądarki. Proszę nadać tokenowi nazwę, kliknąć **Utwórz**, a potem **Kopiuj**: token jest pokazywany **tylko raz**. **Unieważnij** go usuwa, a skrypty, które go używały, od razu tracą dostęp.

<div class="more"><b>Więcej informacji</b><p>Dokumentacja techniczna (po angielsku), ze szczegółami i ustawieniami zaawansowanymi: <a href="https://opalehq.github.io/fret/use/settings/">Ustawienia</a> · <a href="https://opalehq.github.io/fret/use/notifications/">Powiadomienia</a> · <a href="https://opalehq.github.io/fret/operate/configuration/">Konfiguracja</a> · <a href="https://opalehq.github.io/fret/api/">API</a></p></div>
