---
title: Settings
description: Every setting of Fret in plain words. Everything applies without a restart.
order: 9
---

Open the settings with the gear, at the top right. Everything you change applies **without restarting Fret**. When a section has a save button, click it.

## Gauge

The **gauge** is the top speed of the whole dock, shared between the downloads. Pick a proposed value, **No limit**, or **other** to type your own. The downloads in progress slow down or speed up at once.

> **Good to know** To leave room on your connection, choose a gauge a little below your bandwidth. The [dock hours](/guide/dock) can also lower it at certain hours only.

## Dock doors

- **Dock doors**: how many parcels travel at the same time, from 1 to 12. Default: 3.
- **Segments per parcel**: in how many pieces a large file downloads at once, from 1 to 16. Default: 4. Some services accept fewer: Fret goes on with the connections they accept.
- **Dock open**: off, nothing leaves, and the parcels in transit go back to the dock keeping what they received.
- **Torrents carried by**: your forwarder or your torrent client, when both are connected. Each shipment can choose otherwise. See [Torrents and usenet](/guide/torrents-usenet).

## Dock hours

Weekly slots to close the dock, limit the gauge, or open the slot of the **Overnight** shipments. See [Following your parcels on the dock](/guide/dock).

## Store delivered shipments

How long a fully delivered shipment stays on the dock before moving to the [warehouse](/guide/warehouse): 1 hour, 6 hours, 1 day (default), 3 days, 7 days, or **Never**.

**Forget stored shipments**: after 30 days, 90 days, 1 year, or **Never** (default). Only the [register](/guide/warehouse) is cleaned up, your files stay.

## Aisles

Named folders whose rules sort the shipments. The order counts: the first matching aisle wins. See [The warehouse](/guide/warehouse#aisles). Then click **Save the aisles**.

## Collection and unpacking

- **Collection (Click'n'Load)**: receive the links of websites and extensions. See [Sending from the browser](/guide/browser).
- **Confirm collected shipments**: collected shipments wait for your go on the dock. On by default, and best left that way.
- **Automatic unpacking** and **Discard the boxes**: see [Unpacking](/guide/unpacking).
- **Saved passwords**: one per line, tried after the one of the shipment.

## Notifications

One message per shipment, once nothing moves in it any more, unpacking included: delivered, or how many parcels failed. A parcel you hold is not a failure: the message waits for it.

- **ntfy**: install the ntfy app on your phone, subscribe to a topic, and type the same one in **Topic**. On a public server, anyone who knows the topic reads your messages: choose a name nobody can guess.
- **Webhook**: an address that receives the result, for your own tools.
- **S.O.K Server**: its address and its **Sort key**, created in S.O.K under “Automatic sorting”. What is delivered is then filed into your library at once.

Save, then click **Send a test** to check that it arrives.

## Appearance

These choices only apply **to this browser**:

- **Theme**: **Night dock** (dark), **Day dock** (light) or **Auto** to follow your system;
- **Language**: by default, the one of your browser.

## Dock access

**Change password**: type the current one, then the new one, of at least 8 characters. Every device has to sign in again, this one included.

## API tokens

Tokens let the command line and your scripts use Fret without a browser. Give the token a name, click **Create**, then **Copy**: it is shown **only once**. **Revoke** deletes it, and the scripts that used it lose access at once.

<div class="more"><b>Go further</b><p>The technical documentation, for the details and the advanced settings: <a href="https://opalehq.github.io/fret/use/settings/">Settings</a> · <a href="https://opalehq.github.io/fret/use/notifications/">Notifications</a> · <a href="https://opalehq.github.io/fret/operate/configuration/">Configuration</a> · <a href="https://opalehq.github.io/fret/api/">API</a></p></div>
