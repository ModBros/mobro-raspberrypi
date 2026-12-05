# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Source for the official MoBro Raspberry Pi image: a kiosk client that finds the MoBro Windows desktop app on the LAN (port `42100`) and shows its UI fullscreen in Chromium.

The `rewrite` branch is a **from-scratch rewrite (2.0.0)**. It has no application code yet. The legacy 12.x implementation (Bash + PHP/lighttpd + X11) lives on `master`. Read it there for reference, e.g. `git show master:service/mobro.sh`, but don't port it over as-is.

## Start here

- `openspec/` holds the plan: `specs/` say what the system does, and `changes/` hold the proposed changes (proposal, design, specs, tasks). Decisions and their reasons live in each change's `design.md`. There are no separate decision records.
- The foundational decisions (stack, privileges, filesystem, scope), with reasons and rejected alternatives, are in the `base-image` change's `design.md`, section Foundations. After archiving it's under `openspec/changes/archive/`. A short form is in `openspec/config.yaml`. A change that revisits a foundation says so in its proposal and design.
- `docs/roadmap.md` lists the changes still to be proposed, with their open questions **(Q\<step\>.\<n\>, numbered as in `PLAN.md` at commit `6cf3c6f`)**. Remove a change's section when it's proposed, and an open question when a change answers it.

## Working rules

- **Don't make assumptions on design questions. Ask the maintainer.** Open questions in the roadmap are decided when their change is proposed, not silently along the way. Challenge the status quo, and bring a recommendation with alternatives.
- Commit only locally unless told to push.
- Versioning is semver, starting at `2.0.0`, tags `v2.0.0`. The version is always exactly `MAJOR.MINOR.PATCH` with no suffix: the desktop app tells 2.x from legacy 12.x by that form.

## Target stack (decided, see Foundations in the `base-image` design)

- **Base system:** Raspberry Pi OS Trixie, arm64 only.
- **Supported models:** Pi 3 / 3+, Zero 2 W, Pi 4 / 400, Pi 5 / 500, and the matching Compute Modules.
- **Image build:** rpi-image-gen. It officially supports only native arm64 hosts, so images are built locally on a Pi 4, later a Pi 5. Nothing is built on Windows except `mobrod` for the dev loop. Release images compile `mobrod` on the build host.
- **`mobrod`:** one Go daemon. Cross-compiled on Windows with `GOOS=linux GOARCH=arm64`. It owns:
  - the lifecycle and discovery state machine
  - the HTTP server (status pages, wizard, API, screensavers), with assets embedded via `go:embed`
  - NetworkManager and systemd via D-Bus
  - Chromium control via the DevTools Protocol
- **Kiosk:** labwc (Wayland) + Chromium, running as a separate `kiosk` user. Status screens are HTML pages served by `mobrod`, not images.
- **Privileges:** `mobrod` runs unprivileged as `mobro`, with no capabilities. Privileged work happens only in narrow mechanisms: a root oneshot at boot (`mobrod apply`), and polkit rules or polkit-started root helpers at runtime. No service uses sudo. Only the developer-mode `dev` login has sudo.
- **Filesystem:**

  | Partition | Mode | Contents |
  |---|---|---|
  | FAT boot | read-only | `config.txt` and the MoBro config file |
  | root | permanently read-only, RAM overlay | OS and application |
  | ext4 `/data` | rw | state and logs |

  The config file on the boot partition is the single source of truth and is re-applied on every boot. Changes apply live where possible, and there's no overlay toggling.
- **Screens:** HDMI + official DSI only; SPI vendor screens are deferred. Overclocking is dropped. Updates are by reflashing.

Planned repo layout:

| Path | Contents |
|---|---|
| `image/` | rpi-image-gen config |
| `daemon/` | Go module |
| `daemon/web/` | embedded assets |
| `system/` | systemd, polkit and labwc config |
| `docs/` | roadmap and reference docs |

## Compatibility contract with the MoBro desktop app (must not break)

Older desktop versions must keep working:
- **`/discover`:** `GET http://<ip>:42100/discover[?key=<key>]`. `200` means the key matches; `403` means MoBro is there but the key is wrong or missing.
  - Auto discovery sends the key and accepts **only `200`**. A `403` is someone else's MoBro.
  - Manual IP mode and the health check send no key and accept `200` or `403`.
- **Kiosk URL:** `http://<ip>:42100?version=<v>&uuid=<pi serial>&resolution=<WxH>&device=pi&name=<pi model>`. `version` is always `MAJOR.MINOR.PATCH`; the app only displays it and recognises the 2.x line by its three parts (legacy sent `12.3`). `uuid` is the `/proc/cpuinfo` serial in the legacy format. `name` is `/proc/device-tree/model` without the trailing NUL, with spaces sent as `%20` (not `+`).
- **Discovery order (auto mode):** last known host → mDNS (from `mdns-discovery`, not yet in the desktop app) → subnet sweep, with hosts from the kernel's neighbour table first. Manual mode tries only the configured IP.

Details are in the `mobro-client` spec: `openspec/changes/config-and-discovery/specs/mobro-client/spec.md`, after archiving `openspec/specs/mobro-client/spec.md`.

## Development constraints

- Development happens on Windows with `core.autocrlf=false`, and `.gitattributes` forces LF. Everything runs on a Pi, and CRLF breaks shell scripts and config files there.
- Local checks available on Windows: `go build` / `go test` / `go vet` (once `daemon/` exists), `bash -n`, and `shellcheck` if installed. Anything touching hardware, NetworkManager, labwc or the image needs a Pi.
- Never put secrets (e.g. the wifi password) in logs or API output.
