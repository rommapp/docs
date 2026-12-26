---
title: ROM Patcher
description: Apply IPS, UPS, BPS, PPF, and other patch formats on the server
---

# ROM Patcher

The **ROM Patcher** applies a patch file (translation, hack, rebalance, no-intro fix) to a ROM on the server, so you don't need a CLI or other local tools, and you don't upload half-patched files by hand. It's a **Patcher tab** on the game's detail page, powered by patcherjs.

<!-- prettier-ignore -->
!!! note "Server-side patching (5.0+)"
    Earlier versions patched in the browser. As of 5.0, patching runs entirely on the server: you pick a base ROM and a patch from your library, RomM applies it server-side, and streams the result back. This removes the browser-memory ceiling that used to break large ISOs.

## How it works

1. Open a game and switch to the **Patcher** tab.
2. **Choose ROM**: pick the base game file. If the ROM has a single game file, it's selected for you. For a [compressed ROM](#compressed-roms) holding several files, also pick the one to patch.
3. **Choose patch**: pick the patch file. The patch has to be in your library, so either select an existing one (search the library, or pick from files already attached to the ROM) or **drag & drop / browse** to add a patch file first. A file with a [supported extension](#supported-patch-formats) gets the `patch` category in any folder, including `translations/` and `hacks/`.
4. Optionally set an **Output filename**. If left blank, it defaults to `<rom> (patched-<patch>)` with the ROM's original extension, or `.zip` for a [compressed ROM](#compressed-roms).
5. Pick what to do with the result (see [Output options](#output-options)) and hit **Apply**.

The patch's source checksum is validated against the ROM. If it doesn't match, RomM still returns a file but warns you that the patched output may be incorrect.

## Output options

Choose one or both:

- **Download patched ROM**: streams the patched file to your browser. Available to anyone who can view the ROM.
- **Upload to RomM**: saves the patched ROM back into the library. You pick a target **platform**, RomM stores the file in that platform's folder, and a scan starts automatically to pick it up as a new entry.

Metadata isn't inherited, so an uploaded patched ROM is unmatched until that scan matches it.

Uploading requires write access, and users without it only see the download option.

## Supported patch formats

| Extension | Purpose                                                  |
| --------- | -------------------------------------------------------- |
| `.ips`    | International Patching System. Oldest + most common.     |
| `.ups`    | Universal Patching System. Successor to IPS.             |
| `.bps`    | Binary Patch System. Modern, preferred for ROM hacks.    |
| `.ppf`    | PlayStation Patch Format. For PSX/Saturn/Dreamcast ISOs. |
| `.rup`    | Retroarch Universal Patch.                               |
| `.aps`    | GBA-focused patch format.                                |
| `.bdf`    | Binary diff format.                                      |
| `.pmsr`   | Paper Mario Star Rod.                                    |
| `.vcdiff` | Generic binary diff (xdelta).                            |

If your patch has an unusual extension, try renaming to one of the above. Many are just different framings of the same underlying algorithm.

## Compressed ROMs

A compressed ROM is unpacked on the server, so you don't have to extract it first. These formats are accepted:

- `.zip`
- `.7z`
- `.rar`
- `.tar`, `.tar.gz` (`.tgz`), `.tar.bz2` (`.tbz2`) and `.tar.xz` (`.txz`)
- `.gz`, `.bz2` and `.xz`

The result is always a ZIP, whatever the original format, and that ZIP is also what gets stored if you upload the result to the library. It holds every file from the archive, with the one you picked replaced by its patched version.

The files you can pick from are recorded by the library scan. Nothing is recorded if [hashing is disabled](../reference/configuration-file.md#filesystemskip_hash_calculation), the platform isn't hashed, the archive is inside a game folder, or the archive can't be read. An archive holding several files can't be patched in those cases, so extract it and add the base file to your library instead.

Password-protected archives aren't supported, and neither are tar archives that contain links. Patch files have to be uncompressed.

## Permissions

| Action                    | Scope required |
| ------------------------- | -------------- |
| Apply patch → download    | `roms.read`    |
| Apply patch → upload back | `roms.write`   |

## Limits

- **File size**: the ROM and the patch must each stay under `ROM_PATCHER_MAX_FILE_SIZE_BYTES`. For a [compressed ROM](#compressed-roms), the limit also applies to the total unpacked size of its files. patcherjs loads the whole file into memory server-side, so oversized inputs are rejected with a `400`.
- **Output size**: a patch can grow the ROM to twice its size, or by 64 MiB if that's larger, and a patch whose header declares a bigger output is rejected with a `400`.
- **Time and concurrency**: `ROM_PATCHER_TIMEOUT` caps how long one patch runs, and `ROM_PATCHER_MAX_CONCURRENCY` caps how many run at once per API worker (see [Environment Variables](../reference/environment-variables.md)).
- **Multi-file ROMs**: for multi-disc games, patch each ISO separately.
- **Encrypted ROMs**: if the patch was authored against a decrypted ROM (e.g. DS `.nds` vs raw cartridge), your source has to match.
- **Save format changes**: patches that alter save-data layout will invalidate existing save files. Back them up before applying.

## Troubleshooting

- **"Unsupported patch format"**: the patch extension isn't in the [supported list](#supported-patch-formats), or the file is corrupted. Try re-downloading, or rename to the correct extension.
- **"Patch source checksum did not match the ROM"**: the patch was built against a different ROM revision than yours, common with no-intro vs TOSEC dumps. The output may be wrong even though a file was produced.
- **`400` on apply**: usually the ROM or patch exceeds `ROM_PATCHER_MAX_FILE_SIZE_BYTES`, or the patch declares an output larger than the [output size limit](#limits). Raise `ROM_PATCHER_MAX_FILE_SIZE_BYTES` or patch outside RomM. A [compressed ROM](#compressed-roms) that is damaged or password-protected also returns a `400`.
- **Uploaded patched ROM stays unmatched**: expected until the automatic scan finishes matching it. Re-run a scan if it doesn't pick up.
