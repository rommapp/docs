---
title: Collections
description: Hand-curated ROM collections
---

# Collections

A **collection** is a named group of ROMs you curate by hand. Add or remove games one at a time, and the list matches exactly what you pick.

This page covers **standard** collections. For the other two, see [Smart Collections](smart-collections.md) and [Virtual Collections](virtual-collections.md).

## Visibility

- **Private**: only you see it
- **Public**: any signed-in user on this instance can see it

Public collections are read-only to non-owners (browse/play/download, no edits).

## Use it for

Collections are for hand-picked lists and curated playthroughs, such as "RomM Staff Picks", "Games I Want to Stream", "Favourites for My Kid", or "Halloween Games".

Don't use a standard collection for things that have better solutions:

- **Genre-based groupings**: use [Virtual Collections](virtual-collections.md), which populate automatically.
- **"Backlogged games"**: use the Personal → Status flag, which you can filter on without a collection.

## Collection size

Each collection shows the total size of its games on its card, wherever the card appears, and at the top of its own page. In the Collections page's list view, you can also sort by size. Smart and virtual collections show their size too. The total only counts games you can see.

To fill a memory card, check how much space the collection leaves, then use the gallery's [rating](smart-collections.md#rating) and [file size](smart-collections.md#file-size) filters to find games that still fit.

## Permissions

| Action                                   | Scope required      |
| ---------------------------------------- | ------------------- |
| See public collections                   | `collections.read`  |
| Create own private collection            | `collections.read`  |
| Edit own collection                      | `collections.write` |
| Make a collection public                 | `collections.write` |
| See all users' collections (admin panel) | Admin               |
