# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Source for the official MoBro Raspberry Pi image: a kiosk client that finds the MoBro Windows desktop app on the LAN (port `42100`) and shows its UI fullscreen in Chromium.

The `next` branch is a **from-scratch rewrite (2.0.0)**. It has no application code yet. The legacy 12.x implementation (Bash + PHP/lighttpd + X11) lives on `master`. Read it there for reference, e.g. `git show master:service/mobro.sh`, but don't port it over as-is.

## Start here

- `PLAN.md` holds the scope, the target architecture, and steps 0–10. Each step has tasks, acceptance criteria and **open questions (Q\<step\>.\<n\>)**. Keep it up to date: tick off tasks, and move answered questions into the decisions table.
- `docs/decisions/` holds one short record per decision (D1, D2, …), with an index in its `README.md`. Never rewrite an accepted decision. Add a new record that supersedes it, and update the old one's status.

## Working rules

- **Don't make assumptions on design questions. Ask the maintainer.** Open questions in `PLAN.md` are decided when their step starts, not silently along the way. Challenge the status quo, and bring a recommendation with alternatives.
- Commit only locally unless told to push.
- Versioning is semver, starting at `2.0.0` (D16).

## Target stack (decided, see `docs/decisions/`)

- **Base system:** Raspberry Pi OS Trixie, arm64 only.
- **Supported models:** Pi 3 / 3+, Zero 2 W, Pi 4 / 400, Pi 5 / 500, and the matching Compute Modules (D9).
- **Image build:** rpi-image-gen (D2). It officially supports only native arm64 hosts, so images are built locally on a Pi 4, later a Pi 5 (D3, D18). Nothing is built on Windows except `mobrod`.
- **`mobrod`:** one Go daemon (D5). Cross-compiled on Windows with `GOOS=linux GOARCH=arm64`. It owns:
  - the lifecycle and discovery state machine
  - the HTTP server (status pages, wizard, API, screensavers), with assets embedded via `go:embed`
  - NetworkManager and systemd via D-Bus
  - Chromium control via the DevTools Protocol
- **Kiosk:** labwc (Wayland) + Chromium, running as a separate `kiosk` user (D4). Status screens are HTML pages served by `mobrod`, not images.
- **Privileges:** `mobrod` runs unprivileged as `mobro`. polkit grants exactly the privileged actions it needs. No sudo (D8).
- **Filesystem:**

  | Partition | Mode | Contents |
  |---|---|---|
  | FAT boot | read-only | `config.txt` and the MoBro config file |
  | root | permanently read-only, RAM overlay | OS and application |
  | ext4 `/data` | rw | state and logs |

  The config file on the boot partition is the single source of truth and is re-applied on every boot. Changes apply live where possible, and there's no overlay toggling (D6, D7).
- **Screens:** HDMI + official DSI only; SPI vendor screens are deferred (D10). Overclocking is dropped (D12). Updates are by reflashing (D11).

Planned repo layout (`PLAN.md` §3.6):

| Path | Contents |
|---|---|
| `image/` | rpi-image-gen config |
| `daemon/` | Go module |
| `daemon/web/` | embedded assets |
| `system/` | systemd, polkit and labwc config |
| `docs/` | decision records and reference docs |

## Compatibility contract with the MoBro desktop app (must not break)

Older desktop versions must keep working:
- **`/discover`:** `GET http://<ip>:42100/discover[?key=<key>]`. `200` means the key matches; `403` means MoBro is there but the key is wrong or missing.
  - Auto discovery sends the key and accepts **only `200`**. A `403` is someone else's MoBro.
  - Manual IP mode and the health check send no key and accept `200` or `403`.
- **Kiosk URL:** `http://<ip>:42100?version=<v>&uuid=<pi serial>&resolution=<WxH>&device=pi&name=<pi model>`. `uuid` is the `/proc/cpuinfo` serial in the legacy format. `name` is `/proc/device-tree/model` without the trailing NUL, with spaces sent as `%20` (not `+`).
- **Discovery order (auto mode):** last known host → mDNS (new, not yet in the desktop app) → ARP scan → subnet sweep. Manual mode tries only the configured IP.

Details are in `PLAN.md` §3.5.

## Development constraints

- Development happens on Windows with `core.autocrlf=false`, and `.gitattributes` forces LF. Everything runs on a Pi, and CRLF breaks shell scripts and config files there.
- Local checks available on Windows: `go build` / `go test` / `go vet` (once `daemon/` exists), `bash -n`, and `shellcheck` if installed. Anything touching hardware, NetworkManager, labwc or the image needs a Pi.
- Never put secrets (e.g. the wifi password) in logs or API output.
