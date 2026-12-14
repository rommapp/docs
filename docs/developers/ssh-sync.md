---
title: Push-Pull Sync
description: Sync saves with devices RomM reaches itself, over SSH or a console's FTP server
---

# Push-Pull Sync

A device registered with `sync_mode: "push_pull"` doesn't call the sync API. RomM reaches it instead: the Push-Pull Device Sync task connects to the device, lists the saves in the folders its config names, and syncs them both ways. It reaches a handheld or PC over SSH, and a PlayStation 3 or 4 over the FTP server its homebrew runs. Most companion apps sync over HTTPS with [Client API Tokens](client-api-tokens.md), so push-pull is for devices that can't run one.

## Server settings

| Variable                    | Default                            | Description                                                                        |
| --------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------- |
| `ENABLE_SYNC_PUSH_PULL`     | `false`                            | Run the push-pull task on a schedule                                               |
| `SYNC_PUSH_PULL_CRON`       | `*/30 * * * *`                     | When the scheduled task runs                                                       |
| `SYNC_SSH_KEYS_PATH`        | `$ROMM_BASE_PATH/sync/keys`        | Folder of private keys, one per SSH device                                         |
| `SYNC_SSH_KNOWN_HOSTS_PATH` | `$ROMM_BASE_PATH/sync/known_hosts` | The `known_hosts` file every SSH connection is checked against                     |
| `SYNC_CONSOLE_HOSTS`        |                                    | Comma-separated IPs or CIDR ranges consoles may be synced at; empty turns them off |

`POST /api/sync/devices/{device_id}/push-pull` runs a sync for one device on demand, whether or not the schedule is on. A scheduled run skips a device that doesn't answer, such as a console that is switched off, without recording a failed session. A sync you start yourself fails its session instead, so you see why.

Device owners choose where their device syncs, so each transport has an admin-controlled allowlist: `known_hosts` for SSH and `SYNC_CONSOLE_HOSTS` for consoles. A destination that isn't listed is refused before any connection is opened.

## What syncs

Each save on the device is kept in a slot of its own, named after the save's file or folder:

- A save that changed on the device is filed as the slot's newest version, and older versions past `MAX_SAVES_PER_SLOT` are pruned. A save on the device with no server copy yet is matched to a ROM on its platform and filed the same way.
- A newer server version is written to the device beside the save and then renamed over it, so a dropped connection never leaves a half-written save. An interrupted push is finished or undone on the next run.
- When both sides changed, both are left alone and a conflict is reported to the owner.
- A save whose files haven't changed since the last sync isn't downloaded again, and a save the game rewrites while RomM reads or replaces it is left for the next run.
- A slot the device synced before and no longer has was deleted there, so it isn't pushed back until the server has a newer version of it, the same way [sync negotiation](device-sync-protocol.md#sync-negotiation) treats a save an app deleted.

Each run is recorded as a sync session, so it shows in `GET /api/sync/sessions` like any other.

## SSH devices

### Host keys

The `known_hosts` file is also the list of hosts RomM is allowed to connect to, and a sync fails if the file doesn't exist. A bare host entry only covers port 22, so list a device on any other port as `[host]:port`:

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

- `unit` is `file` (the default), where each file is a save, or `folder`, where each subfolder is one save made of every file in it, such as a PSP save. A folder save is stored as a zip.
- `extension` limits a `file` folder to one file type.
- `emulator` optionally names the emulator the saves are filed under.

A save matches the ROM on its platform whose file name, without its extension, is the save's name. The config is checked when the device is registered or updated, and an invalid one is refused with a 400 that names the field.

## Consoles

A PlayStation 3 running [webMAN MOD](https://github.com/aldostools/webMAN-MOD) or a PlayStation 4 running [GoldHEN](https://github.com/GoldHEN/GoldHEN) serves its files over FTP, which RomM uses to sync its saves. A user adds one from their [devices](../using/devices.md) page with **Add console**: the console's IP address, its FTP port (21 on a PS3 and 2121 on a PS4 by default) and the user profile whose saves sync, which is the profile's folder name under `/dev_hdd0/home` on a PS3 or `/user/home` on a PS4.

The address must be on the local network and inside `SYNC_CONSOLE_HOSTS`, for example `SYNC_CONSOLE_HOSTS=192.168.1.0/24`. While the variable is empty no console can be added or synced.

Each folder of the profile's `savedata/` is a slot. It belongs to the ROM whose title ID the folder name starts with, or else to the ROM whose name matches the title in the save's `PARAM.SFO` (on a PS4, whose saves are encrypted, the installed game's metadata). A folder the game is still writing is left for the next run.

Console saves are signed or sealed for one console and user profile, so they never move between consoles:

- Only versions this console filed are pushed back to it. A newer version from an emulator or another console stays on the server.
- A slot is never pushed to a console that doesn't have it.
- Once a console has filed saves, its console type and user profile can't be changed. Add another device for a different console or profile.

For the wire-level protocol, see [Device Sync Protocol](device-sync-protocol.md).
