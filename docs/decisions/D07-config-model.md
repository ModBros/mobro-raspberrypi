# D7: Config file is the source of truth, applied on every boot

Status: accepted (2026-09-23)

## Context
A legacy config change goes: copy to `/mobro`, disable the overlay, reboot, apply, re-enable the overlay, reboot again.

## Decision
The config file on the boot partition is the single source of truth. On every boot, `mobrod` reads it and applies it into the RAM layer: timezone, hostname, NetworkManager connections, display settings. At runtime, changes are applied live where possible, and a reboot is required only for settings that touch `config.txt`.

## Consequences
- No overlay toggling, and no double reboot.
- Every setting must be re-applicable idempotently at boot.
- A hand-edited, invalid file must lead to a readable on-screen error, not a black screen.
