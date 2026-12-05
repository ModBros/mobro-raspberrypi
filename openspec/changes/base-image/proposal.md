# Proposal

## Why

The legacy 12.x image was set up by hand on an old Raspberry Pi OS release. It can't be rebuilt reproducibly, doesn't support the Pi 5, and toggles its overlay filesystem with double reboots for every change. The 2.0.0 rewrite (its foundational decisions are listed in this change's `design.md`) needs a foundation first: a reproducible image on Raspberry Pi OS Trixie that boots into a kiosk on every supported board, with the final partition layout and a read-only root. Everything else (config, discovery, wizard, API, screensavers) builds on top of it.

## What Changes

- A one-command image build on a native arm64 build host (rpi-image-gen) that produces a versioned `.img` for 64-bit Pis. The version starts at `2.0.0` and is always exactly `MAJOR.MINOR.PATCH`, which is how the desktop app tells it from the legacy 12.x image.
- A fixed MBR partition layout: FAT boot, ext4 root, small ext4 `/data`.
- A permanently read-only root with a RAM overlay. `/boot/firmware` is mounted read-only, `/data` read-write.
- A per-device identity derived from the board serial: stable `machine-id` and fixed hostname `mobro-<last 4 hex digits of serial>` (not configurable), available before networking starts and resolvable locally.
- Developer mode, switched on by a flag file on the boot partition: writable root, `mobrod` not started, and SSH login for the user `dev`, with the keys and optional password listed in that file. An `overlay=on` line in that file gives test mode instead: normal operation plus the SSH login, so normal-operation behaviour can be checked from a shell. Release mode has no SSH and no login prompt, and the image never contains a default password.
- A kiosk: labwc + Chromium as the unprivileged `kiosk` user, fullscreen on HDMI, no blanking, no cursor, restarted after a crash. Keyboard, mouse and touch input reach the page, so dashboard actions work, but open no browser or compositor UI.
- `config.txt` keeps the Raspberry Pi OS default (DSI auto-detection, Compute Module USB, stock clocks) and adds only MoBro's lines. It shows a local placeholder status page served by a minimal `mobrod` skeleton.
- A clean boot: no rainbow screen, console text or login prompt between power-on and the first kiosk frame.
- Unattended recovery: a hardware watchdog, a restarting daemon, network retries that never give up, a `/data` that fsck repairs where it can, a boot that survives a broken `/data`, and a kiosk that survives a boot without a screen.
- Network time (`systemd-timesyncd`), because the Pis have no battery-backed clock.
- A minimal system: locale `C.UTF-8`, Bluetooth off, and only the services the image needs.
- Bounded RAM use, measured on the Zero 2 W (512 MB), with the status page for 24 hours and with a MoBro dashboard loaded by hand for a few hours.

Out of scope, each handled by a later change:
- the config file and applying it, wifi, MoBro discovery and showing MoBro (`config-and-discovery`)
- mDNS discovery, writing the config from the device, the hotspot and setup wizard, rotation / DSI / multiple screens, the device API, screensavers, release packaging (compression, checksums, Imager list)

## Capabilities

### New Capabilities
- `image-build`: how the image is built: build command and host, versioned output, partition layout, package set, and what must never be baked into the image.
- `system-runtime`: how the built system behaves on the device: supported boards, read-only root, persistent `/data`, device identity, developer mode, login policy, clean boot, network time, unattended recovery and memory bounds.
- `kiosk`: the fullscreen browser on the local display: what it shows, how it runs, and how it recovers.

### Modified Capabilities
(none, there are no existing specs)

## Impact

- New top-level directories: `image/` (rpi-image-gen config and layer), `daemon/` (Go module with the `mobrod` skeleton), `system/` (systemd units, labwc config, NetworkManager and journald config, two initramfs scripts).
- New files: `VERSION`, `Makefile`, `docs/build.md`, `docs/development.md`, `docs/testing.md`.
- Hardware: a Pi 4 build host with Pi OS Trixie arm64. Testing on the Pi 3, Zero 2 W and Pi 4; the Pi 5 and Compute Modules are checked when available. A micro-USB OTG ethernet adapter for the Zero 2 W, which has no ethernet port and no wifi config in this change, and a USB keyboard and mouse for the input checks.
