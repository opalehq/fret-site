---
title: Torrents et usenet
description: Magnets, fichiers .torrent et .nzb, confiés au client que vous utilisez déjà.
order: 6
---

Fret n'est ni un client torrent ni un client usenet : il **pilote celui que vous utilisez déjà**. Vous ajoutez un magnet, un `.torrent` ou un `.nzb` à côté de vos liens ; le client le télécharge, Fret le suit sur le quai, puis le range dans l'entrepôt.

| Client | Version | Ce qu'il transporte |
| --- | --- | --- |
| **qBittorrent** | 5.0 ou plus récente | Magnets et fichiers `.torrent` |
| **Transmission** | 4.0.1 ou plus récente | Magnets et fichiers `.torrent` |
| **SABnzbd** | 4.0 ou plus récente | Fichiers `.nzb` |
| **NZBGet** | 24.3 ou plus récente | Fichiers `.nzb` |

Sans client torrent, AllDebrid ou Real-Debrid peut s'occuper de vos torrents : voir la fin de cette page.

## Connecter votre client

Sur l'écran **Transporteurs**, sous **Clients**, choisissez votre programme, saisissez son **Adresse** (par exemple `http://192.168.1.10:8080`) et ses identifiants, puis cliquez sur **Connecter**. Il passe **Connecté** quand tout est bon.

- **qBittorrent** : activez son interface web, puis saisissez son identifiant et son mot de passe.
- **Transmission** : activez son accès distant, et saisissez son adresse IP plutôt qu'un nom.
- **SABnzbd** : sa clé API est dans ses réglages, section « Général ».
- **NZBGet** : son identifiant et son mot de passe sont dans ses réglages, section « Security ». Gardez son historique activé : Fret y retrouve les téléchargements terminés.

## Laisser Fret voir les fichiers

Pour ranger un téléchargement, Fret doit **voir le dossier du client**. Si ce dossier n'a pas le même chemin pour les deux, ajoutez-le sous **Correspondance des dossiers**.

> **Bon à savoir** Avec Docker, donnez à Fret et au client un dossier commun, qui contient aussi l'entrepôt. Sinon, Fret doit copier les fichiers, et un torrent partagé prend deux fois sa place. La [documentation](https://opalehq.github.io/fret/use/torrents-usenet/) donne un exemple à recopier.

## Ajouter un téléchargement

Dans **Nouvel envoi**, collez des magnets parmi vos liens, ou cliquez sur **Ajouter un .torrent ou un .nzb**. Vous pouvez aussi déposer les fichiers sur la page. Un même envoi peut tout mélanger.

Ces colis ne prennent **aucune porte de quai**, et le gabarit ne les ralentit pas : le client a ses propres limites.

Pour trier ce qui part, activez **Choisir les fichiers avant le départ**. Le torrent attend au quai : ouvrez son colis, choisissez ses fichiers, puis faites-le partir.

La page du colis montre aussi les **Fichiers**, les **Trackers** et les **Pairs** du torrent. **Bloquer au quai** et **Débloquer** le mettent en pause et le relancent dans le client.

## Ce qui arrive dans l'entrepôt

| | Un torrent | Un `.nzb` |
| --- | --- | --- |
| Quand | Ses fichiers sont complets | Le client l'a réparé et déballé |
| Dans l'entrepôt | Les mêmes fichiers, sans prendre deux fois leur place si les deux dossiers sont sur le même disque | Les fichiers, déplacés |
| Dans le client | Le torrent continue d'être partagé | Les fichiers sont partis |

**Supprimer les fichiers**, dans l'entrepôt, n'arrête pas le partage. Si le client télécharge directement dans l'entrepôt, il n'y a qu'un exemplaire : Fret vous demande avant de le supprimer avec le torrent.

## Ce que votre client contient déjà

**Voir ses téléchargements** liste tout ce que contient le client, même ce qui a été ajouté sans Fret. **Prendre en charge** fait d'un téléchargement un envoi, suivi puis rangé comme les autres.

## Les torrents par un transitaire

AllDebrid et Real-Debrid téléchargent aussi les torrents, de leur côté : chaque fichier devient ensuite un colis, transporté comme un lien. Rien n'est partagé depuis votre connexion.

**Torrents confiés à**, dans le nouvel envoi, choisit entre votre transitaire et votre client. Le choix par défaut est dans **Réglages › Portes de quai**.

> **Bon à savoir** Cette route a été testée avec une simulation des deux services, pas avec de vrais comptes. Si quelque chose ne va pas avec le vôtre, [dites-le-nous](https://github.com/opalehq/fret/issues).

<div class="more"><b>Pour aller plus loin</b><p>La documentation technique, pour les détails et les réglages avancés : <a href="https://opalehq.github.io/fret/use/torrents-usenet/">Torrents et usenet</a></p></div>
