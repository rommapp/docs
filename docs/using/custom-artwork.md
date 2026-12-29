---
title: Custom Artwork
description: Upload your own box art, logos, bezels and videos
---

# Custom Artwork

You can upload, replace or remove a game's artwork, and your files take priority over anything a [metadata provider](../getting-started/metadata-providers.md) supplies. This needs the `roms.write` permission.

Covers, manuals and screenshots have uploads of their own (see [Uploads](uploads.md)). This page is about every other kind.

## Where files are stored

An upload is saved in the platform's media folder and named after the game, such as `roms/snes/bezels/Chrono Trigger.png`. ES-DE and Pegasus read the same folders, and the [exports](../reference/exports.md) write to them.

| Artwork           | Name in the API | Folder          |
| ----------------- | --------------- | --------------- |
| Box back          | `box2d_back`    | `backcovers`    |
| Box spine         | `box2d_side`    | `sidecovers`    |
| 3D box            | `box3d`         | `3dboxes`       |
| Cartridge or disc | `physical`      | `physicalmedia` |
| Title screen      | `title_screen`  | `titlescreens`  |
| Fan art           | `fanart`        | `fanart`        |
| Logo              | `logo`          | `logos`         |
| Marquee           | `marquee`       | `marquees`      |
| Mix image         | `miximage`      | `miximages`     |
| Mix image, newer  | `miximage_v2`   | `miximages_v2`  |
| Bezel             | `bezel`         | `bezels`        |
| Video             | `video`         | `videos`        |

ES-DE has no folder for spines or logos, so it ignores `sidecovers` and `logos`.

Renaming a game renames its media files too. Two games in the same folder whose names differ only by extension, such as `Game.zip` and `Game.chd`, share their artwork.

## Adding files by hand

You can also copy files into these folders yourself. Every scan type picks them up for all of the platform's games. A file identical to artwork already downloaded from a provider is skipped, so exported artwork doesn't turn into custom artwork.

## Removing artwork

Removing your file deletes it from the media folder, and the provider's artwork shows again. Artwork from a provider can't be removed this way, only replaced.

## Limits

Each file can be up to [`MAX_ASSET_UPLOAD_SIZE_BYTES`](../reference/environment-variables.md#assets), and a larger one gets a `413`.

## API

`PUT /api/roms/{id}?media_type=bezel` takes the file as `media_file`. `remove_media` takes a list of types to delete.

To read artwork back:

| Path                              | Description                                                                                                               |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `GET /api/roms/{id}/media/{type}` | Download the file in the media folder                                                                                     |
| `GET /api/roms/media`             | List the media files of many games, for syncing (see [API Reference](../developers/api-reference.md#listing-media-files)) |

`media_urls` on a game holds the address of the artwork shown for each type, whether it's yours or a provider's.
