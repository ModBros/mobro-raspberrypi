# D5: Go, single daemon `mobrod`

Status: accepted (2026-09-23)

## Context
The legacy runtime is spread over Bash (`mobro.sh`, `apply_new_config.sh`, helper scripts), PHP on lighttpd + php-fpm, and sudoers entries so the web server can run the scripts.

## Decision
Write one Go daemon, `mobrod`, that owns:
- the lifecycle / discovery state machine
- the HTTP server (status pages, wizard, API, screensavers)
- networking via NetworkManager over D-Bus
- system actions via systemd / logind / timedated over D-Bus
- browser control over the DevTools Protocol

Assets are embedded with `go:embed`. The binary is cross-compiled from Windows (`GOOS=linux GOARCH=arm64`).

## Alternatives considered
- **Python:** preinstalled and quick to write, but needs dependency / venv management in the image, uses more memory, and is weaker as a long-running daemon.
- **.NET:** runs on arm64 Linux but is heavier. Only worth it for a C#-heavy team.
- **Rust:** best footprint, slower to develop in.
- **Node:** too heavy for 512 MB devices.

## Consequences
- Bash remains only for image build hooks and small glue.
- lighttpd, php-fpm and the sudoers entries for `www-data` go away.
- Pi model detection and other logic that was duplicated between PHP and Bash exists once.
