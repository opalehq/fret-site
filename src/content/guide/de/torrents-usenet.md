---
title: Torrents und Usenet
description: Magnets, .torrent- und .nzb-Dateien, übernommen von dem Client, den Sie schon nutzen.
order: 6
---

Fret ist weder ein Torrent- noch ein Usenet-Client: Es **steuert den, den Sie schon nutzen**. Sie fügen einen Magnet-Link, eine `.torrent`- oder eine `.nzb`-Datei neben Ihren Links hinzu; der Client lädt herunter, Fret verfolgt den Download an der Rampe und lagert ihn dann im Lager ein.

| Client | Version | Was er befördert |
| --- | --- | --- |
| **qBittorrent** | 5.0 oder neuer | Magnets und `.torrent`-Dateien |
| **Transmission** | 4.0.1 oder neuer | Magnets und `.torrent`-Dateien |
| **SABnzbd** | 4.0 oder neuer | `.nzb`-Dateien |
| **NZBGet** | 24.3 oder neuer | `.nzb`-Dateien |

Ohne Torrent-Client kann sich AllDebrid oder Real-Debrid um Ihre Torrents kümmern: siehe das Ende dieser Seite.

## Ihren Client verbinden

Wählen Sie auf dem Bildschirm **Transporteure** unter **Clients** Ihr Programm, geben Sie seine **Adresse** (zum Beispiel `http://192.168.1.10:8080`) und seine Zugangsdaten ein und klicken Sie auf **Verbinden**. Stimmt alles, steht dort **Verbunden**.

- **qBittorrent**: Schalten Sie die Weboberfläche ein und geben Sie Benutzernamen und Passwort ein.
- **Transmission**: Schalten Sie den Fernzugriff ein und geben Sie die IP-Adresse statt eines Namens ein.
- **SABnzbd**: Der API-Schlüssel steht in den Einstellungen des Programms unter „Allgemein“.
- **NZBGet**: Benutzername und Passwort stehen in den Einstellungen des Programms unter „Security“. Lassen Sie den Verlauf eingeschaltet: Fret findet dort die fertigen Downloads.

## Fret die Dateien sehen lassen

Um einen Download einzulagern, muss Fret **den Ordner des Clients sehen**. Hat er nicht für beide denselben Pfad, fügen Sie ihn unter **Ordnerzuordnung** hinzu.

> **Gut zu wissen** Geben Sie mit Docker Fret und dem Client einen gemeinsamen Ordner, in dem auch das Lager liegt. Sonst muss Fret die Dateien kopieren, und ein geteilter Torrent belegt doppelt Platz. Die [Dokumentation](https://opalehq.github.io/fret/use/torrents-usenet/) enthält ein Beispiel zum Übernehmen.

## Einen Download hinzufügen

Fügen Sie unter **Neue Sendung** Magnets zwischen Ihren Links ein, oder klicken Sie auf **.torrent oder .nzb hinzufügen**. Sie können die Dateien auch auf die Seite ziehen. Eine Sendung darf alles mischen.

Diese Pakete belegen **kein Rampentor**, und das Lademaß bremst sie nicht: Der Client hat seine eigenen Grenzen.

Um auszuwählen, was abfährt, schalten Sie **Dateien vor der Abfahrt auswählen** ein. Der Torrent wartet an der Rampe: Öffnen Sie sein Paket, wählen Sie die Dateien und schicken Sie es ab.

Die Seite des Pakets zeigt auch **Dateien**, **Tracker** und **Peers** des Torrents. **An der Rampe zurückhalten** und **Freigeben** halten ihn im Client an und setzen ihn fort.

## Was im Lager ankommt

| | Ein Torrent | Eine `.nzb` |
| --- | --- | --- |
| Wann | Seine Dateien sind vollständig | Der Client hat sie repariert und entpackt |
| Im Lager | Dieselben Dateien, ohne doppelt Platz zu belegen, wenn beide Ordner auf derselben Festplatte liegen | Die Dateien, verschoben |
| Im Client | Der Torrent wird weiter geteilt | Die Dateien sind weg |

**Dateien löschen** im Lager beendet das Teilen nicht. Lädt der Client direkt ins Lager, gibt es nur ein Exemplar: Fret fragt Sie, bevor es zusammen mit dem Torrent gelöscht wird.

## Was Ihr Client schon enthält

**Downloads ansehen** listet alles auf, was der Client enthält, auch was ohne Fret hinzugefügt wurde. **Übernehmen** macht aus einem Download eine Sendung, die wie die anderen verfolgt und eingelagert wird.

## Torrents über einen Spediteur

AllDebrid und Real-Debrid laden auch Torrents herunter, auf ihrer Seite: Jede Datei wird dann zu einem Paket und wie ein Link befördert. Von Ihrem Anschluss wird nichts geteilt.

**Torrents übernimmt** in der neuen Sendung wählt zwischen Ihrem Spediteur und Ihrem Client. Die Standardauswahl steht unter **Einstellungen › Rampentore**.

> **Gut zu wissen** Diese Route wurde mit einer Simulation beider Dienste getestet, nicht mit echten Konten. Wenn bei Ihnen etwas nicht klappt, [sagen Sie es uns](https://github.com/opalehq/fret/issues).

<div class="more"><b>Mehr erfahren</b><p>Die technische Dokumentation (auf Englisch), für Details und erweiterte Einstellungen: <a href="https://opalehq.github.io/fret/use/torrents-usenet/">Torrents und Usenet</a></p></div>
