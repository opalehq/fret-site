---
title: The warehouse
description: Where your files arrive, how shipments are stored, and how to find them again.
order: 8
---

The **warehouse** is two things:

- on your disk, your **download folder**, where every parcel is delivered;
- in the interface, the **Warehouse** screen: the **register** of the shipments that arrived and the **stock** of your disk.

The dock keeps what moves, the warehouse what has arrived.

## Where the files go

Each shipment is delivered into the folder chosen in the new shipment (`series/doc`, for instance), or at the root. A folder link rebuilds its own tree.

A file being downloaded carries the `.fret` extension, then takes its real name on delivery. A file that already exists is **never overwritten**: the parcel is marked **Already in the warehouse** instead.

## Aisles

An **aisle** is a named folder of the warehouse, such as **Films** for `video/films`. Create yours in **Settings › Aisles**, with one or more rules:

- **Extensions**: the end of the file name, such as `mkv, mp4`;
- **Carriers**: where the parcel comes from;
- **Words in the name**: a text found in the name of the file or of the shipment.

When its first parcel leaves, a shipment sent without a folder goes to the **first** aisle with a matching rule. One rule is enough, and the whole shipment stays together. Without a match, it goes to the root. A folder or an aisle chosen in the new shipment always wins, and nothing already delivered is moved.

## Storing shipments

A shipment is **stored**, it leaves the dock for the register, when **all** its parcels are delivered:

- on its own, after the delay chosen in **Settings › Store delivered shipments**: 1 day by default, from 1 hour to 7 days, or **Never**;
- at once, with **Store 2 delivered shipments** on the dock, or **Store in the warehouse** on the page of one of its parcels.

A shipment with a return to sender or a damaged parcel stays on the dock, so that you see it. Storing changes nothing on the disk: the shipment only changes screen.

## The register

Stored shipments are listed from the newest.

- **Search the register**: a word of the name of a shipment, of a parcel or of a link, or a parcel number like `FR-0042`.
- **All carriers**: show only the shipments of one carrier.

Click a shipment: its label shows, with its parcels and its folder. You can then:

| Action | Effect |
| --- | --- |
| **Unpack again** | Starts the unpacking of its archives again, with a password if needed. |
| **Remove from the register** | The shipment leaves the register; the files stay on the disk. |
| **Delete the files** | Also erases its files from the disk. Fret asks for confirmation. |

### Cleaning up the register

The register keeps everything, unless you choose a delay in **Settings › Warehouse › Forget stored shipments**: 30 days, 90 days or 1 year. Older shipments then leave the register on their own. One with a damaged parcel, a parcel carried again or a failed unpacking stays. **Your files are never deleted**, but Fret no longer recognises the links of a forgotten shipment.

## The stock of the disk

On the right of the screen, **Your disk** shows the space used and the space left, and the heaviest folders of the warehouse.

## Statistics

At the top of the screen, **Statistics** shows the parcels delivered over the last 30 days, the last year or since the beginning, with their split **By carrier** and **By forwarder**. The figures stay when a shipment leaves the register, and they never leave your machine.

<div class="more"><b>Go further</b><p>The technical documentation, for the details and the advanced settings: <a href="https://opalehq.github.io/fret/use/warehouse/">The warehouse</a></p></div>
