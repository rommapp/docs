---
title: Exports
description: Export metadata for use in other frontends
---

# Exports

RomM can export library metadata in the formats other frontends expect, for setups where RomM is the library authority and a separate frontend (ES-DE, Batocera, Pegasus) is the actual launcher.

## gamelist.xml (ES-DE/Batocera/RetroBAT)

ES-DE, Batocera, and compatible frontends look for a `gamelist.xml` in each platform folder, and RomM can generate these automatically.

**Enable via `config.yml`**

```yaml
scan:
    gamelist:
        export: true
        media:
            thumbnail: box2d # which media type to use as thumbnail
            image: screenshot # which as full image
            overwrite: false # replace exported media that changed
```

With `export: true`, every scan writes a `gamelist.xml` into each platform folder it covered (only the new folders, for a **New Platforms** scan), and downloads the selected media into sibling folders (`covers/`, `screenshots/`, etc.) that ES-DE expects.

Existing entries in `gamelist.xml` are rewritten with new data, so exporting into a library your frontend already scraped won't throw that work away. Games in subfolders keep their folder in the exported `<path>`, relative to the platform folder, and their media mirrors the same folders.

The output uses the standard ES-DE/EmulationStation format:

```xml
<gameList>
  <game>
    <path>./metroid.nes</path>
    <name>Metroid</name>
    <desc>...</desc>
    <releasedate>19861115T000000</releasedate>
    <developer>Nintendo R&amp;D1</developer>
    <publisher>Nintendo</publisher>
    <genre>Action-Adventure</genre>
    <image>./screenshots/metroid.png</image>
    <thumbnail>./covers/metroid.png</thumbnail>
  </game>
  ...
</gameList>
```

### Replacing exported media

A media file that already exists is kept by default, so a new cover doesn't reach a platform folder that holds an older one. Set `scan.gamelist.media.overwrite` to `true` to have each export replace the files that differ from the artwork in RomM. If the new artwork has another file extension, such as a `.jpg` that replaces a `.png`, the old file is deleted.

<!-- prettier-ignore -->
!!! warning "Back up media you added by hand"
    With `overwrite` on, files you put in the media folders yourself can be replaced or deleted.

These files are kept:

- [Custom artwork](../using/custom-artwork.md) uploaded in RomM. If you delete the game from the database and scan it again, its uploads are treated as files added by hand.
- Files of a type that RomM has no artwork for.
- Old screenshots and manuals whose replacement has another file extension. The new file is written beside them.

The Pegasus export shares these folders but never replaces a file. A scan with both exports enabled updates `metadata.pegasus.txt` after the media changes. If you run only the `gamelist.xml` export, run the [Pegasus export](#pegasus) too, because `metadata.pegasus.txt` can still point at deleted files.

### API endpoint

Trigger an export on demand:

```http
POST /api/export/gamelist-xml
Authorization: Bearer <token>
Content-Type: application/json

{
  "platforms": ["snes", "nes"]   // empty = all
}
```

The response includes where the files were written.

### Using with ES-DE

Once the export has written `gamelist.xml` and populated `covers/` and `screenshots/`, point ES-DE at the library:

```xml
<string name="MediaDirectory" value="/path/to/ROMs/folder" />
<bool name="LegacyGamelistFileLocation" value="true" />
```

- `MediaDirectory`: point it at the ROM folder (same path ES-DE uses for `ROMDirectory`), so ES-DE looks for media in-place rather than in its own library.
- `LegacyGamelistFileLocation`: makes ES-DE write updates back to the same `gamelist.xml` read on import, rather than its separate config dir.

See also [Metadata Providers → gamelist.xml](../getting-started/metadata-providers.md) for the _import_ direction (reading gamelist.xml back in).

## Pegasus

[Pegasus](https://pegasus-frontend.org/) is an alternative gaming frontend with its own metadata format, and RomM can write a `metadata.pegasus.txt` per platform.

**Enable via `config.yml`**

```yaml
scan:
    pegasus:
        export: true
```

An existing `metadata.pegasus.txt` gets merged rather than overwritten, and the scan writes it only for the platforms it covered, like `gamelist.xml`. Both exports also share their media folders, so turning both on gives you one copy of each cover and screenshot rather than two.

A line break in a single-line value, such as a game name or genre, is folded into a space so it can't start a new field. Games matched on HowLongToBeat or RetroAchievements also get the optional `x-hltb-main`, `x-hltb-extra` and `x-hltb-100` (in seconds) and `x-ra-id`, `x-ra-count` and `x-ra-points` fields that Pegasus themes can show, and a later export replaces or drops them to match the game's current data.

The format is human-readable text:

```text
collection: Super Nintendo
shortname: snes
launch: /usr/bin/snes9x "{file.path}"

game: Super Metroid
file: /roms/snes/Super Metroid (USA).sfc
description: ...
developer: Nintendo R&D1
publisher: Nintendo
genre: Action-Adventure
release: 1994-03-19
assets.box: ./covers/Super Metroid.png
assets.screenshot: ./screenshots/Super Metroid.png
```

### API request

```http
POST /api/export/pegasus
Authorization: Bearer <token>
Content-Type: application/json

{
  "platforms": ["snes", "nes"]
}
```

## Artwork

Both exports write the same artwork that RomM shows for each game: your [custom artwork](../using/custom-artwork.md) where there is some, and a provider's otherwise. The `<marquee>` tag in `gamelist.xml` takes the logo, or the marquee when there's no logo.

## Re-running on changes

Exports don't rerun on every metadata edit. They run on:

- **Next scan**: when enabled, exports run as part of scan completion.
- **Manual trigger** via the API above

## Save data

Saves, states, screenshots and memory cards are exported separately (see [Downloading all your save data](../using/saves-and-states.md#downloading-all-your-save-data)).

## See also

- [Configuration File → `scan.gamelist`](../reference/configuration-file.md#scangamelistexport)
- [Configuration File → `scan.pegasus`](../reference/configuration-file.md#scanpegasusexport)
