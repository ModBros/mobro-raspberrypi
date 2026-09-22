# MoBro Raspberry Pi image — overhaul plan

Status: **step 0 in progress** on branch `next`. This document is updated as decisions are made and steps are completed.

## 1. Goal and scope

Rebuild the MoBro Raspberry Pi image from scratch on current Raspberry Pi OS, with Pi 5 support, a reproducible image build and a modern, maintainable codebase.

The product promise stays the same: flash the image, power on, and the Pi finds the MoBro desktop app on the LAN and shows it fullscreen. The screen should just work, with as little user fiddling as possible.

### In scope
- One 64-bit image: Pi 3 / 3+, Zero 2 W, Pi 4 / 400, Pi 5 / 500, and the matching Compute Modules.
- Screens: HDMI and official Raspberry Pi DSI displays. These are fully supported and tested.
- Discovery via mDNS, with a fallback to the current mechanism (last host → ARP scan → /24 sweep) for older MoBro desktop versions.
- Pre-configuration before first boot by editing a file on the SD card from Windows.
- Setup wizard over a hotspot / captive portal, and over the LAN.
- A metrics REST API.
- Screensavers.

### Out of scope (for now)
- **Pi 1, Pi 2, Zero, Zero W.** The current image stays downloadable as the legacy build for these boards.
- **Overclocking.** Dropped.
- **GoodTFT / Waveshare SPI screens.** A possible later addition, only as "unsupported, may not work" (see step 7b).
- **In-place updates.** Reflashing is the update path.
- **CI builds.** Builds are local only; CI can come later.

## 2. Decisions

| # | Topic | Decision | Status |
|---|---|---|---|
| D1 | Base OS | Raspberry Pi OS **Trixie**, arm64, Lite base | decided |
| D2 | Image build | **rpi-image-gen**, starting with a short spike; fall back to pi-gen if it gets in the way | decided |
| D3 | Build location | Local builds only; CI later | decided |
| D4 | Display stack | **labwc** (Wayland) + **Chromium** in kiosk mode | decided |
| D5 | Main language | **Go**: one daemon (`mobrod`) replaces `mobro.sh`, lighttpd/PHP, the wizard, the API and most scripts | decided |
| D6 | Filesystem | Root is **permanently read-only** (overlay/RAM). Config file on the FAT boot partition. Small ext4 `/data` partition for state and logs | decided |
| D7 | Config model | The config file on the boot partition is the **single source of truth** and is applied on **every boot**. No more overlay toggling or double reboots | decided |
| D8 | Privileges | `mobrod` runs as an unprivileged user; **polkit** rules grant exactly what it needs; Chromium runs as a separate kiosk user; no sudo | decided |
| D9 | Supported models | 64-bit only (see scope) | decided |
| D10 | Supported screens | HDMI + official DSI; SPI vendor scripts later and unsupported | decided |
| D11 | Updates | Reflash | decided |
| D12 | Overclocking | Dropped | decided |
| D13 | Repository | Same repo. Tag the current state as the last legacy release, rebuild from scratch on a long-lived branch, merge to `master` when ready | decided |
| D14 | Plan format | This file (`PLAN.md`) | decided |
| D15 | Test hardware | Pi 3, Pi 4 and Zero 2 W on hand; **Pi 5 + official DSI display to be bought** | decided |
| D16 | Versioning | Semantic versioning, starting at **2.0.0** | decided |
| D17 | Rewrite branch | `next` (not `v2`: a legacy tag with that name already exists) | decided |
| D18 | Build host | **Pi 4** running Pi OS arm64 for now; move to the Pi 5 once it arrives | decided |

Open questions are listed in the step they belong to. They get decided when that step starts, not before. When a question is answered, its decision row names the question it came from, e.g. "(was Q2.1)".

## 3. Target architecture

### 3.1 Partitions and filesystems

| Partition | FS | Mounted at | Mode | Contents |
|---|---|---|---|---|
| boot | FAT32 | `/boot/firmware` | ro by default; `mobrod` remounts rw briefly to save | firmware, kernel, `config.txt`, `cmdline.txt`, **MoBro config file** |
| root | ext4 | `/` | read-only + RAM overlay | OS, `mobrod`, Chromium, labwc |
| data | ext4 (small, e.g. 64–256 MB) | `/data` | rw | last connected host, persisted logs, other runtime state |

The config file lives on FAT so it can be edited from Windows. Frequent writes, such as logs, go to ext4 because FAT is fragile when power is lost.

### 3.2 Processes and users

| Unit | User | Role |
|---|---|---|
| `mobrod.service` | `mobro` (unprivileged) | lifecycle state machine, discovery, network via NetworkManager D-Bus, HTTP server (status pages, wizard, API, screensavers), browser control |
| `kiosk.service` | `kiosk` | labwc + Chromium on the local display, started directly on a TTY (no display manager) |
| NetworkManager, systemd-timesyncd, avahi-daemon | system | networking, time, mDNS |

polkit rules let `mobro` manage NetworkManager connections, reboot and power off via logind, set the timezone via timedated, and set the hostname via hostnamed.

### 3.3 Boot flow (target)

1. Firmware boots and the root is mounted read-only with the RAM overlay.
2. `mobrod` starts:
   1. It reads and validates the config from the boot partition.
   2. It applies the config into the RAM layer: timezone, hostname, wifi country, NetworkManager connections, and display rotation (from step 7). Hostname and wifi country must be in place **before** NetworkManager and avahi-daemon start. Otherwise the Pi briefly announces the default name over mDNS, and wifi may come up with the wrong regulatory domain. So this part of the apply probably runs as a separate early-boot oneshot (see Q3.8).
3. `kiosk.service` starts labwc + Chromium on a local status page served by `mobrod` ("starting…").
4. Network:
   - Ethernet, or wifi from the config.
   - If neither works, a hotspot + captive portal serves the wizard.
5. Discovery, depending on the discovery mode (contract in 3.5):
   - **auto:** last host → mDNS → ARP scan → subnet sweep
   - **manual:** only the configured IP, with no fallback

   The status page shows progress.
6. Connected: Chromium navigates to the MoBro URL (contract in 3.5).
7. Monitor loop: health checks, reconnect, and the screensaver after the configured delay.

### 3.4 Browser control

The old flow killed and relaunched `feh` or Chromium for every screen change. The new flow has Chromium run **once**. `mobrod` switches pages over the **Chrome DevTools Protocol**, with the debugging port bound to localhost only.

Chromium runs as `kiosk` under `kiosk.service`, so `mobrod` (as `mobro`) can't kill or restart it directly. Who restarts Chromium after a crash is open (Q1.6).

The debugging port is reachable by every local user, and Chromium also loads content `mobrod` doesn't control (custom screensaver URLs, Unsplash). So the image should have no other interactive users besides the developer-mode login, and Chromium should restrict which origins may connect to the debugging port (`--remote-allow-origins`).

Status screens (starting, searching, not found, hotspot instructions, errors) become HTML pages served by `mobrod`, replacing the PNGs in `resources/`. That gives smooth transitions and allows dynamic content such as the IP, SSID, QR code or discovery progress.

### 3.5 Compatibility contract with the MoBro desktop app (must not break)

- **`/discover` endpoint:** `GET http://<ip>:42100/discover[?key=<key>]`. `200` means the key matches, and `403` means MoBro is there but the key is wrong or missing. How the legacy client (`mobro.sh`) uses it:

  | Use | Request | Accepted as found / reachable |
  |---|---|---|
  | Auto discovery (last host, ARP, sweep) | `/discover?key=<key>` | **`200` only.** A `403` is someone else's MoBro and must be skipped. |
  | Manual IP mode (`discovery_mode=manual`) | `/discover` (no key) | `200` or `403` |
  | Health check of the connected host | `/discover` (no key) | `200` or `403` |

- **Kiosk URL:** `http://<ip>:42100?version=<v>&uuid=<pi serial>&resolution=<WxH>&device=pi&name=<pi model>`. Legacy details to reproduce exactly:
  - `uuid`: the `Serial` value from `/proc/cpuinfo` (16 hex digits). Keep the same format, so that a Pi reflashed from 12.x shows up as the same device (see Q3.7).
  - `name`: `/proc/device-tree/model`, e.g. `Raspberry Pi 4 Model B Rev 1.4`. Strip the trailing NUL. Legacy passes it unencoded, and Chromium sends the spaces as `%20`. Encode it the same way. Go's `url.Values.Encode` would produce `+`.
  - `resolution`: the screen size after rotation, in pixels (legacy: `xdpyinfo` dimensions).
- **New (desktop app side):** an mDNS service advertisement, defined in step 3.
- **Open (Q3.6):** the `version` parameter changes from `12.3` to `2.0.0`. Check whether the desktop app parses or compares this value, e.g. for feature gating or an "outdated image" warning. If it does, `2.0.0` could be treated as older than `12.3`.
- **Open (Q3.10):** the other direction. Does the desktop app, or any known third-party tool, call the Pi's legacy HTTP API (`web/api/*` on port 80)? If so, those endpoints are part of this contract too, and step 8 must keep them.

### 3.6 Proposed repo layout (on the rewrite branch)

```
image/            rpi-image-gen config, layers, hooks
daemon/           Go module: cmd/mobrod, internal/...
daemon/web/       embedded assets: status pages, wizard, screensavers, API docs
system/           systemd units, polkit rules, labwc/kanshi config, sysctl, etc.
docs/             decision records, config reference, API reference
PLAN.md  README.md  CHANGELOG.md  LICENSE
```

`mobrod` is cross-compiled on Windows (`GOOS=linux GOARCH=arm64`). The image build pulls in the compiled binary.

## 4. Legacy feature mapping

| Legacy feature / file | Fate |
|---|---|
| `service/mobro.sh` | Rewritten as `mobrod` (steps 3–5) |
| `scripts/apply_new_config.sh` | Replaced by apply-at-boot + live apply in `mobrod` (steps 3, 4) |
| `scripts/fsmount.sh`, OverlayFS toggling, `/mobro` partition | Replaced by the permanent read-only root, `/data` and developer mode (step 1) |
| lighttpd + php-fpm, `web/mobro/wizard.php`, `save.php` | Replaced by `mobrod` HTTP + new wizard (step 6) |
| `web/api/*` | Rebuilt in `mobrod` (step 8) |
| `web/screensavers/*` | Redone (step 9) |
| `resources/*.png` status images, `feh` | HTML status pages (step 3) |
| `create_ap` hotspot | NetworkManager hotspot + captive portal (step 5) |
| `wpa_supplicant` config, `iwlist` scans | NetworkManager via D-Bus (steps 3, 5) |
| `tvservice`, `xdpyinfo`, X11, matchbox | labwc / Wayland tooling (steps 1, 7) |
| Overclocking (`getOverClocks`, `overclock()`) | Dropped |
| Custom `config.txt` lines (`/tmp/mobro_configtxt`) | Probably dropped: users can edit `config.txt` directly on the FAT partition (confirm in step 2) |
| Display driver scripts (GoodTFT/Waveshare) | Deferred, unsupported (step 7b) |
| `splashscreen.service` (`fbi` splash image) | Replaced by a clean boot: quiet kernel, logo splash, no console text (step 1) |
| `shutdownlog.service` | Replaced by `mobrod` logging and graceful shutdown (step 3) |
| `sudo arp-scan` | Needs raw sockets, so it needs a different approach without sudo (Q3.9) |
| `reset.sh` release cleanup | Unnecessary: images are built clean |
| `/mobro/skip_service` | Replaced by developer mode (step 1) |
| Pi model detection duplicated in PHP and Bash | One implementation in Go (`/proc/device-tree/model`) |

## 5. Steps

Each step lists its goal, deliverables, tasks, acceptance criteria and the open questions to settle **at the start of that step**.

Test matrix used below: **Pi 3, Zero 2 W, Pi 4, Pi 5**, each on HDMI; plus the Pi 5 (or Pi 4) with the official DSI display.

---

### Step 0 — Foundations

**Goal:** a clean starting point, with every decision above written down.

Tasks:
- [ ] *(Maintainer)* Tag the final legacy release (see Q0.4). Note: `v12.3` already exists, and `master` has one unreleased commit after it (Zero 2 W overclocking, "WIP – Unreleased" in `CHANGELOG.md`, while `config/version` still says `12.3`).
- [ ] *(Maintainer)* Create a `legacy` branch from the final legacy state. The README links the legacy source to `master`, and that link breaks once `next` is merged (step 10).
- [x] Create the long-lived `next` branch and empty it except for `LICENSE`, `PLAN.md` and a new README stub. The README header image is kept too. A `.gitattributes` was added to force LF line endings.
- [x] Keep the legacy README section and the download link for the old image (Pi 1 / 2 / Zero).
- [x] Write short decision records in `docs/decisions/` (D1–D18).
- [ ] *(Maintainer)* Buy the Pi 5 and the official DSI display.
- [x] Replace the legacy `CLAUDE.md` with one describing the rewrite. Extend it as code lands.

Open questions:
- Q0.3 Tag naming for the new line. Legacy tags go up to `v12.3`, and a `v2` tag already exists. Plain `v2.0.0` would sort *below* `v12.3` in semver-aware tools and could be confused with the old `v2`. Options:
  - accept it (GitHub orders releases by date)
  - use a prefix for the new line, e.g. `image-v2.0.0`
  - start the new line at **`13.0.0`** instead, through a new record that supersedes D16. Tags then sort correctly, the desktop app sees a higher `version` than `12.3` (Q3.6 becomes moot), and users don't wonder whether "2.0" is older than "12.3". This is a challenge to D16, not a decided change. *(Recommendation: 13.0.0, unless 2.0.0 is already communicated publicly.)*
- Q0.4 Which commit is the final legacy release?
  - `v12.3` as it is, with the post-12.3 overclocking commit never released
  - a new `v12.4` from `master` HEAD, with `config/version` and `CHANGELOG.md` bumped

  Either way, the tag should match the image that's offered as the legacy download.

Acceptance: the `next` branch exists, the legacy release is tagged, a `legacy` branch exists and decisions are documented.

---

### Step 1 — Image pipeline and base system

**Goal:** a reproducible local build that produces a flashable `.img`. It boots on every test Pi into a kiosk showing a placeholder page, with the final partition layout and the read-only root.

Tasks:
1. **Build host setup (D18).** rpi-image-gen officially supports only **native arm64** Debian / Pi OS hosts (Bookworm or Trixie), so builds run on the Pi 4, not on Windows. Tasks:
   - install Pi OS arm64 on the Pi 4, ideally on an SSD for build speed and SD card wear
   - document the host setup
   - decide how the repo gets onto the build host: `git pull` on the Pi, or push from Windows
   - document the dev loop: edit on Windows, cross-compile `mobrod` on Windows or on the Pi, build the image on the Pi
2. **rpi-image-gen spike (time-boxed).** Trixie minimal base, custom layer, custom partition layout (boot / root / data), build and boot on a Pi 4. If it gets in the way, switch to pi-gen and record why.
3. **Base system layer:**
   - users `mobro` and `kiosk`
   - locale defaults
   - NetworkManager, avahi-daemon, Chromium, labwc
   - SSH (see Q1.3)
   - remove unneeded packages and services
4. **Read-only root:**
   - root mounted read-only with a RAM overlay
   - `/boot/firmware` mounted ro
   - `/data` mounted rw
   - approach to be decided (see Q1.2)
5. **Developer mode:** a flag, e.g. a file or cmdline option on the boot partition, that boots with a writable root and without starting `mobrod`. It replaces `skip_service` and `set_root_configurable`. It also gives a fast dev loop: `scp` the new `mobrod` over, then `systemctl restart`.
6. **Kiosk:** `kiosk.service` starts labwc + Chromium on a TTY without a display manager, showing a placeholder page. This includes screen blanking / DPMS off, cursor hidden and crash restart (see Q1.6).
7. **Clean boot:** from power-on to the first kiosk frame there should be no rainbow screen, console text or login prompt. That means `quiet` and a logo splash (Plymouth or similar), replacing the legacy `splashscreen.service`.
8. **RAM overlay budget:** every write to the root ends up in RAM. Keep it bounded:
   - Chromium profile and cache on a size-limited tmpfs, or `--disk-cache-size`
   - journald `Storage=volatile` with `RuntimeMaxUse`
   - measure overlay growth over 24h, which step 9's acceptance depends on
9. **Build script / Makefile:** one command builds `mobrod` plus the image. Output file names include the version.
10. **Memory check on the Zero 2 W (512 MB):** measure labwc + Chromium + an idle daemon. Decide whether zram or specific Chromium flags are needed.

Open questions:
- Q1.2 Read-only root mechanism: Pi OS's built-in overlayfs (the one `raspi-config` enables, via initramfs), or a custom ro-mount + tmpfs layout? *(Recommendation: built-in, unless the spike shows problems.)*
- Q1.3 SSH in release images: disabled, enabled with a default password (as today), or enabled only in developer mode?
- Q1.4 Default hostname (e.g. `mobro`, or `mobro-<serial suffix>` so several Pis can share a network)?
- Q1.5 Size of the `/data` partition, and should it grow to fill the card on first boot?
- Q1.6 Who restarts Chromium after a crash? `kiosk.service` runs it as `kiosk`, so `mobrod` can't restart it directly. Options:
  - (a) `kiosk.service` restarts it itself (systemd `Restart=`, or a wrapper loop under labwc), and `mobrod` only reconnects over CDP and re-navigates
  - (b) `mobrod` restarts `kiosk.service` through a polkit rule that allows `manage-units` for that one unit

  *(Recommendation: (a) for crashes, plus (b) as a manual "restart kiosk" action for the API.)*

Prerequisite: the Pi 5 (D15) is needed for full acceptance. Until it arrives, step 1 can be accepted on the Pi 3, Zero 2 W and Pi 4, with the Pi 5 check done when it arrives.

Acceptance: `make image` (or equivalent) produces an image that boots on all four test Pis into a fullscreen placeholder page, with no console text on the way. The root is read-only (changes are gone after a reboot). `/data` survives reboots. Developer mode works.

---

### Step 2 — Configuration schema

**Goal:** a versioned, documented config file on the boot partition. For now its values are hard-coded in the image.

Tasks:
- Define the schema, starting from what the legacy wizard writes (`config/mobro_config_default`) minus the cut features.
- Implement the Go package: parse, validate, apply defaults, report errors in a readable way. Also support schema versions and migrations.
- Ship a default, heavily commented config file on the boot partition.
- Document the schema in `docs/config.md`.

Candidate settings (to be confirmed):

| Legacy key | Proposed | Notes |
|---|---|---|
| `localization_country` | keep | wifi regulatory domain |
| `localization_timezone` | keep | clock screensavers |
| `network_mode` (eth/wifi/usb) | keep eth/wifi; usb = Q2.3 | |
| `network_ssid/pw/wpa/hidden` | keep ssid/pw/hidden; `wpa` probably unnecessary with NetworkManager | |
| `discovery_mode/key/ip` | keep | plus mDNS on/off? |
| `display_driver` | drop for HDMI/DSI (auto-detected) | reappears in step 7b for SPI |
| `display_hdmi_mode` | Q2.4 | |
| `display_rotation` | keep | |
| `display_screensaver`, `display_delay`, custom URL | keep | |
| `advanced_overclock_*` | drop | |
| `advanced_fs_dis_overlayfs` | drop → developer mode | |
| persistent logging | keep | now on `/data` |

Open questions:
- Q2.1 File format: TOML, YAML, or keep the flat `key=value`? It must be easy to edit in Notepad. *(Recommendation: TOML, which reads like key=value with sections and has good Go support.)*
- Q2.2 File name and location, e.g. `/boot/firmware/mobro.toml`?
- Q2.3 Keep USB gadget networking (`network_mode=usb`)? It's possible on the Zero 2 W, Pi 4 and Pi 5, but not the Pi 3.
- Q2.4 Keep manual HDMI resolution selection, or rely on auto-detection with only an optional override?
- Q2.5 Raspberry Pi Imager pre-configuration. On Trixie, Imager 2.0 writes cloud-init files (`user-data`, `network-config`) to the boot partition. Options:
  - (a) run cloud-init
  - (b) disable cloud-init and have `mobrod` import the wifi settings from `network-config`
  - (c) ignore Imager and support only our own file

  Running cloud-init on a read-only root is tricky: it would rerun on every boot. Imager support for custom images also has known issues (rpi-image-gen issue #182). *(Recommendation: (b) or (c), confirmed in a spike.)*
- Q2.6 Store the wifi password in plain text in the file (as today), or hash it or move it to `/data` after first read?
- Q2.7 Drop the custom `config.txt` lines feature (users can edit `config.txt` directly)?

Acceptance: the schema is documented, the Go package has unit tests, and the default file ships in the image.

---

### Step 3 — Core daemon: the basic loop

**Goal:** `mobrod` boots, connects over hard-coded ethernet or wifi, finds MoBro and shows it, and reconnects when MoBro goes away. HDMI only.

Tasks:
- **Daemon skeleton:** systemd unit, structured logging to journald, the log helper including temperature and throttle state (as today), graceful shutdown. Logs go to `/data/log` only when persistent logging is enabled in the config, with rotation and a size cap, to limit SD card wear.
- **Apply-at-boot (subset):** timezone, hostname, wifi country, and the NetworkManager connection for ethernet/wifi from the config. Hostname and wifi country are applied before NetworkManager and avahi-daemon start (3.3).
- **HTTP server:** status pages that replace the PNG images and show the IP, SSID, version and discovery progress.
- **Browser control** over CDP: navigate, detect a lost connection or a crashed Chromium, then reconnect and re-navigate (restart ownership per Q1.6).
- **Discovery state machine** (contract in 3.5):
  - **manual mode:** only the configured IP, `/discover` without a key, 200 or 403 count as found. No fallback.
  - **auto mode:** candidates must answer `200` to `/discover?key=<key>`. Order:
    1. last host (`/data`)
    2. mDNS browse
    3. ARP scan (mechanism per Q3.9)
    4. subnet sweep with bounded concurrency, which is much faster than the current sequential sweep. Use each active interface's real prefix (capped, e.g. at /22), not a hard-coded /24.
- **Health loop:** `/discover` without a key, treating 200 and 403 as reachable. Tolerate short drops (retry before declaring a disconnect), then show "connection lost" and rediscover.
- **Fake MoBro for tests:** a tiny Go server that implements `/discover` (key check, 200/403) and a placeholder page. Used in unit tests for discovery and the health loop, and on the LAN, so testing doesn't need the desktop app.
- **Screensaver trigger:** after the configured delay while disconnected. Screensaver content itself comes in step 9.
- **mDNS contract with the desktop app** (a separate task in the MoBro app repo).
- **Model detection:** from `/proc/device-tree/model`; resolution from the compositor.

Open questions:
- Q3.1 mDNS service type and TXT records: e.g. `_mobro._tcp`, with version, instance name and something that replaces or complements the discovery key.
- Q3.2 Do we keep the discovery key concept? Should mDNS results also be key-checked via `/discover`?
- Q3.3 If several MoBro instances are found (several gaming PCs on one LAN), which one wins? First found, the configured one, or show a picker on screen?
- Q3.4 Polling intervals: 60s today. Do we want faster reconnect, e.g. adaptive?
- Q3.5 HTTP port for `mobrod`: 80, which needs `CAP_NET_BIND_SERVICE` via systemd, or a high port with 80 only for the captive portal?
- Q3.6 Does the desktop app interpret the `version` query parameter (see 3.5)?
- Q3.7 Does the desktop app store anything per device, keyed by `uuid` (layouts, settings)? If so, the serial format must match legacy byte for byte (see 3.5), and this should be tested with a Pi upgraded from 12.x.
- Q3.8 How are the wifi country (regulatory domain) and the rfkill unblock applied? Pi OS keeps WLAN soft-blocked until a country is set. `iw reg set` needs `CAP_NET_ADMIN`, and the `cfg80211.ieee80211_regdom=` kernel parameter in `cmdline.txt` needs a reboot. Neither is covered by the polkit list in 3.2. Options:
  - (a) a small root oneshot early in boot that reads the country from the config, sets the regdom and unblocks wifi. The same unit can set the hostname early (3.3).
  - (b) give `mobrod` `CAP_NET_ADMIN` and have it do this itself
  - (c) write the kernel parameter, and reboot when the country changes

  *(Recommendation: (a). It keeps `mobrod` capability-free and solves the ordering problem from 3.3.)*
- Q3.9 ARP scan without sudo: `arp-scan` needs raw sockets (`CAP_NET_RAW`). Options:
  - (a) give `mobrod` `AmbientCapabilities=CAP_NET_RAW` and send the ARP requests from Go
  - (b) drop the separate ARP stage. The concurrent sweep fills the kernel neighbour table (`/proc/net/arp`), and the sweep tries those hosts first.

  *(Recommendation: (b), unless measurements show the sweep is too slow on large subnets.)*
- Q3.10 Does anything consume the legacy HTTP API on the Pi (see 3.5)?

Acceptance on all test Pis:
- Cold boot → MoBro shown within X seconds when it's reachable (X to be defined).
- Kill MoBro on the PC → the "lost" status page, then the screensaver after the delay.
- Restart MoBro → reconnects automatically.
- Old MoBro version without mDNS → still found via the fallback.
- The PC changes IP → found again.

---

### Step 4 — Config apply mechanism

**Goal:** config changes apply safely, live wherever possible.

Tasks:
- Safe write to FAT: remount rw, write a temp file, fsync, rename, remount ro. Rename on vfat isn't atomic across a power loss, so keep the last good config on ext4 `/data` as well, and recover from it if the file on FAT is missing or broken. The remount itself needs root (Q4.3).
- Diff old vs. new config and classify each setting as *live*, *restart kiosk* or *reboot*.
- Live apply for wifi/network, discovery, screensaver and timezone. A reboot only where needed (`config.txt`-level changes).
- Rollback: if a new network config fails to connect within N seconds, revert to the previous one and tell the user.
- Handle hand-edited files: invalid config → show a clear error page on screen and fall back to defaults or the last good config.
- A minimal internal save endpoint, so this step can be tested before the setup page (step 5) and the wizard (step 6) exist.

Open questions:
- Q4.1 Rollback behaviour: automatic revert, or hotspot with an error message? The hotspot only arrives in step 5, so until then automatic revert is the only option.
- Q4.2 Which settings, if any, justify a reboot?
- Q4.3 How does an unprivileged `mobrod` write the config to the boot partition? `mount -o remount,rw` needs `CAP_SYS_ADMIN`, and polkit doesn't cover it. The "group mount options" in D8 only help while the partition is mounted rw. Options:
  - (a) a root-owned oneshot helper unit that remounts, copies a staged file from `/data`, syncs and remounts ro. `mobrod` starts it through a polkit rule limited to that unit.
  - (b) keep `/boot/firmware` mounted rw with `uid`/`gid`/`umask` and `flush`, so `mobrod` writes directly. That's simpler, but the FAT is writable all the time.
  - (c) udisks2

  *(Recommendation: (a). It matches D8's "narrowly scoped mechanism" and keeps the boot partition ro.)*

Acceptance: change wifi through the save endpoint → the Pi switches without a reboot. A broken wifi change → automatic recovery. A corrupted file → a readable error page, not a black screen.

---

### Step 5 — Networking and provisioning

**Goal:** a Pi with no usable network configuration can be set up from a phone.

This step saves through the mechanism from step 4. The full wizard comes in step 6, so this step ships a minimal wifi-only setup page that the wizard later replaces.

Tasks:
- Hotspot fallback via NetworkManager's AP mode, replacing `create_ap`. It uses NetworkManager's shared mode with its built-in DHCP.
- Captive portal:
  - DNS redirect of all names to the Pi
  - answers to the Android, iOS and Windows connectivity-check URLs, so phones open the setup page automatically
- Minimal setup page: SSID list from the wifi scan, password, hidden network, save via step 4.
- Fallback rules:
  - Configured wifi fails for N minutes → hotspot.
  - While in hotspot mode, periodically retry the configured wifi (optional).
- Status page shows hotspot SSID and password, plus a QR code for joining the wifi and one for opening the setup page.
- Wifi scan via NetworkManager for the SSID list.
- Wifi country / regulatory domain applied before the wifi comes up.
- Pi 3 check: the hotspot and scanning work on its older wifi chip.

Open questions:
- Q5.1 Hotspot SSID and password: keep `MoBro_Configuration` / IP `192.168.4.1`? Open network or a password (possibly printed on screen)?
- Q5.2 Should the wizard also be reachable over the LAN when the Pi is already connected (like today)?
- Q5.3 Hotspot trigger: only when no network is configured or the connection fails, or also by a manual action (e.g. a key combo or a long press on a touch screen)?

Acceptance: a fresh image with no config → hotspot appears → a phone joins → the setup page opens automatically (Android and iOS) → wifi saved → the Pi connects and finds MoBro. A wrong wifi password → falls back to the hotspot.

---

### Step 6 — New configuration wizard

**Goal:** a new wizard, served by `mobrod`, that writes the config from step 2 via the mechanism from step 4, and replaces the minimal setup page from step 5.

Tasks:
- UI design: phone-first, since most users arrive through the hotspot.
- Pages / flow: network, discovery, display, screensaver, advanced, with a summary before saving.
- Server-side validation, shared with the config package.
- Live feedback: wifi scan results, "testing connection…", progress after saving.
- Localization, if wanted.

Open questions:
- Q6.1 Frontend approach:
  - server-rendered HTML + htmx
  - a small SPA (Svelte / Preact) built to static files and embedded
  - plain HTML/JS

  Constraints: no internet in hotspot mode, so everything has to be bundled. *(Recommendation: decide at the start of this step after a UI sketch. htmx or Svelte both fit.)*
- Q6.2 Authentication: the wizard (and API) currently has none, so anyone on the LAN can change the Pi's wifi. Add a PIN shown on screen, a password, or LAN read-only / hotspot read-write?
- Q6.3 Languages: English only, or also German, etc.?
- Q6.4 Styling: MoBro branding assets and a design system to follow?

Acceptance: the full setup of a fresh Pi from a phone works without touching the SD card. Every config setting is editable, and there are no dead legacy fields.

---

### Step 7 — Display support

**Goal:** HDMI and official DSI screens work without fiddling, including rotation and touch.

Tasks:
- Auto-detect connected outputs: HDMI (Pi 4/5 have two ports), DSI and the no-screen case.
- Rotation via labwc output config (kanshi / wlr-randr), with touch input mapped to the rotated output.
- Resolution: auto by default, optional override (if Q2.4 keeps it).
- Official DSI displays: the Touch Display 2 and the original 7" display. Verify the auto-detect overlays on Pi 4/5, and the rotation and touch behaviour.
- Headless behaviour: a Pi with no screen attached should still run the hotspot and wizard. Should it also connect to MoBro? (see Q7.2)
- Chromium GPU acceleration on each model, and scaling for small screens.

Open questions:
- Q7.1 Multiple screens (Pi 4/5 dual HDMI): mirror, primary only, or ignore?
- Q7.2 Behaviour with no screen attached (the legacy code detects this)?
- Q7.3 Zoom / scaling setting for small, high-DPI screens?

Acceptance: on every test Pi, HDMI works at native resolution with 0/90/180/270 rotation. The DSI display works with correct touch in every rotation.

### Step 7b — SPI vendor screens (deferred, unsupported)

Only after step 10. Evaluate whether GoodTFT / Waveshare screens can work on Trixie + KMS + Wayland. Possible routes are the upstream `mipi-dbi` / tinydrm overlays per screen, or letting the vendor scripts run with a big warning. Scope decided then.

---

### Step 8 — Metrics API

**Goal:** a clean, versioned REST API exposing Pi metrics and device status, replacing `web/api/*`.

Tasks:
- Endpoints (initial idea): `/api/v1/`
  - `system` (model, serial, version, uptime)
  - `metrics` (CPU usage per core, load, memory, temperature, throttling / undervoltage flags, clock, disk usage, network throughput)
  - `network` (interfaces, IPs, SSID, signal)
  - `status` (daemon state, connected host)
  - `config` (with secrets redacted)
  - `logs`
  - actions: `restart-kiosk`, `reboot`, `shutdown`
- Metrics read from `/proc` and `/sys`. Throttle flags via the firmware interface or `vcgencmd get_throttled`.
- OpenAPI spec generated or maintained in-repo, replacing `rest_api_doc.txt`.
- Redact secrets (the wifi password) everywhere.

Open questions:
- Q8.1 Who consumes this: the MoBro desktop app (showing Pi stats in MoBro?), users for debugging, or both? This determines the format and stability guarantees.
- Q8.2 Pull only (REST), or also push (WebSocket / SSE stream)?
- Q8.3 Prometheus `/metrics` endpoint as well?
- Q8.4 Authentication (shared answer with Q6.2).
- Q8.5 Compatibility with the legacy API paths, depending on Q3.10.

Acceptance: documented endpoints, unit tests for the parsers, and the numbers match `top` / `vcgencmd` on the test Pis.

---

### Step 9 — Screensavers

**Goal:** a new set of screensavers, embedded in `mobrod`.

Tasks:
- Review the legacy set:
  - black
  - clock / date
  - MoBro and ModBros logos (plain and bounce)
  - boot animations
  - nyancat
  - particles (+ clock)
  - pong
  - snow (+ clock)
  - unsplash
  - custom URL
- Performance budget: must run smoothly on the Pi 3 and Zero 2 W. Measure CPU and GPU load, avoid heavy canvas work.
- Screensaver parameters from the config, e.g. 12/24h, colours, and locale/timezone for the clocks.
- Burn-in protection for OLED-type panels (movement)?

Open questions:
- Q9.1 Which screensavers to keep, drop or add?
- Q9.2 Can screensavers show Pi metrics (the step 8 data)?
- Q9.3 Unsplash / anything online: keep, given there's no internet in some setups?

Acceptance: every shipped screensaver runs smoothly on the Zero 2 W and Pi 3 for 24h without memory growth.

---

### Step 10 — Release

**Goal:** a releasable image and documentation.

Tasks:
- Versioning (D16, tags per Q0.3), with the version string compiled into `mobrod` and passed to MoBro in the kiosk URL. Restart `CHANGELOG.md` for the 2.x line.
- Release checklist:
  - build
  - the full test matrix, run manually from a checklist in `docs/testing.md`
  - checksums
  - compressed `.img.xz`
- Raspberry Pi Imager integration: a custom OS list JSON so users can pick "MoBro" in Imager (ties to Q2.5).
- README rewrite: quick start, supported hardware, config reference, troubleshooting, legacy image link.
- Merge the rewrite branch into `master`.

Open questions:
- Q10.1 Where images are hosted (GitHub Releases, mod-bros.com)?
- Q10.2 Beta phase with users before the switch?
- Q10.3 Since updates are by reflashing only, should `mobrod` check for newer releases (e.g. GitHub Releases) and show an "update available" notice on the status page and in the API?

Acceptance: a fresh user can go from download to MoBro on screen following only the README, on all four test models.

## 6. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| rpi-image-gen is young, under active development, and builds only on native arm64 | build friction, and a Pi is needed as the build host | time-boxed spike in step 1; pi-gen as fallback |
| Chromium + labwc too heavy for the Zero 2 W (512 MB) | sluggish or crashing on the cheapest model | measure in step 1; zram and Chromium flags; worst case, reduced features on the Zero 2 W |
| Writing to FAT on power loss | corrupted config / boot partition | rare writes, temp + fsync + rename, last good copy on ext4 `/data` (step 4) |
| Privileged actions not covered by polkit (FAT remount, wifi regdom / rfkill, raw sockets for ARP) | `mobrod` can't do its job without root | Q3.8, Q3.9, Q4.3: narrow root helpers or capabilities, decided per case |
| RAM overlay fills up (Chromium cache, journald, NM state) | slow memory growth, OOM on the Zero 2 W after days | bounded tmpfs and journald limits, 24h measurement (step 1) |
| Reflash-only updates leave Chromium and the OS unpatched for years, while the kiosk can load internet content (custom URL, Unsplash) | known browser vulnerabilities on long-running devices | regular releases, and a possible "update available" notice (Q10.3) |
| cloud-init / Imager on a read-only root | reruns on every boot, or Imager ignores custom images | decision Q2.5 plus a spike |
| Captive portal detection differs across phone OSes | the wizard doesn't open automatically | test Android and iOS; always show the URL / QR on screen as a fallback |
| Pi 3 wifi chip limitations (AP mode, scanning while in AP) | hotspot or scan problems on the Pi 3 | test early in step 5 |
| DSI rotation + touch mapping under Wayland | a broken touch experience | tested explicitly in step 7 |
| Breaking the desktop app contract | old MoBro versions stop working | contract in 3.5 is fixed; test against the current MoBro release |
| No auth on the wizard/API | anyone on the LAN can reconfigure the Pi | Q6.2 / Q8.4 |

## 7. References

- rpi-image-gen: https://github.com/raspberrypi/rpi-image-gen
- Cloud-init on Raspberry Pi OS (Trixie): https://www.raspberrypi.com/news/cloud-init-on-raspberry-pi-os/
- Imager + rpi-image-gen cloud-init issue: https://github.com/raspberrypi/rpi-image-gen/issues/182
- Legacy architecture: `git show master:CLAUDE.md` (describes the pre-rewrite codebase)
