# D8: Unprivileged daemon + polkit, separate kiosk user

Status: accepted (2026-09-23)

## Context
`mobrod` runs an HTTP server that is reachable on the LAN and on the hotspot. In the legacy image, `www-data` may sudo into scripts, and `modbros` has passwordless sudo.

## Decision
- `mobrod` runs as the unprivileged user `mobro`.
- polkit rules grant exactly what it needs: manage NetworkManager connections, reboot / power off via logind, set the timezone via timedated, set the hostname via hostnamed.
- Write access to the config file comes from group mount options.
- labwc + Chromium run as a separate user `kiosk`.
- No sudo.

## Alternatives considered
- **Root + systemd hardening:** simpler, but a bug in the network-facing HTTP server means root.
- **Unprivileged + sudo helper scripts:** familiar, but keeps Bash around, and sudoers is coarse.

## Consequences
- Binding port 80 needs `CAP_NET_BIND_SERVICE` via systemd, or a different port (PLAN.md Q3.5).
- Every privileged action must be available over D-Bus / polkit or through a narrowly scoped mechanism.
