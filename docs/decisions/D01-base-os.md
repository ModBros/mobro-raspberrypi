# D1: Raspberry Pi OS Trixie, arm64, Lite base

Status: accepted (2026-09-23)

## Context
The legacy image is built on an old Raspberry Pi OS release and doesn't support the Pi 5. Much of what it relies on has since changed or disappeared:
- `tvservice` doesn't exist on the Pi 5
- `/boot` moved to `/boot/firmware`
- NetworkManager replaced `wpa_supplicant` + dhcpcd
- the display stack moved to KMS / Wayland

## Decision
Base the image on the current Raspberry Pi OS (Debian Trixie), 64-bit, starting from the minimal / Lite package set.

## Alternatives considered
- **Plain Debian:** loses Raspberry Pi's firmware, kernel and tooling integration.
- **Staying on an older release:** no Pi 5 support, and a shrinking support window.

## Consequences
- None of the legacy scripts carry over as-is. Networking, display and boot config handling are rebuilt (see D5).
- Trixie ships cloud-init for first-boot customisation, which interacts with the read-only root (PLAN.md Q2.5).
