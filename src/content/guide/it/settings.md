---
title: Impostazioni
description: Tutte le impostazioni di Fret in parole semplici. Tutto si applica senza riavvio.
order: 9
---

Apra le impostazioni con l’ingranaggio, in alto a destra. Tutto ciò che cambia si applica **senza riavviare Fret**. Se una sezione ha un pulsante per salvare, clicchi su di esso.

## Sagoma

La **sagoma** è la velocità massima di tutta la banchina, divisa tra i download. Scelga un valore proposto, **Nessun limite**, o **altro** per scrivere il Suo. I download in corso rallentano o accelerano subito.

> **Buono a sapersi** Per lasciare spazio sulla Sua connessione, scelga una sagoma un po’ sotto la Sua banda. Gli [orari della banchina](/it/guide/dock) possono anche abbassarla solo in certe ore.

## Porte della banchina

- **Porte della banchina**: quanti pacchi viaggiano allo stesso tempo, da 1 a 12. Predefinito: 3.
- **Segmenti per pacco**: in quanti pezzi un file grande viene scaricato insieme, da 1 a 16. Predefinito: 4. Alcuni servizi ne accettano meno: Fret continua con le connessioni che accettano.
- **Banchina aperta**: disattivata, non parte nulla, e i pacchi in transito tornano in banchina conservando ciò che hanno ricevuto.
- **Torrent affidati al**: il Suo spedizioniere o il Suo client torrent, quando sono collegati entrambi. Ogni spedizione può scegliere diversamente. Vedi [Torrent e usenet](/it/guide/torrents-usenet).

## Orari della banchina

Fasce settimanali per chiudere la banchina, ridurre la sagoma o aprire la fascia delle spedizioni **Notturno**. Vedi [Seguire i pacchi in banchina](/it/guide/dock).

## Archivia le spedizioni consegnate

Quanto tempo una spedizione completamente consegnata resta in banchina prima di passare al [magazzino](/it/guide/warehouse): 1 ora, 6 ore, 1 giorno (predefinito), 3 giorni, 7 giorni, o **Mai**.

**Dimentica le spedizioni archiviate**: dopo 30 giorni, 90 giorni, 1 anno, o **Mai** (predefinito). Si ripulisce solo il [registro](/it/guide/warehouse), i Suoi file restano.

## Corsie

Cartelle con un nome le cui regole smistano le spedizioni. L’ordine conta: vince la prima corsia che corrisponde. Vedi [Il magazzino](/it/guide/warehouse#corsie). Poi clicchi su **Salva le corsie**.

## Ritiro e spacchettamento

- **Ritiro (Click'n'Load)**: ricevere i link dei siti web e delle estensioni. Vedi [Inviare dal browser](/it/guide/browser).
- **Conferma le spedizioni ritirate**: le spedizioni ritirate aspettano il Suo via libera in banchina. Attivo per impostazione predefinita, ed è meglio lasciarlo così.
- **Spacchettamento automatico** e **Butta le scatole**: vedi [Spacchettamento](/it/guide/unpacking).
- **Password salvate**: una per riga, provate dopo quella della spedizione.

## Notifiche

Un messaggio per spedizione, quando non vi si muove più nulla, spacchettamento compreso: consegnata, o quanti pacchi non sono riusciti. Un pacco che Lei trattiene non è un errore: il messaggio lo aspetta.

- **ntfy**: installi l’app ntfy sul telefono, si iscriva a un argomento e scriva lo stesso in **Argomento**. Su un server pubblico, chi conosce l’argomento legge i Suoi messaggi: scelga un nome impossibile da indovinare.
- **Webhook**: un indirizzo che riceve il risultato, per i Suoi strumenti.
- **S.O.K Server**: il suo indirizzo e la sua **Chiave di ordinamento**, creata in S.O.K in “Ordinamento automatico”. Ciò che viene consegnato è così ordinato subito nella Sua libreria.

Salvi, poi clicchi su **Invia una prova** per verificare che arrivi.

## Aspetto

Queste scelte valgono solo **per questo browser**:

- **Tema**: **Banchina di notte** (scuro), **Banchina di giorno** (chiaro) o **Auto** per seguire il Suo sistema;
- **Lingua**: per impostazione predefinita, quella del Suo browser.

## Accesso alla banchina

**Cambia password**: scriva quella attuale, poi la nuova, di almeno 8 caratteri. Ogni dispositivo deve accedere di nuovo, compreso questo.

## Token API

I token permettono alla riga di comando e ai Suoi script di usare Fret senza browser. Dia un nome al token, clicchi su **Crea**, poi su **Copia**: viene mostrato **una sola volta**. **Revoca** lo elimina, e gli script che lo usavano perdono subito l’accesso.

<div class="more"><b>Per saperne di più</b><p>La documentazione tecnica (in inglese), per i dettagli e le impostazioni avanzate: <a href="https://opalehq.github.io/fret/use/settings/">Impostazioni</a> · <a href="https://opalehq.github.io/fret/use/notifications/">Notifiche</a> · <a href="https://opalehq.github.io/fret/operate/configuration/">Configurazione</a> · <a href="https://opalehq.github.io/fret/api/">API</a></p></div>
