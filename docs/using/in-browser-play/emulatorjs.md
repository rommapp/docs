---
title: EmulatorJS
description: Play retro games in your browser
---

# EmulatorJS

[EmulatorJS](https://emulatorjs.org/) is the in-browser retro emulator that powers RomM's **Play** button. It runs [RetroArch](https://www.retroarch.com) cores compiled to WebAssembly via [Emscripten](https://emscripten.org/). Hit Play on any supported game and the emulator loads full-screen in a new page.

<!-- prettier-ignore -->
!!! warning "Emulation is resource-intensive"
    Older or less-powerful devices may struggle, especially with demanding cores (Dreamcast, Saturn, PSP). Try a different browser or device before filing a bug.

<!-- prettier-ignore -->
!!! warning "PSP requires HTTPS"
    PSP games use the `SharedArrayBuffer` API through the `ppsspp` core. Browsers only expose this API in secure, cross-origin-isolated contexts, so RomM must be served over `https://` for PSP games to run. See the [SharedArrayBuffer browser requirements](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer) and use a [reverse proxy with TLS](../../install/reverse-proxy.md) if needed.

<!-- prettier-ignore -->
!!! note "Zip bundles for multi-file firmware"
    Some cores need several BIOS files. Bundle them into a zip archive and upload it as the platform's firmware, and EmulatorJS picks it up as a single firmware bundle (see [Firmware Management](../../administration/firmware-management.md)). Arcade and CD-i BIOS archives, such as `neogeo.zip` and `cdimono1.zip`, reach the core as zips, the way MAME and FinalBurn Neo read them, and `puae` gets every Amiga firmware file at once so it can pick the Kickstart each game needs.

## Saves and states

RomM's EmulatorJS integration automates save-file and save-state handling: if a save or state already exists you're prompted to pick one before launch, and any in-emulator save or state is written straight back to the server with no manual download or re-upload step. Full details in [Saves & States](../saves-and-states.md).

## Cores

Most platforms in the table below have more than one core available. RomM remembers which one you launched a game with and uses it again next time, which matters because changing cores leaves your save states unloadable. Server owners can set the starting core per platform with [`emulatorjs.default_cores`](../../reference/configuration-file.md#emulatorjsdefault_cores), but anyone who has already picked a core will keep using it on subsequent launches.

## Shaders

Server owners can add their own shaders for players to choose from, and set a default for each core (see [Custom shaders](../../reference/configuration-file.md#custom-shaders)).

## Browser cache

EmulatorJS caches ROMs, BIOS files and cores in the browser's IndexedDB, so a second launch skips the download. Server owners can turn the cache off or cap the file size it keeps with [`emulatorjs.cache`](../../reference/configuration-file.md#emulatorjs), and save states are stored there either way.

## Multi-disc games

Multi-disc games hand EmulatorJS every disc at once, so you can change discs from the emulator's own menu without backing out and reloading. If a core doesn't handle that well, [`emulatorjs.disable_batch_bootup`](../../reference/configuration-file.md#emulatorjsdisable_batch_bootup) goes back to booting just the one you launched.

## Netplay

Up to four players can join a room hosted on your instance, with inputs streamed to the host over WebRTC. It works best for co-op and turn-based games, since frame-perfect fighting isn't realistic over the internet.

Server owner setup (ICE servers, enable flag) lives in [Configuration File → `emulatorjs.netplay`](../../reference/configuration-file.md#emulatorjsnetplay). End-user docs live in [Netplay](../netplay.md).

<!-- prettier-ignore -->
!!! note "Nightly CDN caveat"
    Enabling Netplay switches some EmulatorJS assets to the nightly CDN. Occasional 404s or untranslated UI strings can show up, but usually self-heal on the next image update.

## Supported systems

| Platform                                    | Cores                                                                        |
| ------------------------------------------- | ---------------------------------------------------------------------------- |
| 3DO                                         | `opera`                                                                      |
| Amiga                                       | `puae`                                                                       |
| Arcade                                      | `mame2003_plus`, `mame2003`, `fbneo`, `fbalpha2012_cps1`, `fbalpha2012_cps2` |
| MAME                                        | `mame2003_plus`, `mame2003`                                                  |
| FinalBurn Neo, Neo Geo                      | `fbneo`                                                                      |
| FinalBurn Alpha                             | `fbneo`, `fbalpha2012_cps1`, `fbalpha2012_cps2`                              |
| Atari 2600/5200/7800/Jaguar/Lynx            | Various: `stella2014`, `atari800`, `prosystem`, `virtualjaguar`, `handy`     |
| Commodore 64                                | `vice_x64sc`                                                                 |
| ColecoVision                                | `gearcoleco`                                                                 |
| DOOM                                        | `prboom`                                                                     |
| Game Boy/Color/Advance                      | `gambatte`, `mgba`                                                           |
| MS-DOS                                      | `dosbox-pure`                                                                |
| Neo Geo Pocket/Color                        | `mednafen_ngp`                                                               |
| Nintendo DS                                 | `melonds`, `desmume`                                                         |
| Nintendo 64                                 | `mupen64plus_next`, `parallel_n64`                                           |
| NES/Famicom                                 | `fceumm`, `nestopia`                                                         |
| PC-FX                                       | `mednafen_pcfx`                                                              |
| PlayStation                                 | `mednafen_psx_hw`, `pcsx_rearmed`                                            |
| PSP                                         | `ppsspp`                                                                     |
| Sega 32X/CD/Game Gear/Master System/Genesis | `picodrive`, `genesis_plus_gx`                                               |
| Sega Saturn                                 | `mednafen_saturn`, `yabause`                                                 |
| SNES/Super Famicom                          | `snes9x`, `bsnes`                                                            |
| TurboGraphx-16/PC Engine                    | `mednafen_pce`                                                               |
| Virtual Boy                                 | `mednafen_vb`                                                                |
| WonderSwan/Color                            | `mednafen_wswan`                                                             |

Player UI features beyond the basics (cheats, in-emulator screenshots, multi-disc swap, hotkeys, fullscreen) are covered in the broader [EmulatorJS docs](https://emulatorjs.org/docs/).
