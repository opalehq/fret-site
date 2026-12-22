---
title: Il magazzino
description: Dove arrivano i Suoi file, come vengono archiviate le spedizioni e come ritrovarle.
order: 7
---

Il **magazzino** è due cose:

- sul Suo disco, la Sua **cartella dei download**, in cui viene consegnato ogni pacco;
- nell’interfaccia, la schermata **Magazzino**: il **registro** delle spedizioni arrivate e lo **stato** del Suo disco.

La banchina tiene ciò che si muove, il magazzino ciò che è arrivato.

## Dove vanno i file

Ogni spedizione viene consegnata nella cartella scelta nella nuova spedizione (`series/doc`, per esempio), o nella radice. Un link di cartella ricostruisce la propria struttura.

Un file in download porta l’estensione `.fret`, poi prende il suo vero nome alla consegna. Un file che esiste già **non viene mai sovrascritto**: il pacco viene invece segnato **Già in magazzino**.

## Corsie

Una **corsia** è una cartella del magazzino con un nome, come **Film** per `video/film`. Crei le Sue in **Impostazioni › Corsie**, con una o più regole:

- **Estensioni**: la fine del nome del file, come `mkv, mp4`;
- **Vettori**: da dove viene il pacco;
- **Parole nel nome**: un testo presente nel nome del file o della spedizione.

Alla partenza del suo primo pacco, una spedizione senza cartella va nella **prima** corsia con una regola corrispondente. Basta una regola, e tutta la spedizione resta insieme. Se nessuna corrisponde, va nella radice. Una cartella o una corsia scelta nella nuova spedizione ha sempre la precedenza, e nulla di già consegnato viene spostato.

## Archiviare le spedizioni

Una spedizione viene **archiviata**, cioè lascia la banchina per il registro, quando **tutti** i suoi pacchi sono consegnati:

- da sola, dopo il termine scelto in **Impostazioni › Archivia le spedizioni consegnate**: 1 giorno per impostazione predefinita, da 1 ora a 7 giorni, o **Mai**;
- subito, con **Archivia 2 spedizioni consegnate** sulla banchina, o **Archivia in magazzino** nella pagina di uno dei suoi pacchi.

Una spedizione con un reso al mittente o un pacco danneggiato resta sulla banchina, perché Lei la veda. Archiviare non cambia nulla sul disco: la spedizione cambia solo schermata.

## Il registro

Le spedizioni archiviate sono elencate dalla più recente.

- **Cerca nel registro**: una parola del nome di una spedizione, di un pacco o di un link, o un numero di pacco come `FR-0042`.
- **Tutti i vettori**: mostrare solo le spedizioni di un vettore.

Clicchi su una spedizione: compare la sua etichetta, con i suoi pacchi e la sua cartella. Può allora:

| Azione | Effetto |
| --- | --- |
| **Spacchetta di nuovo** | Rilancia lo spacchettamento dei suoi archivi, con una password se serve. |
| **Togli dal registro** | La spedizione esce dal registro; i file restano sul disco. |
| **Elimina i file** | Cancella anche i suoi file dal disco. Fret chiede conferma. |

### Ripulire il registro

Il registro conserva tutto, a meno che Lei non scelga un termine in **Impostazioni › Magazzino › Dimentica le spedizioni archiviate**: 30 giorni, 90 giorni o 1 anno. Le spedizioni più vecchie lasciano allora il registro da sole. Una spedizione con un pacco danneggiato, un pacco di nuovo in trasporto o uno spacchettamento non riuscito resta. **I Suoi file non vengono mai eliminati**, ma Fret non riconosce più i link di una spedizione dimenticata.

## Lo stato del disco

A destra della schermata, **Il tuo disco** mostra lo spazio usato e lo spazio libero, e le cartelle più pesanti del magazzino.

## Le statistiche

In alto nella schermata, **Statistiche** mostra i pacchi consegnati negli ultimi 30 giorni, nell’ultimo anno o dall’inizio, con la loro ripartizione **Per vettore** e **Per spedizioniere**. Le cifre restano quando una spedizione lascia il registro, e non escono mai dalla Sua macchina.

<div class="more"><b>Per saperne di più</b><p>La documentazione tecnica (in inglese), per i dettagli e le impostazioni avanzate: <a href="https://opalehq.github.io/fret/use/warehouse/">Il magazzino</a></p></div>
