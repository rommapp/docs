---
title: Parchment
description: Play interactive fiction in the browser
---

# Parchment

[Parchment](https://github.com/curiousdannii/parchment) is an open-source player for interactive fiction (text adventures), and its web build ships with the full container image. It plays games on these platforms:

| Platform    | Story files                                      |
| ----------- | ------------------------------------------------ |
| `z-machine` | `.z1` to `.z8`, `.zlb`, `.zblorb`                |
| `glulx`     | `.ulx`, `.glb`, `.gblorb`                        |
| `hugo`      | `.hex`                                           |
| `tads`      | `.gam`, `.t3`                                    |

Generic Blorb files (`.blb` and `.blorb`) work too when they contain a Z-machine or Glulx story. Many only hold the pictures and sounds of the story file beside them.

The game itself is played by typing, so you need a physical or on-screen keyboard.

## Supported layouts

```text
roms/z-machine/
├─ 905.z5
├─ Zork I/
│  ├─ zork1.z3
│  └─ manual.pdf
├─ curses.zip
└─ trinity.7z   ← not playable in the browser
```

A story can be a single file, a file at the top of the game's folder, or inside a `.zip`. Other archive formats can be downloaded but don't offer browser play. A `.zip` is only opened when you launch it, so browser play is offered even if there's no story inside, and the player then tells you it found none. Stories over 256 MB inside a `.zip` are skipped.

The API exposes whether a story file was found as `has_if_story` on every ROM, which is `false` for a `.zip`.

## Saves

Save with the game's own command, usually `save`, and load with `restore`. Each file you name syncs with the server as its own save through [device sync](../saves-and-states.md), so it's there when you launch the game in another browser. Saves are kept per user, so two RomM accounts on the same browser don't share them. Transcripts stay in the browser, and Parchment has no save states.

A name with a dot in it, such as `Chapter 1.5`, is saved without the usual `.glksave` extension. It syncs like any other save, but Parchment only lists it among all files when you restore.

To remove a save, delete it from the game's saves in RomM. It's then dropped from each browser the next time the game launches there.

## Disabling it

Set `DISABLE_PARCHMENT=true` to turn Parchment off for everyone, which keeps the games in your library and downloadable but without browser play.

The slim image doesn't bundle the player, so these games need the full image (see [Image Variants](../../install/image-variants.md)).

For titles, descriptions and covers, enable the [IFDB](../../getting-started/metadata-providers.md#ifdb) metadata provider. For more troubleshooting, see [In-Browser Play Troubleshooting](../../troubleshooting/in-browser-play.md).
