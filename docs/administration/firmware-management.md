---
title: Firmware Management
description: Upload, associate, and serve BIOS/firmware files for emulation.
---

# Firmware Management

Many emulated platforms require BIOS or firmware to boot, or to reach a certain level of stability. RomM tracks firmware files per platform, stores them on disk, and serves them to in-browser players (EmulatorJS/Ruffle) and companion apps that request them.

Firmware is **not** ROM. Keep the two separate:

- `/romm/library/roms/`: game ROMs, homebrew, demos, etc.
- `/romm/library/bios/`: system firmware

<!-- prettier-ignore -->
!!! important "Legality varies by jurisdiction"
    RomM does not ship games or firmware, and the team cannot help you obtain BIOS files. Always check your local laws and the emulator's documentation for guidance on what you can legally use. See the [Legal Disclaimer](../about/legal.md).

## Ingesting firmware

1. Put the file in the right `bios/` folder (see [Folder Structure](../getting-started/folder-structure.md))
2. Run a scan, and firmware is picked up alongside ROMs
3. The platform's firmware is then listed on that platform's page, and offered to the in-browser player

Where `bios/` lives is up to you. The default is `bios/{platform}` at the library root, and you can move it with the [`filesystem.structure.firmware`](../reference/configuration-file.md#filesystemstructure) template.

## Verification

Each firmware file is checked against a list of known BIOS dumps and marked verified when it matches. A file with the name and platform the list expects is compared by hash, and any other file is looked up by its size with its MD5 or SHA-1, so a correct dump still verifies after a rename or from a sibling platform's folder (`gb_bios.bin` in `bios/gbc/`, say). An archive such as `neogeo.zip` is checked as a whole, not file by file.

## Missing firmware

Delete a file from `bios/` and the next scan flags it missing instead of dropping it from the database. Put the file back and the next scan clears the flag. If you're never replacing it, the **Cleanup missing firmware** task deletes every flagged row in one go (see [Scheduled Tasks](scheduled-tasks.md#triggering-a-task-manually)).

## Platform-specific firmware

Every emulator has its own requirements: which files it needs, specific hashes, naming conventions. The [Supported Platforms](../platforms/supported-platforms.md) table flags which platforms need firmware for EmulatorJS playback.

Common examples:

| Platform          | Typical firmware file                             | Where to put it |
| ----------------- | ------------------------------------------------- | --------------- |
| PlayStation (PSX) | `scph1001.bin`, `scph5501.bin`, `scph5502.bin`    | `bios/ps/`      |
| Game Boy Advance  | `gba_bios.bin`                                    | `bios/gba/`     |
| Sega CD           | `bios_CD_U.bin`, `bios_CD_E.bin`, `bios_CD_J.bin` | `bios/segacd/`  |
| Saturn            | `saturn_bios.bin`, `mpr-17933.bin`                | `bios/saturn/`  |
| Nintendo DS       | `firmware.bin`, `bios9.bin`, `bios7.bin`          | `bios/nds/`     |

File naming matters because emulators look for specific filenames. Double-check against the emulator core's documentation if something won't boot.

## Integration with companion apps

Handheld syncers (Grout, Argosy, DeckRommSync) can pull firmware alongside ROMs. They use the same Client API Token auth as for ROMs, so scope the token to include `firmware.read`.

## Backups

Firmware files are user-owned data, so back them up! If you're backing up the `/romm/library` volume, firmware is already covered (see [Backup & Restore](../install/backup-and-restore.md)).
