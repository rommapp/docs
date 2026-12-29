---
title: Push-Pull Sync
description: Server-initiated save sync over SSH or a console's FTP server
---

# Push-Pull Sync

A device registered with `sync_mode: "push_pull"` doesn't call the sync API. Instead, the server connects to the device, lists the saves in its configured folders, and syncs them both ways. Handhelds and PCs are reached over SSH, and a PlayStation 3 or 4 over the FTP server its homebrew runs. Most companion apps sync over HTTPS with [Client API Tokens](client-api-tokens.md), so push-pull is for devices that can't run a companion app.

## Server settings

| Variable                    | Default                            | Description                                                                         |
| --------------------------- | ---------------------------------- | ----------------------------------------------------------------------------------- |
| `ENABLE_SYNC_PUSH_PULL`     | `false`                            | Run the push-pull task on a schedule                                                |
| `SYNC_PUSH_PULL_CRON`       | `*/30 * * * *`                     | When the scheduled task runs                                                        |
| `SYNC_SSH_KEYS_PATH`        | `$ROMM_BASE_PATH/sync/keys`        | Folder of private keys, one per SSH device                                          |
| `SYNC_SSH_KNOWN_HOSTS_PATH` | `$ROMM_BASE_PATH/sync/known_hosts` | The `known_hosts` file every SSH connection is checked against                      |
| `SYNC_CONSOLE_HOSTS`        |                                    | Comma-separated IPs or CIDR ranges consoles may be synced at (empty turns them off) |

`POST /api/sync/devices/{device_id}/push-pull` runs a sync for one device on demand, whether or not the schedule is on. A scheduled run skips a device that doesn't answer, such as a console that is switched off, without recording a failed session. When a sync started on demand can't reach the device, its session is marked as failed with the reason.

Device owners choose where their device syncs, so each transport has an admin-controlled allowlist: `known_hosts` for SSH and `SYNC_CONSOLE_HOSTS` for consoles. A destination that isn't listed is refused before any connection is opened.

Push-pull syncs run on their own `sync` queue. The Docker image starts a worker for it when `ENABLE_SYNC_PUSH_PULL` is on. If you run your own RQ workers, add one for that queue. Scheduled syncs don't run without it.

## What syncs

Each save on the device has its own slot, named after the save's file or folder:

- A save that changed on the device is filed as the slot's newest version, and older versions past `MAX_SAVES_PER_SLOT` are pruned. A save with no server copy yet is matched to a ROM on its platform and filed the same way.
- A newer server version is written to the device beside the save and then renamed over it, so a dropped connection never leaves a half-written save. An interrupted push is finished or undone on the next run.
- When a save changed on both sides, both copies are left alone and a conflict is reported to the owner.
- A save whose files haven't changed since the last sync isn't downloaded again.
- A save that a game rewrites while it is being read or replaced is left for the next run.
- A save deleted from the device after a sync isn't pushed back until the server has a newer version, as in [sync negotiation](device-sync-protocol.md#sync-negotiation).

Each run is recorded as a sync session and listed in `GET /api/sync/sessions`.

## SSH devices

### Host keys

A sync fails if the `known_hosts` file doesn't exist. A bare host entry only covers port 22, so list a device on any other port as `[host]:port`:

```text
handheld.local ssh-ed25519 AAAAC3Nza...
[192.168.1.50]:2222 ssh-ed25519 AAAAC3Nza...
```

`ssh-keyscan -p 2222 192.168.1.50` prints the line for a device in that form.

### Keys

A device signs in with the key at `<SYNC_SSH_KEYS_PATH>/<device_id>.pem` when one is mounted, and otherwise with the `ssh_password` from its config. A key path can't be set in the device's config, so a user can't point their device at a key mounted for someone else's device.

### Device config

The device's `sync_config`, set when it [registers](device-sync-protocol.md#registering-a-device) or with `PUT /api/devices/{device_id}`, says where to connect and which folders hold saves:

```json
{
    "ssh_host": "handheld.local",
    "ssh_port": 22,
    "ssh_username": "root",
    "save_directories": [
        {
            "platform_slug": "gba",
            "path": "/mnt/sdcard/saves/gba",
            "extension": ".srm"
        },
        {
            "platform_slug": "psp",
            "path": "/mnt/sdcard/PSP/SAVEDATA",
            "unit": "folder"
        }
    ]
}
```

`ssh_port` defaults to `22` and `ssh_username` to `root`. Each `save_directories` entry pairs an absolute remote folder with the platform folder name its saves belong to:

- `unit` is `file` (the default) when each file is a save, or `folder` when each subfolder is one save made up of all its files, such as a PSP save. A folder save is stored as a zip.
- `extension` (optional) limits a folder of `file` saves to one file type.
- `emulator` (optional) is the emulator the saves are filed under.

A save is matched to the ROM on its platform with the same file name, ignoring extensions. A folder save is matched by its folder name.

The config is checked when the device is registered or updated, and an invalid one is refused with a `400` that names the field.

## Consoles

A PlayStation 3 running [webMAN MOD](https://github.com/aldostools/webMAN-MOD) or a PlayStation 4 running [GoldHEN](https://github.com/GoldHEN/GoldHEN) can sync its saves over FTP. Users add their own consoles (see [Devices](../using/devices.md#consoles)), and each one needs:

- **IP address**: must be on the local network and inside `SYNC_CONSOLE_HOSTS`, for example `SYNC_CONSOLE_HOSTS=192.168.1.0/24`.
- **FTP port**: defaults to `21` on a PS3 and `2121` on a PS4.
- **User profile**: the profile whose saves sync, given as its folder name under `/dev_hdd0/home` on a PS3 or `/user/home` on a PS4.

`POST /api/devices/console-probe` checks that a console's FTP server answers and lists its user profiles. It requires the `devices.write` scope, and the console's address has to be in `SYNC_CONSOLE_HOSTS`.

Each save folder in the profile's `savedata/` is a slot, matched to a ROM by the title ID its name starts with. If no ROM has that title ID, the game's title is matched against ROM names instead. The title comes from the save's `PARAM.SFO` on a PS3, and from the installed game's metadata on a PS4, because PS4 saves are encrypted. An incomplete save folder is left for the next run.

Console saves are signed or sealed for one console and user profile, so they never move between consoles:

- A console is only sent versions it filed itself. A newer version from an emulator or another console stays on the server.
- A slot is never pushed to a console that doesn't have it.
- Once a console has filed saves, its console type and user profile can't be changed. Add another device for a different console or profile.

For the wire-level protocol, see [Device Sync Protocol](device-sync-protocol.md).
