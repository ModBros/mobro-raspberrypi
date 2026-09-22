# D6: Read-only root, config on boot partition, ext4 `/data`

Status: accepted (2026-09-23)

## Context
The legacy image keeps the root on OverlayFS but toggles it off for every config change, which takes two reboots. It stores state on a separate `/mobro` partition.

## Decision

| Partition | FS | Mount | Mode | Contents |
|---|---|---|---|---|
| boot | FAT32 | `/boot/firmware` | ro; remounted rw briefly by `mobrod` to save | firmware, `config.txt`, `cmdline.txt`, MoBro config file |
| root | ext4 | `/` | permanently read-only + RAM overlay | OS and application |
| data | ext4 (small) | `/data` | rw | last connected host, persisted logs, runtime state |

A developer mode (a flag on the boot partition) boots with a writable root for development.

## Alternatives considered
- **Everything on the boot partition:** simpler layout, but frequent writes such as logs would go to FAT, which is fragile on power loss.
- **No persistent state:** last host and logs lost at every reboot.

## Consequences
- The config file can be edited from Windows before first boot.
- Writes to FAT must be rare and safe (temp file, fsync, rename).
- The mechanism for the read-only root is still open (PLAN.md Q1.2).
