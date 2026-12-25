---
title: Torrenty i usenet
description: Linki magnet, pliki .torrent i .nzb, powierzane klientowi, z którego już Państwo korzystają.
order: 6
---

Fret nie jest ani klientem torrent, ani klientem usenet: **steruje tym, z którego już Państwo korzystają**. Link magnet, plik `.torrent` lub `.nzb` dodaje się obok linków; klient go pobiera, Fret śledzi go na rampie, a potem odkłada do magazynu.

| Klient | Wersja | Co przewozi |
| --- | --- | --- |
| **qBittorrent** | 5.0 lub nowsza | Linki magnet i pliki `.torrent` |
| **Transmission** | 4.0.1 lub nowsza | Linki magnet i pliki `.torrent` |
| **SABnzbd** | 4.0 lub nowsza | Pliki `.nzb` |
| **NZBGet** | 24.3 lub nowsza | Pliki `.nzb` |

Bez klienta torrent torrentami może zająć się AllDebrid lub Real-Debrid: patrz koniec tej strony.

## Połączenie klienta

Na ekranie **Przewoźnicy**, w części **Klienci**, proszę wybrać swój program, wpisać jego **Adres** (na przykład `http://192.168.1.10:8080`) i dane logowania, a potem kliknąć **Połącz**. Gdy wszystko się zgadza, pojawia się **Połączony**.

- **qBittorrent**: proszę włączyć jego interfejs WWW, a potem wpisać nazwę użytkownika i hasło.
- **Transmission**: proszę włączyć zdalny dostęp i wpisać adres IP zamiast nazwy.
- **SABnzbd**: klucz API znajduje się w jego ustawieniach, w części „Ogólne”.
- **NZBGet**: nazwa użytkownika i hasło znajdują się w jego ustawieniach, w części „Security”. Historia powinna pozostać włączona: Fret znajduje w niej ukończone pobierania.

## Dostęp Fret do plików

Aby odłożyć pobrane pliki, Fret musi **widzieć folder klienta**. Jeśli folder nie ma tej samej ścieżki dla obu, proszę go dodać w części **Odpowiadające sobie foldery**.

> **Dobrze wiedzieć** Przy Dockerze proszę dać Fret i klientowi jeden wspólny folder, w którym jest też magazyn. Inaczej Fret musi kopiować pliki, a udostępniany torrent zajmuje dwa razy więcej miejsca. [Dokumentacja](https://opalehq.github.io/fret/use/torrents-usenet/) zawiera przykład do skopiowania.

## Dodawanie pobierania

Na ekranie **Nowa przesyłka** proszę wkleić linki magnet między innymi linkami albo kliknąć **Dodaj .torrent lub .nzb**. Pliki można też upuścić na stronę. Jedna przesyłka może łączyć wszystko.

Te paczki nie zajmują **żadnej bramy rampy**, a skrajnia ich nie spowalnia: klient ma własne limity.

Aby wybrać, co wyjeżdża, proszę włączyć **Wybierz pliki przed wysyłką**. Torrent czeka na rampie: wystarczy otworzyć jego paczkę, wybrać pliki i ją wysłać.

Strona paczki pokazuje też **Pliki**, **Trackery** i **Peery** torrenta. **Wstrzymaj na rampie** i **Zwolnij** wstrzymują go i wznawiają w kliencie.

## Co trafia do magazynu

| | Torrent | Plik `.nzb` |
| --- | --- | --- |
| Kiedy | Jego pliki są kompletne | Klient go naprawił i rozpakował |
| W magazynie | Te same pliki, bez zajmowania podwójnego miejsca, jeśli oba foldery są na tym samym dysku | Pliki, przeniesione |
| W kliencie | Torrent jest dalej udostępniany | Plików już nie ma |

**Usuń pliki** w magazynie nie przerywa udostępniania. Jeśli klient pobiera prosto do magazynu, istnieje tylko jeden egzemplarz: Fret pyta, zanim usunie go razem z torrentem.

## Co klient już zawiera

**Zobacz pobierania** pokazuje wszystko, co zawiera klient, także to, co dodano bez Fret. **Przejmij** zamienia pobieranie w przesyłkę, śledzoną, a potem odkładaną jak inne.

## Torrenty przez spedytora

AllDebrid i Real-Debrid też pobierają torrenty, po swojej stronie: każdy plik staje się potem paczką, przewożoną jak link. Z Państwa łącza nic nie jest udostępniane.

**Torrenty przewozi** w nowej przesyłce wybiera między spedytorem a klientem. Wybór domyślny jest w **Ustawienia › Bramy rampy**.

> **Dobrze wiedzieć** Tę trasę sprawdzono na symulacji obu usług, a nie na prawdziwych kontach. Jeśli coś nie działa z Państwa kontem, [prosimy o wiadomość](https://github.com/opalehq/fret/issues).

<div class="more"><b>Więcej informacji</b><p>Dokumentacja techniczna (po angielsku), ze szczegółami i ustawieniami zaawansowanymi: <a href="https://opalehq.github.io/fret/use/torrents-usenet/">Torrenty i usenet</a></p></div>
