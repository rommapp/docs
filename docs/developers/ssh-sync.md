---
title: SSH Sync
description: Configure SSH key-based push/pull sync
---

# SSH Sync

A device registered with `sync_mode: "push_pull"` doesn't call the sync API itself. Instead, the Push-Pull Device Sync task connects to it over SSH, lists the save folders its config names, and copies saves in whichever direction is newer. Most companion apps sync over HTTPS with [Client API Tokens](client-api-tokens.md) instead, so push-pull is for devices that can only run an SSH server.

## Server settings

| Variable                    | Default                            | Description                                                |
| --------------------------- | ---------------------------------- | ---------------------------------------------------------- |
| `ENABLE_SYNC_PUSH_PULL`     | `false`                            | Run the push-pull task on a schedule                       |
| `SYNC_PUSH_PULL_CRON`       | `*/30 * * * *`                     | When the scheduled task runs                               |
| `SYNC_SSH_KEYS_PATH`        | `$ROMM_BASE_PATH/sync/keys`        | Folder of private keys, one per device                     |
| `SYNC_SSH_KNOWN_HOSTS_PATH` | `$ROMM_BASE_PATH/sync/known_hosts` | The `known_hosts` file every connection is checked against |

`POST /api/sync/devices/{device_id}/push-pull` runs a sync for one device on demand, whether or not the schedule is on.

### Host keys

The `known_hosts` file is also the list of hosts RomM is allowed to connect to. Device owners choose the host their device syncs with, so a host that isn't listed is refused before any connection is opened, and a sync fails if the file doesn't exist. A bare host entry only covers port 22, so list a device on any other port as `[host]:port`:

```text
handheld.local ssh-ed25519 AAAAC3Nza...
[192.168.1.50]:2222 ssh-ed25519 AAAAC3Nza...
```

`ssh-keyscan -p 2222 192.168.1.50` prints the line for a device in that form.

### Keys

A device signs in with the key at `<SYNC_SSH_KEYS_PATH>/<device_id>.pem` when one is mounted, and otherwise with the `ssh_password` from its config. A key path in the device's config is ignored, so a user can't point their device at a key mounted for someone else's.

## Device config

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
            "extension": ".sav"
        }
    ]
}
```

`ssh_port` defaults to `22` and `ssh_username` to `root`. Each `save_directories` entry pairs a remote folder with the platform folder name its saves belong to, and `extension` optionally limits it to one file type.

## What syncs

A remote save pairs with the owner's slotted server save of the same file name on that platform, and the newer side wins, the same way [sync negotiation](device-sync-protocol.md#sync-negotiation) decides. When both sides changed, the save is left alone and a conflict is reported to the owner. Server saves missing from the device are pushed to the folder configured for their platform. A save a [snapshot](device-sync-protocol.md#channels-and-snapshots) holds is never overwritten from the device, which reports a conflict instead.

Each run is recorded as a sync session, so it shows in `GET /api/sync/sessions` like any other.

For the wire-level protocol, see [Device Sync Protocol](device-sync-protocol.md).
