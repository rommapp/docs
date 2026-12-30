---
title: js-dos
description: Play bundled DOS, Windows 3.x and 9x games in the browser via DOSBox-X
---

# `js-dos`

[`js-dos`](https://js-dos.com/) runs DOSBox-X in the browser for Windows 3.x (`win3x`), Windows 9x (`win9x`) and MS-DOS (`dos`) games packaged as a `.jsdos` bundle. DOS games without a bundle run in the [EmulatorJS `dosbox-pure` core](ms-dos.md).

<!-- prettier-ignore -->
!!! info "Bundled in the full image, fetched from a CDN in slim"
    The full container image ships the `js-dos` runtime locally. The slim image has no local copy, so the player falls back to jsDelivr at runtime and needs outbound internet access from the browser (see [Image Variants](../../install/image-variants.md)).

<!-- prettier-ignore -->
!!! warning "`js-dos` requires HTTPS"
    DOSBox-X uses the `SharedArrayBuffer` API, which browsers only expose in secure, cross-origin-isolated contexts, so RomM must be served over `https://` for these games to run. Use a [reverse proxy with TLS](../../install/reverse-proxy.md) if you're still on plain HTTP.

Server owners can turn the player off with `DISABLE_JSDOS=true` (see [Environment Variables](../../reference/environment-variables.md)).

## Bundling a game

RomM passes the selected file directly to `js-dos`, so upload a ready-to-run [`js-dos` bundle](https://js-dos.com/jsdos-bundle.html), not a regular zip of loose game files. The bundle is a zip archive carrying a `.jsdos/dosbox.conf`, and RomM only offers the player for files with a `.jsdos` extension, so rename the archive before uploading:

```text
game.jsdos
    .jsdos/
        dosbox.conf
    WINDOWS/
    ...game files
```

<!-- prettier-ignore -->
!!! important "The file extension must be `.jsdos`"
    A bundle left as `game.zip` scans in fine but never opens in `js-dos`, because the player is only offered for that file extension.

A bundle can also sit at the top level of a game folder, beside a manual or other extras, and the player loads the bundle alone.

The configuration controls how the bundle boots. For example, a Windows 3.x bundle with Windows installed in the bundle root can use:

```ini
[dosbox]
machine=svga_s3
memsize=32

[autoexec]
@echo off
mount c .
c:
WIN GAMEDIR\GAME
```

- `mount c .` mounts the bundle root as `C:`. `js-dos` does not add this mount automatically.
- `WIN GAMEDIR\GAME` boots Windows straight into the game instead of Program Manager.

Windows 9x and disk-image layouts need different DOSBox-X configuration. Use the [`js-dos` bundle cookbook](https://js-dos.com/jsdos-bundle.html) or [`js-dos` Game Studio](https://v8.js-dos.com/studio/), its browser-based bundle builder. Upload the result under the `win3x`, `win9x` or `dos` platform.

A DOS game with a bundle opens in `js-dos`, even when its folder also holds files that `dosbox-pure` could run. To play it in EmulatorJS instead, remove the bundle, or turn `js-dos` off for everyone with `DISABLE_JSDOS=true`.

## Saves

The changes a game makes to its files are kept as one save per user and game, which syncs with the server the same way as in the other in-browser players (see [Syncing saves between browsers and devices](../saves-and-states.md#syncing-saves-between-browsers-and-devices)). Quitting the player writes a final save, so wait for it to finish rather than closing the tab mid-game.

Saves and states made in EmulatorJS aren't loaded in `js-dos`, so adding a bundle to a DOS game you've already played starts it from the beginning.

<!-- prettier-ignore -->
!!! warning "Saving depends on the application"
    Some applications save only when you exit back to Windows. Exit the application before quitting the player.
