# Spec Delta

## Purpose

Defines how the device finds the MoBro desktop app on the network, how it identifies itself to the app, and how it stays connected. It keeps the contract that existing desktop app versions rely on.

## ADDED Requirements

### Requirement: Manual discovery
In manual mode the device SHALL check only the configured IP, by sending `GET http://<ip>:42100/discover` without a key. A `200` or a `403` response SHALL count as found. No other host is tried.

#### Scenario: MoBro with a different key
- **WHEN** the mode is manual and the configured IP answers `/discover` with `403`
- **THEN** the device treats MoBro as found and shows it

#### Scenario: Nothing at the IP
- **WHEN** the mode is manual and the configured IP doesn't answer
- **THEN** the device shows "not found", keeps retrying that IP, and tries no other host

### Requirement: Key-checked auto discovery
In auto mode the device SHALL send `GET http://<candidate>:42100/discover?key=<key>` to each candidate. Only a `200` counts as found. A `403` means someone else's MoBro, and that host SHALL be skipped.

#### Scenario: Two MoBro instances on the LAN
- **WHEN** one PC answers `200` for the configured key and another answers `403`
- **THEN** the device connects to the PC that answered `200`

#### Scenario: Only a foreign MoBro
- **WHEN** the only MoBro on the network answers `403`
- **THEN** the device keeps searching and doesn't connect to it

### Requirement: Auto discovery order
In auto mode the device SHALL try the last host it was connected to first. Only if that host doesn't answer `200` SHALL it sweep the local subnet.

#### Scenario: Last host still there
- **WHEN** the last connected host answers `200` after a reboot
- **THEN** the device connects to it without sweeping the subnet

#### Scenario: PC changed its IP
- **WHEN** the last host doesn't answer and MoBro now runs at a different IP in the same subnet
- **THEN** the device finds it by sweeping and connects

### Requirement: Last host is remembered
When the device connects to a MoBro host, it SHALL store that host's IP on the data partition, so it survives reboots. It SHALL write only when the IP changes.

#### Scenario: Remembered across reboot
- **WHEN** the device connected to `192.168.1.20` and reboots
- **THEN** its first discovery request after boot goes to `192.168.1.20`

#### Scenario: No data partition
- **WHEN** the data partition can't be mounted
- **THEN** discovery still works, starting with the sweep in auto mode

### Requirement: Subnet sweep
The sweep SHALL cover every IPv4 subnet the device is connected to, except loopback and link-local. A subnet larger than /22 is limited to the /22 that contains the device's address. Each host SHALL be probed at most once per sweep, even if the device reaches its subnet over several interfaces. Hosts already in the kernel's neighbour table are tried first. With no MoBro present, a full /24 sweep SHALL finish within 15 seconds.

#### Scenario: Ethernet and wifi on the same subnet
- **WHEN** the device is connected to `192.168.1.0/24` over both ethernet and wifi
- **THEN** the sweep probes each host of that subnet once

#### Scenario: Sweep time on a /24
- **WHEN** the device sweeps a /24 that contains no MoBro
- **THEN** the sweep finishes within 15 seconds and discovery starts its next round

#### Scenario: Large subnet
- **WHEN** the device has the address `10.0.5.7/16`
- **THEN** the sweep covers `10.0.4.0/22` only

### Requirement: First match wins
When several hosts qualify as found in the same discovery round, the device SHALL connect to the first one that answered.

#### Scenario: Two qualifying hosts
- **WHEN** two PCs answer `200` for the configured key during a sweep
- **THEN** the device connects to whichever answered first and stops the sweep

### Requirement: Kiosk URL
When MoBro is found, the kiosk SHALL load `http://<ip>:42100/?version=<v>&uuid=<uuid>&resolution=<W>x<H>&device=pi&name=<model>`, with the parameters in that order:
- `version` is the image version.
- `resolution` is the screen size in pixels.
- `name` is the board model from `/proc/device-tree/model` without the trailing NUL. Spaces are encoded as `%20`, never `+`. Every value is percent-encoded.

#### Scenario: Pi 4 on a 1080p screen
- **WHEN** a Pi 4 with version `2.0.0`, serial `10000000abcdef12`, model `Raspberry Pi 4 Model B Rev 1.4` and a 1920x1080 screen finds MoBro at `192.168.1.20`
- **THEN** the browser requests `http://192.168.1.20:42100/?version=2.0.0&uuid=10000000abcdef12&resolution=1920x1080&device=pi&name=Raspberry%20Pi%204%20Model%20B%20Rev%201.4`

#### Scenario: Reserved characters in a value
- **WHEN** the model is `Board A+B & C=D`
- **THEN** the `name` parameter is `Board%20A%2BB%20%26%20C%3DD`

### Requirement: Version parameter identifies the image line
The `version` parameter SHALL always be exactly three numbers, `MAJOR.MINOR.PATCH`, with no suffix. The desktop app tells this image line from the legacy 12.x image, which sent two-part versions such as `12.3`, by this form.

#### Scenario: Version sent to MoBro
- **WHEN** an image built at version `2.1.3` finds MoBro
- **THEN** the `version` parameter in the kiosk URL is exactly `2.1.3`

### Requirement: No MoBro without a screen
While no screen is attached (screen size 0x0), the kiosk SHALL keep the status page and SHALL NOT load MoBro, so MoBro never receives a `0x0` resolution.

#### Scenario: Booted without a screen
- **WHEN** the device finds MoBro while no screen is attached
- **THEN** it stays on the status page until a screen is attached, then loads MoBro with that screen's resolution

### Requirement: Device UUID matches legacy
The `uuid` parameter SHALL be the board serial exactly as the legacy 12.x image sent it: the `Serial` value from `/proc/cpuinfo`, 16 lowercase hex digits. The desktop app keys per-device data by this value.

#### Scenario: Reflashed from 12.x
- **WHEN** a board that ran the 12.x image is reflashed with 2.0.0 and connects to the same MoBro desktop app
- **THEN** the app recognises it as the same device, and the `uuid` sent equals the one 12.x sent

### Requirement: Health check
While connected, the device SHALL check the connected host every 10 seconds with `GET /discover` without a key. `200` and `403` count as reachable. After 3 consecutive failed checks, the device SHALL treat the connection as lost.

#### Scenario: Short network drop
- **WHEN** one or two consecutive health checks fail and the next succeeds
- **THEN** MoBro stays on screen without reloading

#### Scenario: MoBro closed on the PC
- **WHEN** the MoBro desktop app is closed
- **THEN** within 45 seconds the status page shows that the connection was lost, and discovery starts again

### Requirement: Automatic reconnect
After a lost connection, the device SHALL keep running discovery (in auto mode starting with the last host, in manual mode the configured IP) until MoBro is found again, and SHALL then show it without user action.

#### Scenario: MoBro restarted
- **WHEN** MoBro is closed, the device shows "connection lost", and MoBro is started again on the same PC
- **THEN** the device shows MoBro again within 30 seconds of it answering `/discover`, whatever the subnet size and the number of connected interfaces

### Requirement: No reload while connected
While the connection is healthy, the device SHALL NOT reload or re-navigate the MoBro page. The exceptions are recovering a crashed or failed page (kiosk spec) and a change of the screen size, which reloads MoBro once with the new `resolution`.

#### Scenario: Long session
- **WHEN** the device has shown MoBro for an hour with every health check passing and the same screen
- **THEN** the page has been loaded exactly once

#### Scenario: Screen changed while MoBro is shown
- **WHEN** MoBro is shown on a 1280x720 screen, and that screen is replaced by a 1920x1080 screen
- **THEN** MoBro is loaded once with `resolution=1920x1080`

### Requirement: Time to MoBro after power-on
When MoBro is reachable and was the last connected host, the device SHALL show it within 60 seconds of power-on on a Pi 4 or Pi 5, and within 90 seconds on a Pi 3 or Zero 2 W.

#### Scenario: Cold boot to MoBro
- **WHEN** a Pi 4 that was connected to MoBro before is powered on while MoBro runs
- **THEN** MoBro is on screen within 60 seconds
