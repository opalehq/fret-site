---
title: Einstellungen
description: Alle Einstellungen von Fret in einfachen Worten. Alles gilt ohne Neustart.
order: 9
---

Öffnen Sie die Einstellungen mit dem Zahnrad oben rechts. Alles, was Sie ändern, gilt, **ohne Fret neu zu starten**. Hat ein Abschnitt eine Schaltfläche zum Speichern, klicken Sie darauf.

## Lademaß

Das **Lademaß** ist das Höchsttempo der ganzen Rampe, aufgeteilt auf die Downloads. Wählen Sie einen vorgeschlagenen Wert, **Ohne Grenze**, oder **anderes**, um Ihren eigenen einzugeben. Die laufenden Downloads werden sofort langsamer oder schneller.

> **Gut zu wissen** Um auf Ihrer Leitung Platz zu lassen, wählen Sie ein Lademaß etwas unter Ihrer Bandbreite. Die [Rampenzeiten](/de/guide/dock) können es auch nur zu bestimmten Stunden senken.

## Rampentore

- **Rampentore**: wie viele Pakete gleichzeitig reisen, von 1 bis 12. Standard: 3.
- **Segmente pro Paket**: in wie vielen Stücken eine große Datei gleichzeitig herunterlädt, von 1 bis 16. Standard: 4. Manche Dienste nehmen weniger an: Fret macht mit den Verbindungen weiter, die sie zulassen.
- **Rampe offen**: aus, fährt nichts ab, und die Pakete unterwegs gehen zurück an die Rampe und behalten, was sie empfangen haben.
- **Torrents übernimmt**: Ihr Spediteur oder Ihr Torrent-Client, wenn beide verbunden sind. Jede Sendung kann anders wählen. Siehe [Torrents und Usenet](/de/guide/torrents-usenet).

## Rampenzeiten

Wöchentliche Zeitfenster, um die Rampe zu schließen, das Lademaß zu begrenzen oder das Fenster der Sendungen **Über Nacht** zu öffnen. Siehe [Ihre Pakete an der Rampe verfolgen](/de/guide/dock).

## Zugestellte Sendungen einlagern

Wie lange eine vollständig zugestellte Sendung an der Rampe bleibt, bevor sie ins [Lager](/de/guide/warehouse) wandert: 1 Stunde, 6 Stunden, 1 Tag (Standard), 3 Tage, 7 Tage, oder **Nie**.

**Eingelagerte Sendungen vergessen**: nach 30 Tagen, 90 Tagen, 1 Jahr, oder **Nie** (Standard). Nur das [Register](/de/guide/warehouse) wird aufgeräumt, Ihre Dateien bleiben.

## Gänge

Benannte Ordner, deren Regeln die Sendungen einsortieren. Die Reihenfolge zählt: Der erste passende Gang gewinnt. Siehe [Das Lager](/de/guide/warehouse#gänge). Klicken Sie danach auf **Gänge speichern**.

## Abholung und Auspacken

- **Abholung (Click'n'Load)**: die Links von Websites und Erweiterungen empfangen. Siehe [Aus dem Browser senden](/de/guide/browser).
- **Abgeholte Sendungen bestätigen**: Abgeholte Sendungen warten an der Rampe auf Ihr Okay. Standardmäßig an, und am besten bleibt es so.
- **Automatisch auspacken** und **Kartons entsorgen**: siehe [Auspacken](/de/guide/unpacking).
- **Gespeicherte Passwörter**: eines pro Zeile, probiert nach dem der Sendung.

## Benachrichtigungen

Eine Nachricht pro Sendung, sobald sich darin nichts mehr bewegt, Auspacken inbegriffen: zugestellt, oder wie viele Pakete fehlgeschlagen sind. Ein Paket, das Sie zurückhalten, ist kein Fehler: Die Nachricht wartet darauf.

- **ntfy**: Installieren Sie die ntfy-App auf Ihrem Smartphone, abonnieren Sie ein Thema und geben Sie dasselbe unter **Thema** ein. Auf einem öffentlichen Server liest jeder mit, der das Thema kennt: Wählen Sie einen Namen, den niemand errät.
- **Webhook**: eine Adresse, die das Ergebnis erhält, für Ihre eigenen Werkzeuge.
- **S.O.K Server**: seine Adresse und sein **Sortierschlüssel**, den Sie in S.O.K unter „Automatische Sortierung“ erstellen. Was zugestellt wird, landet dann sofort in Ihrer Mediathek.

Speichern Sie, dann klicken Sie auf **Test senden**, um zu prüfen, ob sie ankommt.

## Darstellung

Diese Einstellungen gelten nur **für diesen Browser**:

- **Design**: **Nachtrampe** (dunkel), **Tagrampe** (hell) oder **Auto**, um Ihrem System zu folgen;
- **Sprache**: standardmäßig die Ihres Browsers.

## Zugang zur Rampe

**Passwort ändern**: Geben Sie das aktuelle ein, dann das neue, mit mindestens 8 Zeichen. Jedes Gerät muss sich danach neu anmelden, auch dieses.

## API-Tokens

Mit Tokens können die Kommandozeile und Ihre Skripte Fret ohne Browser nutzen. Geben Sie dem Token einen Namen, klicken Sie auf **Erstellen** und dann auf **Kopieren**: Er wird **nur einmal** angezeigt. **Widerrufen** löscht ihn, und die Skripte, die ihn nutzten, verlieren sofort den Zugang.

<div class="more"><b>Mehr erfahren</b><p>Die technische Dokumentation (auf Englisch), für Details und erweiterte Einstellungen: <a href="https://opalehq.github.io/fret/use/settings/">Einstellungen</a> · <a href="https://opalehq.github.io/fret/use/notifications/">Benachrichtigungen</a> · <a href="https://opalehq.github.io/fret/operate/configuration/">Konfiguration</a> · <a href="https://opalehq.github.io/fret/api/">API</a></p></div>
