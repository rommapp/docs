<!-- trunk-ignore-all(markdownlint/MD001) -->
<!-- trunk-ignore-all(markdownlint/MD041) -->

Multiple metadata providers are supported to enrich your game library with titles, descriptions, cover art, and achievements. You don't need all providers, so this guide covers [popular combos](#popular-combos) and [setup instructions](#setup-instructions).

## Popular combos

Here are some combinations you can use based on your needs:

#### ⭐ The French Connection: [ScreenScraper](#screenscraper) + [Retroachievements](#retroachievements)

- Supports 125+ popular systems
- ScreenScraper provides titles, descriptions, cover art, screenshots and manuals
    - Also supports hash-based matching (as of `v4.4`)
    - With the option for 3D boxes and CD/cartridge covers
- Retroachievements provides achievement progress
- **Use this if you want to avoid Twitch/Amazon products**

![ScreenScraper + Retroachievements](../resources/metadata_providers/3dboxes.png)

#### ⭐ The Chef's Choice: [Hasheous](#hasheous) + [IGDB](#igdb) + [SteamGridDB](#steamgriddb) + [Retroachievements](#retroachievements)

- Supports 135+ popular systems
- Hasheous provides hash-based matching and proxies IGDB data (titles, descriptions and artwork)
- IGDB adds additional metadata like related games and screenshots
- SteamGridDB provides high-quality alternative cover art
- Retroachievements provides achievement progress
- **This is the recommended setup for most users**

![Hasheous + IGDB + SteamGridDB + Retroachievements](../resources/metadata_providers/2dcovers.png)

#### The Twitch Fanboy: [IGDB](#igdb) + [Playmatch](#playmatch)

- Supports the 200+ systems available on IGDB
- Provides titles, descriptions, cover art and related games from IGDB
- Playmatch adds hash-based matching for unmatched files
- **Use this if you want a single-provider solution**

#### The Quick Starter: [Hasheous](#hasheous)

- Hash-based matching only ⚠️
- Proxies titles, descriptions and cover art from IGDB
- Fast scan times
- **For users who want to avoid API keys**

## Setup instructions

### IGDB

[IGDB](https://www.igdb.com/) (Internet Game Database) is a popular metadata provider for metadata, cover art, screenshots, related games and more.

To access the IGDB API you'll need a Twitch account and a valid phone number for 2FA verification. Up-to-date instructions are available in the [IGDB API documentation](https://api-docs.igdb.com/#account-creation). When registering your application in the Twitch Developer Portal, fill out the form like so:

- Name: Something **unique or random** like `romm-3fca6fd7f94dea4a05d029f654c0c44b` or `KVV8NDXMSRFJ2MRNPNRSL7GQT`
- OAuth Redirect URLs: `localhost`
- Category: `Application Integration`
- Client Type: `Confidential`

<!-- prettier-ignore -->
!!! important
    The name you pick has to be unique. Picking an existing name fails silently, with no error message. We recommend `romm-<random hash>`, like `romm-3fca6fd7f94dea4a05d029f654c0c44b`.

Note the client ID and secret that appear on screen, and use them to set `IGDB_CLIENT_ID` and `IGDB_CLIENT_SECRET` in your environment variables.

<!-- prettier-ignore -->
??? Screenshots
    ![IGDB Creation](../resources/metadata_providers/1-igdb.png)
    ![IGDB Secret](../resources/metadata_providers/2-igdb.png)

### ScreenScraper

[ScreenScraper.fr](https://screenscraper.fr/) is a French provider of metadata, cover art, screenshots and manuals, with the option for 3D boxes and CD/cartridge cover art. It supports a wide range of systems and is a good alternative to IGDB.

To access the ScreenScraper API, create a [ScreenScraper](https://www.screenscraper.fr/membreinscription.php) account and copy the **user** and **password** you just created to `SCREENSCRAPER_USER` and `SCREENSCRAPER_PASSWORD` respectively.

ScreenScraper's API also expects a second pair of **developer** credentials that identify the calling application, which RomM sends on every request alongside your user credentials. Our official Docker images have RomM's developer credentials baked in at build time, so there's nothing extra to set.

<!-- prettier-ignore -->
!!! important "Running RomM outside our official image"
    Builds from source and third-party packages (such as the `romm` package in nixpkgs) ship without developer credentials, and ScreenScraper then rejects every request with `403 Forbidden`, which the scanner reports as `401: Invalid ScreenScraper credentials` even when `SCREENSCRAPER_USER` and `SCREENSCRAPER_PASSWORD` are correct. Set `SCREENSCRAPER_DEV_ID` and `SCREENSCRAPER_DEV_PASSWORD` to a valid developer pair to fix it. ScreenScraper issues developer credentials to registered members on request, and the pair inside our official images is also usable. Either way, load them from a secret store or an env file rather than a world-readable config, and never commit them. Nothing else in RomM depends on them, so every other provider and feature keeps working while they're unset.

### MobyGames

MobyGames provides metadata, cover art and screenshots.

To access the MobyGames API, [create a MobyGames account](https://www.mobygames.com/user/register/) and then visit your profile page. Click the **API** link under your user name to sign up for an API key. Copy the key shown and use it to set `MOBYGAMES_API_KEY`.

<!-- prettier-ignore -->
!!! important
    Access to the MobyGames API is a [paid feature](https://www.mobygames.com/info/api/#non-commercial). While we will continue to support it, we recommend using [ScreenScraper](#screenscraper) instead, as it is free to use.

### LaunchBox

The [LaunchBox](https://gamesdb.launchbox-app.com/) Games Database is a community-driven database that provides metadata, cover art, and screenshots. As with the LaunchBox desktop application, RomM downloads the entire database locally and matches games based on their exact filenames.

To enable LaunchBox, set `LAUNCHBOX_API_ENABLED=true` and `ENABLE_SCHEDULED_UPDATE_LAUNCHBOX_METADATA=true` in your environment variables. You can customize scheduled updates of the database by setting the frequency on the cron job with `SCHEDULED_UPDATE_LAUNCHBOX_METADATA_CRON` (defaults to 5:00 AM every day).

You must run a LaunchBox metadata update (either manually, or scheduled via cron) to generate a local `.xml` file with Launchbox metadata before using it as a metadata provider. Manual LaunchBox updates can be run from the System/Administration/Tasks Page. The server will parse the local `.xml` file when trying to match a ROM and fetch metadata from this source.

Besides the front cover, LaunchBox supplies the box back, the spine and the 3D box for games that have them, picking the image for the ROM's region first. These are stored under the same media types ScreenScraper uses (`box2d_back`, `box2d_side` and `box3d`), so a face one provider lacks can come from the other, and like ScreenScraper's they're only downloaded when listed in [`scan.media`](#boxart-styles-and-media-types).

### Hasheous

[Hasheous](https://hasheous.org/) is a free, open-source metadata provider that matches games by file hash (MD5, SHA1 and CRC). It proxies IGDB data for titles, descriptions, cover art and screenshots, and adds region and language tags from the matched dump.

Set `HASHEOUS_API_ENABLED=true` in your environment variables, and future scans will start using the [Hasheous API](https://hasheous.org/swagger/index.html).

RomM uses the public instance at `hasheous.org` by default, but users running their own [self-hosted Hasheous](https://github.com/gaseous-project/hasheous) can point `HASHEOUS_API_URL` at its API base, e.g. `https://hasheous.example.com/api/v1`.

### Playmatch

[Playmatch](https://github.com/RetroRealm/playmatch) is a free, open source, community-driven hash-based matching service hosted by a member of our community. It supports multiple metadata providers such as IGDB, ScreenScraper, SteamGridDB, Retroachievements and more.

To enable Playmatch, set `PLAYMATCH_API_ENABLED=true` in your environment variables.

When Playmatch is enabled, manually matching a ROM through the edit dialog also forwards the ROM's hashes, filename, filesize and resolved provider IDs as a suggestion to Playmatch. Suggestions are reviewed manually before being added to the Playmatch database, which helps improve match quality for the wider community over time.

By default RomM talks to the community-hosted Playmatch instance. To point at your own [self-hosted Playmatch](https://github.com/RetroRealm/playmatch), set `PLAYMATCH_API_URL` to its API base (e.g. `https://playmatch.example.com/api/v2`).

### SteamGridDB

SteamGridDB provides custom cover art for games or collections. A scan that includes it searches it by each game's title, and its covers come first in the default [artwork order](../reference/configuration-file.md#scanpriorityartwork). Covers can also be picked from the "search cover" button when manually editing a game.

Wide hero banners can be downloaded too, with IGDB as the fallback when SteamGridDB has none for a game. Add `hero` to [`scan.media`](../reference/configuration-file.md#scanmedia) and run an **Update Metadata** scan to fetch them. API clients can read a game's banner from the `hero` slot in `resolved_artwork` and `media_urls`.

To access the SteamGridDB API, you need to login to their [website](https://www.steamgriddb.com/) with a [Steam account](https://store.steampowered.com/join). Once logged in, go to your [API tab under the preferences page](https://www.steamgriddb.com/profile/preferences/api). Copy the key shown and use it to set `STEAMGRIDDB_API_KEY`.

### RetroAchievements

Achievements are displayed from [RetroAchievements](https://retroachievements.org/). To sync, you need to generate an API key from your RetroAchievements account in your [settings](https://retroachievements.org/settings).

Copy the key shown and use it to set `RETROACHIEVEMENTS_API_KEY` and perform a `UNMATCHED` scan targeting the platform you want to match with RetroAchievements.

Matching is hash-only: RomM computes each ROM's RetroAchievements hash with RAHasher and looks it up in RetroAchievements' list of compatible hashes. This needs the RetroAchievements API key and hash calculation, which is on by default (see [`filesystem.skip_hash_calculation`](../reference/configuration-file.md#filesystemskip_hash_calculation)).

<!-- prettier-ignore -->
!!! note "Disc images inside archives"
    On disc-based platforms (PSX, PS2, Saturn, Sega CD, Dreamcast, PSP, Wii and others), RomM can't compute a RetroAchievements hash for a disc image inside a zip, 7z, rar or tar archive, so a scan won't match those ROMs. CHD and uncompressed images (bin/cue, ISO) work. You can still match them manually or add an `(ra-12345)` [filename tag](#metadata-tags-in-filenames).

After that, each user needs to set their own username in their profile and sync it with RetroAchievements. A new `Achievements` tab will appear in the `Personal` tab in the game details.

A game matched by its RetroAchievements hash counts as **verified**, the same as a Hasheous match against a No-Intro, Redump or other DAT, so it shows in the `verified` gallery filter and [smart collection](../using/smart-collections.md) rule. A later hash scan that no longer finds the hash on RetroAchievements clears the flag. A game matched by an `(ra-xxxx)` filename tag or by hand is only verified when its file's hash is also one RetroAchievements lists for that game.

To avoid unnecessary API calls, a cached file with the RA database is stored locally. Refresh time for that cache file can be changed with the environment variable `REFRESH_RETROACHIEVEMENTS_CACHE_DAYS`.

<!-- prettier-ignore -->
??? Screenshots
    ![RA API key](../resources/metadata_providers/1-ra.png)
    ![RA details](../resources/metadata_providers/2-ra.png)

### Flashpoint

The [Flashpoint Project Database](https://flashpointproject.github.io/flashpoint-database/) provides metadata for 180,000+ flash and browser-based games. Enable this metadata source with the `FLASHPOINT_API_ENABLED=true` environment variable. If you are adding this provider to an existing setup, perform a `UNMATCHED` scan with Flashpoint selected to update an existing platform.

### HowLongToBeat

The [HowLongToBeat](https://howlongtobeat.com/) project provides game completion times for more than 84,000 games. Enable this metadata source with the `HLTB_API_ENABLED=true` environment variable. If you are adding this provider to an existing setup, perform a `UNMATCHED` scan with HowLongToBeat selected to update an existing platform.

Game completion times will be added to a new tab on the details page for supported matched games. Once those are populated the gallery can sort and filter by game length.

### Steam

[Steam](https://store.steampowered.com/) is a metadata source for the `win`, `linux` and `mac` platforms. Enable it with `STEAM_API_ENABLED=true`. It needs no API key, no account, and no rate-limit sign-up. `STEAM_API_KEY` is only for importing the games each user owns (see [Steam Library](../using/steam-library.md)). You get the title, description, capsule art, screenshots, genres, developers, publishers, release date, game modes and the Metacritic score.

```yaml
scan:
    priority:
        metadata:
            - steam # PC platforms only
```

### GOG

[GOG](https://www.gog.com/) is a metadata source for the `win`, `linux` and `mac` platforms. Enable it with `GOG_API_ENABLED=true`. It needs no API key or account. You get the title, description, cover, screenshots, genres, series, developers, publishers, release date, game modes, age ratings, critic score and DLC list. The game's logo is downloaded too when `logo` is listed in [`scan.media`](../reference/configuration-file.md#scanmedia).

A scan only matches games that it can recognise as coming from GOG. It looks for these, in order:

1. A `(gog-xxxx)` [filename tag](#metadata-tags-in-filenames)
2. The `goggame-<id>.info` file that GOG puts in the folder of an installed game
3. An offline installer with the name GOG gave it, such as `setup_<game>_<version>.exe`, `gog_<game>_<version>.sh` or `<game>_<version>.dmg`

With an installer, the store is searched for the name of your file or folder, and the result has to match that name or the installer's. A close but different title, such as a sequel, is left unmatched. Renaming an installer hides it from this search, so keep the original file name or add the tag.

Any other game on these platforms can still be matched to GOG by hand, by title or by product ID.

### Arcade Database

[Arcade Database](https://adb.arcadeitalia.net/), by motoschifo, covers MAME romsets. Enable it with `ARCADEDB_API_ENABLED=true`. It needs no API key or account. You get the title, history, flyer, screenshots, genre, manufacturer, series and release year, plus arcade details: the number of players and buttons, the controls, the screen's orientation and resolution, and how well MAME emulates the game.

Games are matched by file name alone, which has to be the romset's MAME short name, such as `pacman.zip` or `sf2.zip`. A file named `Pac-Man (USA).zip` won't match. These platforms are covered: `arcade`, `mame`, `mame-advmame`, `fbneo`, `fba`, `atomiswave`, `gaelco`, `hikaru`, `model2`, `model3`, `namco2x6`, `naomi`, `naomi2`, `naomigd`, `neogeoaes`, `neogeomvs` and `stv`.

Requests are throttled to protect the service, so the first scan of a large romset collection takes a while. If the service's bandwidth limit is reached, requests stop for an hour and the scan carries on without Arcade Database. Run an **Unmatched** scan later to pick up the games it missed.

### IFDB

The [Interactive Fiction Database](https://ifdb.org/) covers text adventures on the `z-machine`, `glulx`, `hugo` and `tads` platforms. Enable it with `IFDB_API_ENABLED=true`. It needs no API key or account. You get the title, description, cover, genres, authors, series, release date and average rating.

A scan looks for these, in order:

1. An `(ifdb-xxxx)` [filename tag](#metadata-tags-in-filenames), where `xxxx` is the ID at the end of the game's IFDB address
2. The IFID (an identifier for each release of a game), which is read from Z-machine and Glulx story files, including those inside an archive
3. The title, when exactly one game on IFDB has it

Hugo and TADS games are matched by tag or title only. Many games share a title, such as "Adventure", so those are left unmatched. You can still match any game on these platforms by hand, by title or by IFDB ID.

Requests are limited to one per second to protect the service, so the first scan of a large collection takes a while.

<!-- prettier-ignore -->
!!! note
    When Demozoo, Pouët or CSDb matches a game, only those providers are used for it. If one of them wrongly matches a text adventure to a production with the same title, leave that provider out when you scan these platforms.

These games can be played in the browser with [Parchment](../using/in-browser-play/parchment.md).

### Demozoo, Pouët and CSDb

These demoscene databases cover productions (demos, intros, cracktros, musicdisks) rather than commercial games. All three are off by default. Demozoo needs an API key, which you create at [demozoo.org/account/api_keys](https://demozoo.org/account/api_keys/), and Pouët and CSDb need none:

| Provider                        | Variable            | Covers                                                 |
| ------------------------------- | ------------------- | ------------------------------------------------------ |
| [Demozoo](https://demozoo.org/) | `DEMOZOO_API_KEY`   | `win`, `dos`, `amiga`, `c64`, `nes`, `snes`, `genesis` |
| [Pouët](https://www.pouet.net/) | `POUET_API_ENABLED` | Whatever platforms the production itself declares      |
| [CSDb](https://csdb.dk/)        | `CSDB_API_ENABLED`  | `c64`, used for stills Demozoo doesn't have            |

All three match on the production id, which you can give them three ways: a [filename tag](#metadata-tags-in-filenames), the bare ID pasted into the ROM editor, or a production URL pasted into the ROM editor (`https://demozoo.org/productions/108/`, `https://www.pouet.net/prod.php?which=108`, `https://csdb.dk/release/?id=75330`).

Demozoo will also search by title, and if a Demozoo production references a CSDb release, the scan follows it automatically. Pouët only accepts a title search that lands on exactly one production. An ambiguous title is left unmatched rather than guessed at.

### ES-DE gamelist.xml

EmulationStation, and its modern successor ES-DE, use a custom XML format to store game metadata. RomM parses this format and imports the assets as cover art and screenshots. You'll need to store the gamelist.xml file and any related assets under the platform folder:

<!-- prettier-ignore -->
```yaml
library/
└─ roms/
    └─ gba/
        ├─ game_1.gba
        ├─ game_2.gba
        ├─ gamelist.xml
        ├─ 3dboxes/
        │  ├─ game_1.png
        │  └─ game_2.png
        ├─ covers/
        ├─ screenshots/
        └─ etc...
```

<!-- prettier-ignore -->
```xml
<?xml version="1.0"?>
<gameList>
	<game id="12345">
        <!-- Path of the ROM file -->
		<path>./game.gba</path>

        <!-- Recommended properties -->
		<name>Game Title</name>
		<desc>A fun game to play</desc>
		<lang>en</lang>
		<region>USA</region>

        <!-- Additional properties -->
        <rating>0.8</rating>
        <releasedate>19990615T000000</releasedate>
        <developer>Developer Inc.</developer>
        <publisher>Publisher Co.</publisher>
        <family>Game Series</family>
        <genre>Action</genre>
        <players>1-2</players>
        <md5>f1234567890abcdef1234567890abcde</md5>

        <!-- Media properties -->
        <image>./images/game.png</image>
        <cover>./covers/game.png</cover>
        <backcover>./backcovers/game.png</backcover>
        <box3d>./3dboxes/game.png</box3d>
        <fanart>./fanart/game.png</fanart>
        <manual>./manuals/game.pdf</manual>
        <marquee>./marquees/game.png</marquee>
        <miximage>./miximages/game.png</miximage>
        <physicalmedia>./physicalmedia/game.png</physicalmedia>
        <screenshot>./screenshots/game.png</screenshot>
        <title_screen>./titlescreens/game.png</title_screen>
        <thumbnail>./thumbnails/game.png</thumbnail>
        <video>./videos/game.mp4</video>
	</game>
	<game id="54321">
        ...
	</game>
    ...
</gameList>
```

#### ES-DE metadata

RomM reads these text properties from `gamelist.xml`.

| Property Name | Description                      |
| ------------- | -------------------------------- |
| name          | Game title                       |
| desc          | Game description or synopsis     |
| lang          | Game language (en, es, it, etc.) |
| region        | Game region (us, eu, jp, etc.)   |
| rating        | Game rating score                |
| releasedate   | Game release date                |
| developer     | Developer company                |
| publisher     | Publisher company                |
| family        | Game franchise or series         |
| genre         | Game category or type            |
| players       | Number of players supported      |
| md5           | ROM file hash identifier         |

#### ES-DE media

Media files are mapped in two ways: RomM first looks at `gamelist.xml` for properties, and it falls back to looking at nested folders for images that have the same name as the ROM.

| Property Name | Folder Name   | Description                            |
| ------------- | ------------- | -------------------------------------- |
| image         | images        | General game image                     |
| cover         | covers        | Front cover artwork                    |
| backcover     | backcovers    | Back cover artwork                     |
| box3d         | 3dboxes       | 3D box artwork                         |
| fanart        | fanart        | Fan-made artwork                       |
| manual        | manuals       | Game instruction manual                |
| marquee       | marquees      | Arcade game marquee or header          |
| miximage      | miximages     | Composite or mixed artwork             |
| physicalmedia | physicalmedia | Physical media (cartridge, disc, etc.) |
| screenshot    | screenshots   | In-game screenshot                     |
| title_screen  | titlescreens  | Game title screen                      |
| thumbnail     | thumbnails    | Small preview image                    |
| video         | videos        | Gameplay video or trailer              |

#### ES-DE settings

To have ES-DE read your artwork and gamelist.xml files from the same folder that holds your ROMs, change these settings.

1. Open the ES-DE settings file:

    - Linux/macOS: `~/ES-DE/settings/es_settings.xml`
    - Windows: `C:\Program Files\ES-DE\settings\es_settings.xml`

2. Make these two edits (add the lines if they don't exist):

```xml
<string name="MediaDirectory" value="/path/to/ROMs/folder" />
<bool name="LegacyGamelistFileLocation" value="true" />
```

- `MediaDirectory="/path/to/ROMs/folder"` downloads artwork into the same directory that contains the ROMs (should match `ROMDirectory`)
- `LegacyGamelistFileLocation="true"` forces gamelist.xml to be written next to the ROMs instead of inside the ES-DE config folder

3. If you already have scraped artwork, copy/move the systems from `~/ES-DE/downloaded_media/` and `~/ES-DE/gamelists/` into your ROMs folder

After a restart, ES-DE will place new artwork and the updated gamelist.xml directly in `roms/<system>/`, which is the expected layout.

## Metadata Tags in Filenames

Scans parse custom metadata tags in the filename that match specific patterns and use them to fetch game metadata for the specified ID. The supported tags are:

(igdb-xxxx) for [IGDB](https://www.igdb.com/)
(moby-xxxx) for [MobyGames](https://www.mobygames.com/)
(ra-xxxx) for [RetroAchievements](https://retroachievements.org/)
(ssfr-xxxx) for [ScreenScraper](https://screenscraper.fr/)
(launchbox-xxxx) for [Launchbox](https://gamesdb.launchbox-app.com/)
(hltb-xxxx) for [HowLongToBeat](https://howlongtobeat.com/)
(steam-xxxx) for [Steam](https://store.steampowered.com/)
(gog-xxxx) for [GOG](https://www.gog.com/)
(demozoo-xxxx) for [Demozoo](https://demozoo.org/)
(pouet-xxxx) for [Pouët](https://www.pouet.net/)
(csdb-xxxx) for [CSDb](https://csdb.dk/)
(ifdb-xxxx) for [IFDB](https://ifdb.org/)

Filenames will not be renamed to add tags, as they are a non-standard formatting system and could create conflicts with other software.

### Regions, languages and tags from hash matches

When ScreenScraper or Hasheous matches a game by its hash, the game takes the region and languages of the exact dump that matched, so a correctly dumped `.chd` with no tags in its name still gets them. ScreenScraper's flags on that dump also become tags: a translation, a hack, a beta or a demo gets the same `Translation`, `Hack`, `Beta` or `Demo` tag a filename would give it. A scan that skips one of these sources keeps the tags it gave before.

### Fan translations

Filenames with a fan translation tag get the `Translation` tag, and the language the tag names is added to the game's languages, since that's the language you'll play it in. The common spellings are all recognised, and a superseded GoodTools translation (`[T-Eng]`) is tagged the same way:

| Set convention | Example                         | Language added |
| -------------- | ------------------------------- | -------------- |
| GoodTools      | `[T+Eng1.1_RPGe]`               | English        |
| TOSEC          | `[tr fr]`                       | French         |
| Plain          | `(Translation)`, `(Translated)` | none           |

## Boxart styles and media types

The gallery renders one piece of cover art per game card. Which one it shows is controlled by the **Boxart style** picker, a per-user setting under **Settings → User Interface**. The options are:

| Boxart style | Setting value   | Media type fetched by the scanner | In `scan.media` by default? |
| ------------ | --------------- | --------------------------------- | --------------------------- |
| 2D Box       | `cover_path`    | `box2d`                           | ✅ Yes (always enabled)     |
| 3D Box       | `box3d_path`    | `box3d`                           | ❌ No                       |
| Physical     | `physical_path` | `physical`                        | ❌ No                       |
| Mix Image    | `miximage_path` | `miximage`                        | ❌ No                       |

The picker only changes what the gallery displays and doesn't fetch anything. The scanner downloads artwork during a scan, and it only downloads media types listed in `scan.media` in `config.yml`. The default is `box2d`, `screenshot`, and `manual`, so out of the box only the **2D Box** style has art to show.

If you switch to **3D Box**, **Physical**, or **Mix Image** without adding the matching media type to `scan.media`, your cards will come up blank even though the setting clearly "took" in the UI.

To use an alternate style end-to-end:

1. Add the media type(s) you want to `scan.media` in [`config.yml`](../reference/configuration-file.md#scanmedia). For all four styles plus the back/spine covers:

    ```yaml
    scan:
        media:
            - box2d
            - box2d_back
            - box2d_side
            - box3d
            - physical
            - miximage
            - screenshot
            - manual
    ```

    `box2d` is always fetched regardless of the list, so you don't strictly need to list it, but keeping it explicit makes the list self-documenting (see the [full `scan.media` table](../reference/configuration-file.md#scanmedia) for every type, including fanart, title screens, marquees, bezels, and videos).

2. Re-fetch the art. Most styles come from ScreenScraper, which only pulls media types in `scan.media` during a scan. Run an **Update Metadata** scan on the platforms you want.

3. Set your **Boxart style** in the UI, and the cards should display the newly-downloaded art.

<!-- prettier-ignore -->
!!! note "Provider support varies"
    ScreenScraper is the richest source for `box3d`, `physical`, and `miximage`. If you want 3D boxes across your library, make sure ScreenScraper is [enabled](#screenscraper) and ranked in [`scan.priority.artwork`](#priority-and-conflict-resolution).

## Priority and conflict resolution

When multiple providers return different values for the same field, the winner is decided by `scan.priority.metadata` and `scan.priority.artwork` in `config.yml`. The current defaults and the full slug table live in [Configuration File → `scan.priority.metadata`](../reference/configuration-file.md#scanprioritymetadata).

A provider that isn't enabled is skipped wherever it sits in the list, so leaving all of them in place costs nothing.

A game's name, cover, screenshots and genres follow that order however many scans it took to match them, so an **Unmatched** or **Update** scan that adds a lower-ranked provider doesn't override a higher-ranked one. If you reorder the list, genres change on the next **Update** or **Complete** scan. Locked fields ignore the order and keep their value, and most fields lock when you edit them by hand (see [Locked Fields](../using/locked-fields.md)).

Reorder these lists to taste. For example, put `ss` first if you prefer ScreenScraper boxart, or move `hltb` up if you care about completion times more than descriptions (see the full [Configuration File reference](../reference/configuration-file.md) for everything `scan.priority` can do).
