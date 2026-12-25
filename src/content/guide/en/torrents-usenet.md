---
title: Torrents and usenet
description: Magnets, .torrent and .nzb files, carried by the client you already use.
order: 6
---

Fret is neither a torrent client nor a usenet client: it **drives the one you already use**. You add a magnet, a `.torrent` or a `.nzb` next to your links; the client downloads it, Fret follows it on the dock, then stores it in the warehouse.

| Client | Version | What it carries |
| --- | --- | --- |
| **qBittorrent** | 5.0 or later | Magnets and `.torrent` files |
| **Transmission** | 4.0.1 or later | Magnets and `.torrent` files |
| **SABnzbd** | 4.0 or later | `.nzb` files |
| **NZBGet** | 24.3 or later | `.nzb` files |

Without a torrent client, AllDebrid or Real-Debrid can take care of your torrents: see the end of this page.

## Connect your client

On the **Carriers** screen, under **Clients**, choose your program, enter its **Address** (for instance `http://192.168.1.10:8080`) and its credentials, then click **Connect**. It turns **Connected** when everything is right.

- **qBittorrent**: turn on its web interface, then enter its user name and password.
- **Transmission**: turn on its remote access, and enter its IP address rather than a name.
- **SABnzbd**: its API key is in its settings, under “General”.
- **NZBGet**: its user name and password are in its settings, under “Security”. Keep its history on: Fret finds the finished downloads there.

## Let Fret see the files

To store a download, Fret must **see the folder of the client**. If it does not have the same path for both, add it under **Matching folders**.

> **Good to know** With Docker, give Fret and the client one common folder, which also holds the warehouse. Otherwise Fret has to copy the files, and a shared torrent takes its space twice. The [documentation](https://opalehq.github.io/fret/use/torrents-usenet/) gives an example to copy.

## Add a download

In **New shipment**, paste magnets among your links, or click **Add a .torrent or .nzb**. You can also drop the files on the page. One shipment can mix everything.

These parcels take **no dock door**, and the gauge does not slow them down: the client has its own limits.

To pick what leaves, turn on **Choose the files before departure**. The torrent waits at the dock: open its parcel, choose its files, then send it off.

The page of the parcel also shows the **Files**, the **Trackers** and the **Peers** of the torrent. **Hold at the dock** and **Release** pause and resume it in the client.

## What arrives in the warehouse

| | A torrent | A `.nzb` |
| --- | --- | --- |
| When | Its files are complete | The client has repaired and unpacked it |
| In the warehouse | The same files, without taking their space twice when both folders are on the same disk | The files, moved |
| In the client | The torrent goes on sharing | The files have left |

**Delete the files**, in the warehouse, does not stop the sharing. If the client downloads straight into the warehouse, there is only one copy: Fret asks you before deleting it with the torrent.

## What your client already holds

**See its downloads** lists everything the client holds, even what was added without Fret. **Take charge** turns a download into a shipment, followed then stored like the others.

## Torrents through a forwarder

AllDebrid and Real-Debrid also download torrents, on their side: each file then becomes a parcel, carried like a link. Nothing is shared from your connection.

**Torrents carried by**, in the new shipment, chooses between your forwarder and your client. The default choice is in **Settings › Dock doors**.

> **Good to know** This route was tested with a simulation of both services, not with real accounts. If something goes wrong with yours, please [tell us](https://github.com/opalehq/fret/issues).

<div class="more"><b>Go further</b><p>The technical documentation, for the details and the advanced settings: <a href="https://opalehq.github.io/fret/use/torrents-usenet/">Torrents and usenet</a></p></div>
