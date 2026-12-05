# Design

## Context

See `proposal.md` for the motivation. This change builds on `base-image`:
- read-only root with a RAM overlay
- `/data` for persistent state
- initramfs scripts that set the hostname and machine ID
- `mobrod` skeleton on `127.0.0.1:8080`, `Restart=always`, `ProtectSystem=strict`
- `kiosk.service` with labwc + a Chromium restart loop (incognito, own `--user-data-dir`)
- journald `Storage=auto` with no `/var/log/journal`, and `SystemMaxUse=32M` already set
- NetworkManager retrying auto-connect forever (`autoconnect-retries-default=0`)
- `/data` mounted `nofail`, so it may be missing, and not ordered before `local-fs.target`: units that use it order themselves `After=data.mount`

The legacy behaviour to match is in `master:service/mobro.sh`:
- **`try_ip`:** key, `200` only
- **`try_ip_static` / `background_check`:** no key, `200` or `403`
- **`show_mobro`:** URL format, serial from `cut -d ' ' -f 2` of the `Serial` line, model unencoded in the URL
- **Order:** last host → arp-scan → sequential /24 sweep, 60-second loop
- **Config apply:** `master:scripts/apply_new_config.sh`, which writes `wpa_supplicant.conf`, then double reboots

Constraint from the privilege model (base-image design, Foundations): `mobrod` runs unprivileged and is reachable from the network in later changes. Setting the wifi regulatory domain and unblocking rfkill need root, and polkit covers neither.

## Goals / Non-Goals

**Goals:**
- One config parser, used both for applying at boot and for showing errors at runtime.
- Keep everything privileged in a short-lived boot step, so the long-running daemon needs no capabilities and no polkit rules in this change.
- A discovery loop that is testable on Windows with `go test`, against a fake MoBro.

**Non-Goals:**
- Live apply, config writes from the device, rollback (`config-write`).
- mDNS (`mdns-discovery`). The discovery loop leaves room for a candidate source between "last host" and "sweep", but implements none.
- A separate ARP stage. The sweep reads the kernel neighbour table instead (legacy `arp-scan` needed root).
- WPA3-only (SAE-only) networks and enterprise wifi. Profiles use `wpa-psk`, which covers WPA/WPA2 and WPA2/WPA3 transition mode.

## Decisions

### 1. Two stages, one binary: `mobrod apply` (root) and `mobrod run` (unprivileged)

```
 local-fs.target (/boot/firmware ro, /data rw)
   |
   v
 mobro-apply.service   root, Type=oneshot
   ExecStart=mobrod apply
   After=data.mount
   Before=NetworkManager.service avahi-daemon.service network-pre.target
   Wants=network-pre.target
   |
   +--> NetworkManager --> link up
   v
 mobrod.service        user mobro, no capabilities
   ExecStart=mobrod run
   After=data.mount mobro-apply.service
   ReadWritePaths=-/data/mobro
   (state machine, status page, browser control)
```

`mobrod apply`:
1. Parses the file (decision 2). If the file is invalid, it continues with the defaults.
2. If `/data` is mounted, creates `/data/mobro` (0750, `mobro:mobro`) and `/data/log/journal` (as journald expects: `root:systemd-journal`, 2755) when they are missing.
3. Writes the wifi profile to `/etc/NetworkManager/system-connections/mobro-wifi.nmconnection` (mode 0600, in the RAM layer). If no SSID is set, it removes the profile.
   - Values are escaped for the GLib key file format: `\` becomes `\\`, and a leading space becomes `\s`.
   - Control characters are already rejected by validation (decision 2).
   - Without escaping, a password like `pa\ssword` would reach the access point changed.
4. Points the `/etc/localtime` symlink at the timezone and writes `/etc/timezone`.
5. If a country is set, loads `cfg80211` if needed, runs `iw reg set <CC>`, then `rfkill unblock wifi`. `cfg80211` is normally already loaded by then, and the RAM layer is gone on the next boot, so a `modprobe.d` file would never be read.
6. Persistent logging:
   - If `persistent = true` and `/data` is mounted, creates the mount point `/var/log/journal` (the image ships none), bind-mounts `/data/log/journal` onto it and runs `journalctl --flush`. With base-image's `Storage=auto`, the flush switches journald to disk, and `SystemMaxUse=32M` applies. No journald drop-in is written: journald reads its config only at start.
   - Otherwise, if `/var/log/journal` exists anyway, runs `journalctl --relinquish-var` and removes the directory. It can only exist because an earlier developer-mode boot created it on the real root. Left there, `Storage=auto` would keep writing the journal to it on every later boot: into the RAM overlay in normal mode, with the 32 MB cap instead of 16 MB, and to the SD card in developer mode.

It never logs setting values, only which settings were applied.

Packages added by this change: `wpasupplicant`, `iw`, `rfkill` and `wireless-regdb`. `network-manager` only recommends `wpasupplicant`, and without it NetworkManager can't join any WPA network. Without `regulatory.db` from `wireless-regdb`, the kernel can't apply a country's channels.

`systemd-rfkill.service` and `systemd-rfkill.socket` are masked. They restore a saved block state at early boot, in no defined order with `mobrod apply`. On a read-only root they can't save state anyway.

`mobrod.service` from base-image changes:
- `ExecStart=mobrod run`, which keeps sending `READY=1` once its listener is open (`Type=notify`, base-image decision 7)
- `ReadWritePaths=-/data/mobro`. Without it, `ProtectSystem=strict` makes `/data` read-only for the service. The `-` lets the unit start when `/data` isn't mounted.
- `After=data.mount mobro-apply.service`, ordering only.

Both units order themselves `After=data.mount` because a `nofail` mount isn't ordered before `local-fs.target` (systemd.mount(5)). Without it, `/data` can mount after `mobrod apply` has looked for it. Persistent logging would then stay off on that boot, and a directory created for `/data/mobro` would land in the RAM layer under the mount point, where the real mount hides it. For the same reason the directories are created by `mobrod apply` and not by a tmpfiles entry: `systemd-tmpfiles-setup` isn't ordered after `/data` either. Ordering without `Requires=` keeps both units starting when `/data` is broken.

`mobrod run` parses the same file again to show errors on the status page. Parsing twice is cheap and avoids any IPC or state file between the stages.

Ethernet needs no profile: NetworkManager's automatic wired connection is used. The wifi profile gets `ipv4.route-metric=600`, above NetworkManager's ethernet default of 100, so ethernet is preferred when both are up. That replaces legacy `network_mode` for ethernet and wifi. Its `usb` value is deferred (decision 10).

*Alternatives:*
- Giving `mobrod` `CAP_NET_ADMIN` keeps a network-facing daemon privileged.
- polkit + NetworkManager D-Bus doesn't cover regdom or rfkill, and can't run before NetworkManager.
- Writing the `cfg80211.ieee80211_regdom=` kernel parameter would mean writing the FAT and rebooting.

In developer mode `mobro-apply.service` still runs, so wifi comes up for SSH. Only `mobrod run` is held back (base-image decision 5). In test mode (`overlay=on`, base-image decision 5) nothing is held back, and the device runs this change exactly as in normal operation. The on-device checks of this change run in test mode. When the developer starts it, the reconcile loop (decision 5) finds Chromium's error page and navigates to the status page.

This narrows two foundations for boot time: the config is applied by a root oneshot rather than by `mobrod`, and through files rather than D-Bus. From `config-write` on, runtime changes go through NetworkManager and systemd over D-Bus with polkit.

### 2. Config format: TOML, strict parsing

The config is parsed with `github.com/pelletier/go-toml/v2`, decoded into a struct with `DisallowUnknownFields`, so typos are caught with line numbers.

Before parsing, a UTF-8 BOM is stripped. TOML accepts CRLF natively.

Validation collects all problems instead of stopping at the first. Each problem has a key (`[section] key`) and a message, and never includes the value of `wifi_password`. It has a line number only where the decoder gives one: syntax errors and unknown keys. Value problems found after decoding (an unknown timezone, a short password) have no line. Getting their lines would need go-toml's unstable parser to map keys back to positions, which is extra code for a file of about 30 lines where every key is unique within its section.

`wifi_ssid` must be 1–32 bytes. A passphrase must be 8–63 bytes, not characters: NetworkManager and wpa_supplicant count UTF-8 bytes, so a 60-character password with ten `ä` (70 bytes) would pass a character check and then be refused by NetworkManager, showing up as "wifi failed" instead of a config error. `wifi_ssid` and `wifi_password` must not contain control characters. Other characters, including `\`, `;`, `#` and spaces, are allowed and escaped when the keyfile is written (decision 1).

The timezone is validated against `/usr/share/zoneinfo` on the device. Tests use Go's embedded tzdata (`time/tzdata`).

File lookup order: `mobro.toml`, then `mobro.toml.txt`.

*Alternatives:*
- A flat `key=value` file like legacy has no sections or types, and needs its own parser.
- YAML has indentation pitfalls in Notepad.
- JSON has no comments, and the default file needs them.

### 3. Boot partition mount options

`/boot/firmware` is mounted `ro,uid=0,gid=mobro,fmask=0137,dmask=0027`. The firmware doesn't care about Linux permissions. `mobrod run` (group `mobro`) can read the file, and `kiosk` can't. The same applies to `mobro-dev`, which may contain the developer password: `kiosk` can't read it. `mobro-dev.service` from `base-image` runs as root and isn't affected. This changes the fstab entry from `base-image`.

### 4. Discovery state machine

```
            +----------+
            | STARTING |
            +----+-----+
                 v
         +---------------+   no IPv4 / no link
         | WAIT_NETWORK  |<-----------------------+
         +-------+-------+                        |
                 | has IPv4                       |
                 v                                |
         +---------------+  round done, none      |
   +---->|  SEARCHING    |-------------+          |
   |     +-------+-------+             v          |
   |             | found          +-----------+   |
   |             v                | NOT_FOUND |---+ (retry after 10s)
   |     +---------------+        +-----------+
   |     |  CONNECTED    |  health ok every 10s
   |     +-------+-------+
   |             | 3 failed checks
   |             v
   |     +---------------+
   +-----|    LOST       |
         +---------------+
```

- **Rounds:**
  - **manual mode:** a round is the configured IP, without a key, where `200` or `403` count as found.
  - **auto mode:** a round is the last host, then the sweep, both with the key and `200` only.
- **Retries:** `NOT_FOUND` retries after 10 seconds. The status page shows "not found", and the screensaver comes in a later change.
- **HTTP client:**
  - 2-second connect timeout, 3-second total timeout
  - no proxy, no keep-alive, no redirects
  - the response code is the only signal
- **Sweep:**
  - For each up interface, take its IPv4 addresses except `127/8` and `169.254/16`, and compute the prefix, capped to /22.
  - Put the hosts of all interfaces into one set, so a subnet reached over both ethernet and wifi is swept once.
  - Order candidates: neighbour-table entries from `/proc/net/arp` first, then the rest.
  - Probe in waves of 64 concurrent requests, cancelled on the first `200`.
  - Every wave also probes the last host, as a 65th request in the same wave, not before it. MoBro coming back at its old address is then found within one wave (about 3 seconds), however large the sweep is. That keeps the 30-second reconnect independent of subnet size and interface count. Probing it before each wave instead would add up to 3 seconds per wave and break the sweep budget.
  - Timing: a /24 has 254 hosts. At 64 workers and a 3-second total timeout, that's at most 4 waves of up to 3 seconds, about 12 seconds worst case, within the 15-second budget.
- **Last host:** stored in `/data/mobro/last-host`. It is written with temp file + fsync + rename, and only when the IP changes. If `/data` isn't mounted, reads and writes fail quietly, and auto mode starts with the sweep.
- **Interfaces and addresses:** read from Go's `net.Interfaces()`, with no NetworkManager D-Bus dependency in this change. NetworkManager's wifi state (associated or failed) is read via `nmcli -t` for the status page.

*Alternative:* polling NetworkManager over D-Bus is cleaner, but not needed until live network changes in `config-write`.

### 5. Browser control over the DevTools Protocol, reconciled

Chromium gets `--remote-debugging-address=127.0.0.1 --remote-debugging-port=9222`, and no `--remote-allow-origins`. The `--user-data-dir` from base-image must stay: since Chrome 136, these flags are ignored with the default profile directory.

Since Chromium 111, the DevTools websocket rejects any request that carries an `Origin` header unless that origin is allowed. So web pages can't use it, while a local Go client that sends no `Origin` can.

`mobrod` keeps a **desired URL**: the status page, or the MoBro URL when connected. A reconcile loop runs every 2 seconds and on every state change:
1. `GET http://127.0.0.1:9222/json` to find the page target and its websocket address.
2. Ask the page itself what it shows: `Runtime.evaluate` of `location.origin + ' ' + Math.round(screen.width*devicePixelRatio) + 'x' + Math.round(screen.height*devicePixelRatio)`, with a 2-second timeout.
3. Send `Page.navigate` to the desired URL if:
   - the call fails or times out (crashed renderer, "Aw, Snap!")
   - the origin differs from the desired one, including `chrome-error://chromewebdata` for a failed load
   - while connected, the screen size differs from the `resolution` in the MoBro URL and isn't `0x0` (decision 6)
4. After a navigate, a **grace period of 15 seconds** follows. Failed or timed-out checks in that time are ignored, and no further navigate to the same URL is sent. A change of the desired URL (MoBro found, connection lost, new screen size) ends the grace period at once.
5. Outside the grace period, if the checks have failed continuously for **30 seconds**, send `Browser.close`. The kiosk loop from base-image then restarts Chromium. This needs no rights over the `kiosk` user's processes. A single successful check resets the 30 seconds.

Why the grace period and window: on a Zero 2 W, the MoBro dashboard's first JavaScript can keep the renderer busy for several seconds. A 2-second evaluate then times out even though nothing is broken. Escalating on the next tick would close the browser while the page is loading, and the restarted browser would load the same page and be closed again, forever. A really crashed tab is still recovered by the navigate in step 3. The browser close only covers a browser that stays broken. A dead renderer is still back within 20 seconds (`kiosk` spec): it is detected within one tick, and the navigate replaces it.

The `/json` URL alone isn't enough: when the renderer is killed (the out-of-memory killer's first choice on a Zero 2 W), the tab keeps its URL while showing a crash page, and the health checks still pass.

This one loop covers navigation, failed loads, crashed tabs and browser restarts. After a browser crash, the restarted browser opens the status page, the loop sees the mismatch and navigates back to MoBro. Health checks continue meanwhile.

Comparing URLs: the MoBro app may change its path or hash after load. Only scheme + host + port are compared, so the loop never re-navigates a healthy MoBro page.

The websocket client is `github.com/coder/websocket`, with the CDP messages hand-written as JSON (`Page.navigate`, `Runtime.evaluate`, `Browser.close`). There is no full CDP library.

*Alternative:* chromedp brings a large dependency for two calls.

### 6. Resolution and device identity

- **resolution:** the screen size from the reconcile loop's `Runtime.evaluate` (decision 5). `mobrod` (user `mobro`) can't reach the kiosk user's Wayland socket, and the browser already knows the output size.
  - While the size is `0x0` (no screen attached), `mobrod` doesn't navigate to MoBro and keeps the status page.
  - When the screen size changes while MoBro is shown (a different screen plugged in, for example), MoBro is loaded once more with the new `resolution`. Apart from crash recovery, this is the only reload while connected.
- **uuid:** the `Serial` line from `/proc/cpuinfo`. The value after `: ` is taken as is, trimmed, which is what legacy's `cut` produced. A test against captured 12.x `cpuinfo` samples covers this. On-device acceptance compares it with the value a 12.x image reported on the same board.
- **name:** `/proc/device-tree/model`, with the trailing NUL trimmed. The query string is built by hand in the fixed parameter order. Each value is encoded with `strings.ReplaceAll(url.QueryEscape(v), "+", "%20")`, which gives `%20` for spaces and also escapes `+`, `&` and `=`. `url.PathEscape` leaves those three as they are.

### 7. Status page

The page is embedded with `go:embed`: plain HTML, CSS and JS, with no build step. It polls `GET /api/state` (JSON) once a second on `127.0.0.1:8080`. The state JSON:
- contains the state, IPs, hostname, SSID, discovery mode, version, config problems, and whether `/data` is mounted
- When `/data` isn't mounted, the page shows a "storage unavailable" notice alongside the normal state: the device works, but forgets its last host and keeps no persistent logs. Without the notice, a broken `/data` would go unnoticed (base-image decision 11). `mobrod` checks the mount with `/proc/self/mountinfo`.
- never contains the wifi password, enforced by the state struct having no field for it

Polling once a second on localhost is negligible on the Zero 2 W, and simpler than Server-Sent Events.

### 8. Logging

`log/slog` writes to stdout, which goes to journald. Every state transition is logged with the CPU temperature (`/sys/class/thermal/thermal_zone0/temp`) and the throttle flags (`/sys/devices/platform/soc/soc:firmware/get_throttled`, when present), as legacy did, without `vcgencmd` or root. Config values are never logged, only key names.

Graceful shutdown, replacing legacy `shutdownlog.service`: `mobrod run` catches SIGTERM through `signal.NotifyContext`. It logs one line with the current state, cancels discovery and health checks, and stops the HTTP server with `http.Server.Shutdown` and a 2-second timeout. The last-host write is already atomic, so a stop in the middle of it loses nothing. systemd's default stop timeout stays, because `mobrod` is done long before it.

### 9. Fake MoBro for tests

`daemon/cmd/fakemobro` serves `/discover`: `200` when `?key=` matches its `-key` flag, `403` otherwise or without a key. It also serves `/` with a page that echoes its query string. It's used in:
- unit and integration tests (in-process via `httptest`)
- LAN tests, run on a second PC or the build host

This avoids needing the desktop app for most acceptance checks.

### 10. Legacy settings that aren't carried over

Decided with the maintainer when this change was reviewed (PLAN.md Q2.3, Q2.6, Q2.7):
- **USB gadget networking** (legacy `network_mode=usb`, `config/g_ether.conf`, `config/usb0`): deferred to a separate later change, `usb-gadget` in `docs/roadmap.md`. It needs `config.txt` changes (`dtoverlay=dwc2`), a NetworkManager profile for `usb0` and a decision on how the PC gets an address, and it only works on the Zero 2 W, Pi 4 and Pi 5. Keeping it here would make the first usable image larger. Users who run a Zero over USB stay on 12.x until then, and `docs/config.md` says so.
- **Wifi password storage:** plain text in `mobro.toml`, protected on the device by the mount options (decision 3). Anyone with the card can read it anyway. NetworkManager needs the passphrase or the 64-hex PSK, and both are accepted, so users who don't want the passphrase on the card can use the PSK.
  - Rejected: moving it to `/data` after the first read, because the device would have to write the FAT, which this change doesn't do.
- **Custom `config.txt` lines** (legacy `mobro_configtxt`): dropped. Users edit `config.txt` directly on the boot partition. The legacy key table in `docs/config.md` says so.

## Risks / Trade-offs

- [brcmfmac (Pi 3/4/5/Zero 2 W wifi) may ignore `iw reg set` and use its firmware country] → verify `iw reg get` and channel availability (e.g. channel 13 for `AT`) on every board. Fallback: also set the country via the `brcmfmac` module parameter before the driver loads, or accept the firmware default.
- [The wifi interface appears after `mobro-apply` runs (USB or late driver)] → `iw reg set` works without an interface once `cfg80211` is loaded. `mobro-apply` loads `cfg80211` first. The NetworkManager profile isn't tied to an interface name. `systemd-rfkill` is masked, so nothing restores a blocked state when the device appears.
- [Chromium uses too much memory with the live MoBro dashboard on a Zero 2 W] → a 24-hour soak with MoBro shown is part of acceptance. A renderer killed for memory is recovered by the reconcile loop (decision 5).
- [`Runtime.evaluate` on a crashed tab can hang instead of failing] → every CDP call has a 2-second timeout, and a timeout counts as a broken page.
- Contract questions, answered by the maintainer (PLAN.md Q3.6, Q3.10):
  - The desktop app displays the `version` parameter and doesn't compare it. It will tell the 2.x line from legacy 12.x by the three-part `MAJOR.MINOR.PATCH` form (legacy sent `12.3`). Future version-dependent app features need that form and won't work with the legacy image. The version format is therefore part of the contract (`image-build` and `mobro-client` specs).
  - Nothing calls the legacy Pi HTTP API on port 80. `device-api` can design its paths freely.
- [The renderer stays busy longer than the 15-second grace period on a Zero 2 W] → the 30-second window still prevents a restart while checks succeed now and then. The 24-hour soak test counts browser restarts. Tune both values from that measurement.
- [The `uuid` format differs on the arm64 Trixie kernel] → checked in the first task of the device-identity group. If it differs, normalise to the legacy format, because desktop app data is keyed by it.
- [Strict validation rejects a whole file over one typo] → this is intended, so behaviour is predictable. The status page lists every problem, and the defaults still give ethernet + auto discovery.
- [The /22 sweep generates noticeable traffic on large networks] → bounded concurrency, only after the last host fails, and a 10-second pause between rounds.
- [Origin check behaviour changes in a future Chromium] → the scenario "control from a web page" is part of the acceptance checklist, so a release would catch it.
- [WPA3-only networks don't connect] → documented as unsupported in `docs/config.md`. Revisit if users report it.

## Migration Plan

Users moving from 12.x re-enter their settings in `mobro.toml`. The legacy `mobro_config` isn't read. This is a reflash anyway (updates are by reflashing), and the legacy file lives on a partition the new layout doesn't have. `docs/config.md` includes a table that maps legacy keys to new ones.

## Open Questions

- The exact wording and visual design of the status page states. This can be refined without changing behaviour.
