---
title: Das Lager
description: Wo Ihre Dateien ankommen, wie Sendungen eingelagert werden und wie Sie sie wiederfinden.
order: 8
---

Das **Lager** ist zweierlei:

- auf Ihrer Festplatte Ihr **Download-Ordner**, in den jedes Paket zugestellt wird;
- in der Oberfläche der Bildschirm **Lager**: das **Register** der angekommenen Sendungen und der **Bestand** Ihrer Festplatte.

Die Rampe behält, was sich bewegt, das Lager, was angekommen ist.

## Wohin die Dateien gehen

Jede Sendung wird in den Ordner zugestellt, der in der neuen Sendung gewählt wurde (zum Beispiel `series/doc`), oder ins Stammverzeichnis. Ein Ordnerlink baut seine eigene Struktur nach.

Eine Datei, die gerade heruntergeladen wird, trägt die Endung `.fret` und bekommt bei der Zustellung ihren echten Namen. Eine bereits vorhandene Datei wird **nie überschrieben**: Das Paket wird stattdessen als **Schon im Lager** markiert.

## Gänge

Ein **Gang** ist ein benannter Ordner des Lagers, etwa **Filme** für `video/filme`. Legen Sie Ihre Gänge unter **Einstellungen › Gänge** an, mit einer oder mehreren Regeln:

- **Endungen**: das Ende des Dateinamens, etwa `mkv, mp4`;
- **Transporteure**: woher das Paket kommt;
- **Wörter im Namen**: ein Text im Namen der Datei oder der Sendung.

Wenn ihr erstes Paket abfährt, kommt eine Sendung ohne Ordner in den **ersten** Gang mit passender Regel. Eine Regel genügt, und die ganze Sendung bleibt zusammen. Passt keine, kommt sie ins Stammverzeichnis. Ein in der neuen Sendung gewählter Ordner oder Gang hat immer Vorrang, und bereits Zugestelltes wird nicht verschoben.

## Sendungen einlagern

Eine Sendung wird **eingelagert**, das heißt, sie verlässt die Rampe und geht ins Register, wenn **alle** ihre Pakete zugestellt sind:

- von selbst, nach der Frist, die unter **Einstellungen › Zugestellte Sendungen einlagern** gewählt ist: standardmäßig 1 Tag, von 1 Stunde bis 7 Tage, oder **Nie**;
- sofort, mit **2 zugestellte Sendungen einlagern** an der Rampe, oder **Ins Lager bringen** auf der Seite eines ihrer Pakete.

Eine Sendung mit einer Rücksendung oder einem beschädigten Paket bleibt an der Rampe, damit Sie sie sehen. Das Einlagern ändert nichts auf der Festplatte: Die Sendung wechselt nur den Bildschirm.

## Das Register

Die eingelagerten Sendungen sind von der neuesten an aufgelistet.

- **Im Register suchen**: ein Wort aus dem Namen einer Sendung, eines Pakets oder eines Links, oder eine Paketnummer wie `FR-0042`.
- **Alle Transporteure**: nur die Sendungen eines Transporteurs anzeigen.

Klicken Sie auf eine Sendung: Ihr Etikett erscheint, mit ihren Paketen und ihrem Ordner. Sie können dann:

| Aktion | Wirkung |
| --- | --- |
| **Erneut auspacken** | Startet das Auspacken ihrer Archive neu, bei Bedarf mit einem Passwort. |
| **Aus dem Register nehmen** | Die Sendung verlässt das Register; die Dateien bleiben auf der Festplatte. |
| **Dateien löschen** | Löscht auch ihre Dateien von der Festplatte. Fret fragt nach einer Bestätigung. |

### Das Register aufräumen

Das Register behält alles, es sei denn, Sie wählen unter **Einstellungen › Lager › Eingelagerte Sendungen vergessen** eine Frist: 30 Tage, 90 Tage oder 1 Jahr. Ältere Sendungen verlassen das Register dann von selbst. Eine Sendung mit einem beschädigten oder erneut transportierten Paket oder mit fehlgeschlagenem Auspacken bleibt. **Ihre Dateien werden nie gelöscht**, aber Fret erkennt die Links einer vergessenen Sendung nicht mehr.

## Der Bestand der Festplatte

Rechts auf dem Bildschirm zeigt **Dein Laufwerk** den belegten und den freien Platz sowie die größten Ordner des Lagers.

## Die Statistik

Oben auf dem Bildschirm zeigt **Statistik** die zugestellten Pakete der letzten 30 Tage, des letzten Jahres oder seit Beginn, aufgeteilt **Nach Transporteur** und **Nach Spediteur**. Die Zahlen bleiben, wenn eine Sendung das Register verlässt, und sie verlassen nie Ihren Rechner.

<div class="more"><b>Mehr erfahren</b><p>Die technische Dokumentation (auf Englisch), für Details und erweiterte Einstellungen: <a href="https://opalehq.github.io/fret/use/warehouse/">Das Lager</a></p></div>
