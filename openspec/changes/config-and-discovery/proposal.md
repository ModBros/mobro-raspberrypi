# Proposal

## Why

After `base-image`, the device boots to a placeholder page and does nothing else. To replace the legacy 12.x image for users who prepare their SD card on a PC, the device has to:
- take its settings from a file the user edits on the boot partition
- connect to the network
- find the MoBro desktop app and show it, reconnecting when the PC goes away

It has to do this without breaking older desktop app versions, which rely on the legacy `/discover` and kiosk URL behaviour. This change delivers the first usable 2.0.0 image, configured only from that file. The hotspot and the setup wizard come later.

## What Changes

- A config file `/boot/firmware/mobro.toml` (TOML), editable in Notepad. The image ships it with every option commented. The device reads it on every boot, applies it before networking starts, and never writes it.
- Settings: wifi (SSID, password, hidden), wifi country, timezone, discovery (mode, key, IP) and persistent logging.
- Compared with legacy `mobro_config`:
  - `network_mode` is dropped: ethernet and wifi are both used when available, and ethernet is preferred. Its `usb` value (USB gadget networking) is deferred to a later change, `usb-gadget`.
  - `mobro_configtxt` (custom `config.txt` lines) is dropped: users edit `config.txt` directly.
  - The wifi password stays in plain text in the file, as in legacy, and is protected on the device by file permissions.
  - `network_wpa` is dropped: the security type is detected.
  - The display, overclocking and overlay settings are dropped or moved to later changes. **BREAKING:** the legacy file format and keys are not read.
- An invalid file never leads to a black screen. The device shows the errors on screen and runs with the defaults.
- MoBro discovery with the legacy contract:
  - **manual mode:** only the configured IP; `200` or `403` count as found.
  - **auto mode:** only a `200` to `/discover?key=<key>` counts. The device tries the last known host first, then sweeps the local subnet concurrently.
- The kiosk shows MoBro at the legacy URL format, with `uuid` byte-for-byte identical to legacy. The desktop app keys per-device data by `uuid`, so a Pi reflashed from 12.x must show up as the same device.
- A health check, "connection lost" status, and automatic reconnect.
- The status page shows the device's state (waiting for network, searching, connected, lost, config error) with IP, hostname, SSID and version, and says when the data partition isn't available.
- The kiosk switches between the status page and MoBro without restarting the browser, and recovers from failed loads, crashed tabs and a screen attached after boot.

Out of scope:
- mDNS (`mdns-discovery`)
- the device writing the config, live apply and rollback (`config-write`)
- the hotspot and wizard (`setup-wizard`)
- rotation and screen settings (`display`)
- the screensaver (`screensavers`)

## Capabilities

### New Capabilities
- `device-config`: the config file: location, format, settings and defaults, validation and error reporting, applying it at boot, and protecting its secrets.
- `mobro-client`: finding the MoBro desktop app and staying connected to it: discovery modes, the `/discover` contract, the kiosk URL and device identity sent to the app, health checks and reconnect.

### Modified Capabilities
- `kiosk` (introduced by `base-image`): new requirements for what the status page shows, switching between the status page and MoBro without a browser restart, keeping browser control local, restoring MoBro after a browser or tab crash, and bounded memory with MoBro shown. These are added requirements only; `base-image` must be archived first.

## Impact

- `daemon/`: config package, `mobrod apply` subcommand, discovery and health loop, Chromium control over the DevTools Protocol, status page and state endpoint, a fake MoBro server for tests.
- `system/`:
  - `mobro-apply.service` (root oneshot before NetworkManager, after `/data`, which it prepares)
  - changed mount options for `/boot/firmware` (the config contains the wifi password)
  - `mobrod.service` runs `mobrod run`, is ordered after `/data`, and may write `/data/mobro`
  - `systemd-rfkill` masked
  - Chromium flags for local remote debugging
- `image/`: ships the default `mobro.toml` on the boot partition.
- New docs: `docs/config.md`. `docs/testing.md` gains this change's checks.
- Depends on the MoBro desktop app's existing `/discover` endpoint and kiosk URL handling. No change on the app side is needed. The app only displays `version`, and will tell this image line from legacy 12.x by its three-part `MAJOR.MINOR.PATCH` form. Nothing calls the legacy port-80 API (PLAN.md Q3.6 and Q3.10, answered in design.md).
- Packages: adds `wpasupplicant`, `iw`, `rfkill` and `wireless-regdb`.
