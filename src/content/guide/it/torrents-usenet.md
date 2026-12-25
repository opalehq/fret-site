---
title: Torrent e usenet
description: Magnet, file .torrent e .nzb, affidati al client che usa già.
order: 6
---

Fret non è né un client torrent né un client usenet: **guida quello che usa già**. Aggiunga un magnet, un `.torrent` o un `.nzb` accanto ai Suoi link; il client lo scarica, Fret lo segue in banchina, poi lo ripone in magazzino.

| Client | Versione | Che cosa trasporta |
| --- | --- | --- |
| **qBittorrent** | 5.0 o successiva | Magnet e file `.torrent` |
| **Transmission** | 4.0.1 o successiva | Magnet e file `.torrent` |
| **SABnzbd** | 4.0 o successiva | File `.nzb` |
| **NZBGet** | 24.3 o successiva | File `.nzb` |

Senza un client torrent, AllDebrid o Real-Debrid può occuparsi dei Suoi torrent: veda la fine di questa pagina.

## Collegare il Suo client

Nella schermata **Vettori**, sotto **Client**, scelga il Suo programma, inserisca il suo **Indirizzo** (per esempio `http://192.168.1.10:8080`) e le sue credenziali, poi faccia clic su **Collega**. Diventa **Collegato** quando tutto è a posto.

- **qBittorrent**: attivi la sua interfaccia web, poi inserisca nome utente e password.
- **Transmission**: attivi il suo accesso remoto, e inserisca il suo indirizzo IP invece di un nome.
- **SABnzbd**: la sua chiave API è nelle sue impostazioni, sotto «Generale».
- **NZBGet**: nome utente e password sono nelle sue impostazioni, sotto «Security». Lasci attiva la sua cronologia: è lì che Fret trova i download terminati.

## Lasciare che Fret veda i file

Per riporre un download, Fret deve **vedere la cartella del client**. Se non ha lo stesso percorso per entrambi, la aggiunga sotto **Corrispondenza delle cartelle**.

> **Buono a sapersi** Con Docker, dia a Fret e al client una cartella comune, che contenga anche il magazzino. Altrimenti Fret deve copiare i file, e un torrent condiviso occupa il doppio dello spazio. La [documentazione](https://opalehq.github.io/fret/use/torrents-usenet/) dà un esempio da copiare.

## Aggiungere un download

In **Nuova spedizione**, incolli dei magnet tra i Suoi link, o faccia clic su **Aggiungi un .torrent o un .nzb**. Può anche trascinare i file sulla pagina. Una stessa spedizione può mescolare tutto.

Questi pacchi non occupano **nessuna porta della banchina**, e la sagoma non li rallenta: il client ha i propri limiti.

Per scegliere che cosa parte, attivi **Scegli i file prima della partenza**. Il torrent aspetta in banchina: apra il suo pacco, scelga i file, poi lo faccia partire.

La pagina del pacco mostra anche **File**, **Tracker** e **Peer** del torrent. **Trattieni in banchina** e **Sblocca** lo mettono in pausa e lo fanno riprendere nel client.

## Che cosa arriva in magazzino

| | Un torrent | Un `.nzb` |
| --- | --- | --- |
| Quando | I suoi file sono completi | Il client lo ha riparato e spacchettato |
| In magazzino | Gli stessi file, senza occupare il doppio dello spazio se le due cartelle sono sullo stesso disco | I file, spostati |
| Nel client | Il torrent continua a essere condiviso | I file non ci sono più |

**Elimina i file**, in magazzino, non ferma la condivisione. Se il client scarica direttamente in magazzino, c’è una sola copia: Fret Le chiede conferma prima di eliminarla insieme al torrent.

## Che cosa contiene già il Suo client

**Vedi i suoi download** elenca tutto ciò che contiene il client, anche ciò che è stato aggiunto senza Fret. **Prendi in carico** trasforma un download in una spedizione, seguita e poi riposta come le altre.

## I torrent tramite uno spedizioniere

Anche AllDebrid e Real-Debrid scaricano i torrent, dalla loro parte: ogni file diventa poi un pacco, trasportato come un link. Nulla viene condiviso dalla Sua connessione.

**Torrent affidati a**, nella nuova spedizione, sceglie tra il Suo spedizioniere e il Suo client. La scelta predefinita è in **Impostazioni › Porte della banchina**.

> **Buono a sapersi** Questo percorso è stato provato con una simulazione dei due servizi, non con account reali. Se qualcosa non va con il Suo, [ce lo dica](https://github.com/opalehq/fret/issues).

<div class="more"><b>Per saperne di più</b><p>La documentazione tecnica (in inglese), per i dettagli e le impostazioni avanzate: <a href="https://opalehq.github.io/fret/use/torrents-usenet/">Torrent e usenet</a></p></div>
