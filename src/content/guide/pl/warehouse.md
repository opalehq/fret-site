---
title: Magazyn
description: Gdzie trafiają pliki, jak przesyłki są odkładane i jak je odnaleźć.
order: 8
---

**Magazyn** to dwie rzeczy:

- na dysku: **folder pobierania**, do którego doręczana jest każda paczka;
- w interfejsie: ekran **Magazyn**, czyli **rejestr** przesyłek, które dotarły, i **stan** dysku.

Rampa trzyma to, co w ruchu, magazyn to, co dotarło.

## Gdzie trafiają pliki

Każda przesyłka jest doręczana do folderu wybranego w nowej przesyłce (na przykład `series/doc`) albo do katalogu głównego. Link do folderu odtwarza własne drzewo.

Pobierany plik ma rozszerzenie `.fret`, a przy doręczeniu dostaje swoją prawdziwą nazwę. Plik, który już istnieje, **nigdy nie jest nadpisywany**: paczka jest wtedy oznaczana jako **Już w magazynie**.

## Alejki

**Alejka** to nazwany folder magazynu, na przykład **Filmy** dla `wideo/filmy`. Alejki tworzy się w **Ustawienia › Alejki**, z jedną lub kilkoma regułami:

- **Rozszerzenia**: koniec nazwy pliku, na przykład `mkv, mp4`;
- **Przewoźnicy**: skąd pochodzi paczka;
- **Słowa w nazwie**: tekst zawarty w nazwie pliku lub przesyłki.

Gdy wyrusza jej pierwsza paczka, przesyłka bez folderu trafia do **pierwszej** alejki z pasującą regułą. Wystarczy jedna reguła, a cała przesyłka pozostaje razem. Jeśli żadna nie pasuje, trafia do katalogu głównego. Folder lub alejka wybrane w nowej przesyłce mają zawsze pierwszeństwo, a to, co już doręczone, nie jest przenoszone.

## Odkładanie przesyłek

Przesyłka zostaje **odłożona**, czyli opuszcza rampę i trafia do rejestru, gdy **wszystkie** jej paczki są doręczone:

- sama, po czasie wybranym w **Ustawienia › Odkładaj doręczone przesyłki**: domyślnie 1 dzień, od 1 godziny do 7 dni, albo **Nigdy**;
- od razu, przyciskiem **Do magazynu: 2 doręczone przesyłki** na rampie albo **Do magazynu** na stronie jednej z jej paczek.

Przesyłka ze zwrotem do nadawcy lub uszkodzoną paczką zostaje na rampie, żeby była widoczna. Odłożenie niczego nie zmienia na dysku: przesyłka zmienia tylko ekran.

## Rejestr

Odłożone przesyłki są wymienione od najnowszej.

- **Szukaj w rejestrze**: słowo z nazwy przesyłki, paczki lub linku albo numer paczki, na przykład `FR-0042`.
- **Wszyscy przewoźnicy**: pokazuje tylko przesyłki jednego przewoźnika.

Po kliknięciu przesyłki pojawia się jej etykieta, z paczkami i folderem. Można wtedy:

| Działanie | Skutek |
| --- | --- |
| **Rozpakuj ponownie** | Ponownie uruchamia rozpakowywanie jej archiwów, w razie potrzeby z hasłem. |
| **Usuń z rejestru** | Przesyłka znika z rejestru; pliki zostają na dysku. |
| **Usuń pliki** | Kasuje też jej pliki z dysku. Fret prosi o potwierdzenie. |

### Porządki w rejestrze

Rejestr zachowuje wszystko, chyba że w **Ustawienia › Magazyn › Zapominaj odłożone przesyłki** zostanie wybrany czas: 30 dni, 90 dni lub 1 rok. Starsze przesyłki same opuszczają wtedy rejestr. Przesyłka z uszkodzoną paczką, z paczką przewożoną ponownie lub z nieudanym rozpakowaniem zostaje. **Pliki nigdy nie są usuwane**, ale Fret nie rozpoznaje już linków zapomnianej przesyłki.

## Stan dysku

Po prawej stronie ekranu **Twój dysk** pokazuje zajęte i wolne miejsce oraz największe foldery magazynu.

## Statystyki

U góry ekranu **Statystyki** pokazują paczki doręczone w ciągu ostatnich 30 dni, ostatniego roku lub od początku, z podziałem **Według przewoźnika** i **Według spedytora**. Liczby zostają, gdy przesyłka opuszcza rejestr, i nigdy nie wychodzą poza Państwa komputer.

<div class="more"><b>Więcej informacji</b><p>Dokumentacja techniczna (po angielsku), ze szczegółami i ustawieniami zaawansowanymi: <a href="https://opalehq.github.io/fret/use/warehouse/">Magazyn</a></p></div>
