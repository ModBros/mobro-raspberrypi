# Roadmap

What's left of the 2.0.0 rewrite after the two changes already in OpenSpec. It replaces the plan parts of `PLAN.md` (as of commit `6cf3c6f`). Question numbers such as "Q5.1" are the ones from that file.

- **In OpenSpec now:** `base-image` (PLAN.md step 1) and `config-and-discovery` (steps 2 and 3, without mDNS and the screensaver trigger). See `openspec/changes/`.
- **Decided:** the foundations (base OS, boards, build, display stack, language, filesystem, config model, privileges, screens, updates, versioning) in base-image's `design.md`, section Foundations. Later decisions live in each change's `design.md`.
- **Out of scope:** Pi 1/2/Zero/Zero W, overclocking, in-place updates, CI builds, a configurable hostname (it's always `mobro-<serial suffix>`). SPI vendor screens are deferred and unsupported.

**Maintenance rule:** when a change below is proposed in OpenSpec, delete its section here. Its scope, questions and risks move into the change. The roadmap shrinks to nothing as the plan turns into changes.

## Change sequence

| Order | Change | PLAN.md source | Depends on | Capabilities |
|---|---|---|---|---|
| 1 | `base-image` | step 1 | none | adds `image-build`, `system-runtime`, `kiosk` |
| 2 | `config-and-discovery` | steps 2, 3 | base-image | adds `device-config`, `mobro-client`; modifies `kiosk` |
| 3 | `mdns-discovery` | step 3 (mDNS part) | config-and-discovery; desktop app change | modifies `mobro-client`, maybe `device-config` |
| 4 | `config-write` | step 4 | config-and-discovery | adds `config-write`; modifies `device-config`, `system-runtime` |
| 5 | `setup-wizard` | steps 5, 6 | config-write | adds `provisioning`, `setup-wizard`; modifies `kiosk`, `device-config` |
| 6 | `display` | step 7 | config-and-discovery; setup-wizard for the headless acceptance item | adds `display`; modifies `kiosk`, `device-config`, `mobro-client` |
| 7 | `device-api` | step 8 | config-write (preflight rule, polkit); setup-wizard (LAN-facing listener, auth Q6.2) | adds `device-api` |
| 8 | `screensavers` | step 9 | config-and-discovery | adds `screensavers`; modifies `kiosk`, `device-config` |
| 9 | `usb-gadget` | step 2 (Q2.3) | config-and-discovery; config-write if the setting edits `config.txt` (see its open questions) | modifies `device-config`, `system-runtime` |
| 10 | `release` | step 10 | all of the above | modifies `image-build` |
| later | `spi-screens` | step 7b | release | modifies `display` |

Order 3 can be done at any time after 2. Orders 6, 8 and 9 can start after 2, in any order, and 7 starts after 5. Several changes modify `kiosk` and `device-config`. Archive each one before the next change that modifies the same capability is proposed, so its delta applies to the current spec.

**Settings added late:** `config-write` gives every setting an apply class (*live*, *restart kiosk* or *reboot*), and `setup-wizard` gives every setting a wizard field. Both cover the settings that exist when they are built. A change that adds a setting after `config-write` is archived also gives it an apply class and tests that it applies. A change that adds a setting after `setup-wizard` is archived also adds its wizard field. This affects `display`, `screensavers`, `usb-gadget` and maybe `mdns-discovery`, whichever of them comes later.

Test matrix for every change: Pi 3, Zero 2 W, Pi 4 and Pi 5, each on HDMI, plus the Pi 5 (or Pi 4) with the official DSI display once `display` is done. The Pi 5, Pi 400/500 and Compute Modules are checked when the hardware is available.

## Maintainer tasks

- **Q0.4: tag the final legacy release.** `v12.3` exists, and `master` has one unreleased commit after it (Zero 2 W overclocking, "WIP – Unreleased" in `CHANGELOG.md`, while `config/version` still says `12.3`). Options:
  - `v12.3` as it is, and the post-12.3 commit is never released
  - a new `v12.4` from `master` HEAD, with `config/version` and `CHANGELOG.md` bumped

  Either way, the tag must match the image offered as the legacy download.
- **Create a `legacy` branch** from the final legacy state. The README links the legacy source to `master`, and that link breaks once `rewrite` is merged (`release`).
- **Buy the Pi 5 and the official DSI display.** The DSI display is needed for `display`. When the Pi 5 arrives, the build host moves to it.

## Desktop app

- **Version detection.** The app tells the 2.x image from legacy 12.x by the three-part `MAJOR.MINOR.PATCH` `version` in the kiosk URL (legacy sends `12.3`). Version-dependent app features check for it and don't support the legacy image. This is decided (base-image Foundations, `config-and-discovery` design); it only needs building on the app side when the first such feature comes.
- **mDNS advertisement.** The app has to advertise itself over mDNS. That's a separate task in the MoBro app repo, defined in `mdns-discovery`.

## mdns-discovery

**Goal:** find MoBro through an mDNS service advertisement, between "last host" and the sweep in auto mode. Older desktop versions without mDNS are still found through the sweep.

Tasks:
- Define the mDNS contract with the desktop app: service type and TXT records. Implement it in the app repo.
- Browse for the service with avahi (already in the image). The browse runs over D-Bus, or through a small client that needs no root.
- Key-check the mDNS results through `/discover`, depending on Q3.2.
- Maybe an mDNS on/off setting in `[discovery]` (it was a candidate in PLAN.md step 2).

Open questions:
- Q3.1 mDNS service type and TXT records: e.g. `_mobro._tcp`, with the version, an instance name, and something that replaces or complements the discovery key.
- Q3.2 Do we keep the discovery key concept? Should mDNS results also be key-checked via `/discover`?

Acceptance ideas:
- A current desktop app is found through mDNS without a sweep.
- An old desktop app without mDNS is still found through the sweep.
- A foreign MoBro (different key) found through mDNS is skipped.

Risks: breaking the desktop app contract. The contract in `mobro-client` stays fixed. Test against the current MoBro release.

## config-write

**Goal:** the device can change its own config safely, and changes apply live wherever possible. This removes the `device-config` requirement "the device does not write the file".

Tasks:
- **Safe write to FAT:** remount rw, write a temp file, fsync, rename, remount ro. Rename on vfat isn't atomic across a power loss. So keep the last good config on ext4 `/data` too, and recover from it if the file on FAT is missing or broken. The remount needs root (Q4.3).
- **Diff:** compare the old and new config and classify each setting as *live*, *restart kiosk* or *reboot*.
- **Live apply** for wifi/network, discovery, screensaver and timezone. Reboot only where needed (`config.txt`-level changes).
- **Rollback:** if a new network config doesn't connect within N seconds, revert to the previous one and tell the user.
- **Hand-edited files:** an invalid file still shows a clear error page and falls back to the defaults or the last good config. The defaults part already exists in `config-and-discovery`.
- **Save endpoint:** a minimal internal one, so this change can be tested before `setup-wizard` exists.
- **NetworkManager over D-Bus with polkit**, replacing the boot-time keyfile for live changes.
- **Localhost endpoints with side effects:** the kiosk's own Chromium loads remote pages (the MoBro page, later a custom screensaver URL and Unsplash). Any of them can send a plain form POST to `127.0.0.1:8080`, and that kind of request needs no CORS permission check. So every endpoint with a side effect (save, later reboot and restart) accepts only requests that force a CORS preflight, such as a JSON body or a custom header, and the server answers no preflight. This protects the save endpoint from the start, before the wizard and its auth (Q6.2) exist.

Open questions:
- Q4.1 Rollback behaviour: automatic revert, or hotspot with an error message? The hotspot only arrives with `setup-wizard`, so until then automatic revert is the only option.
- Q4.2 Which settings, if any, justify a reboot?
- Q4.3 How does the unprivileged `mobrod` write to the boot partition? `mount -o remount,rw` needs `CAP_SYS_ADMIN`, and polkit doesn't cover it. Options:
  - (a) a root-owned oneshot helper unit that remounts, copies a staged file from `/data`, syncs and remounts ro. `mobrod` starts it through a polkit rule limited to that unit.
  - (b) keep `/boot/firmware` mounted rw with `uid`/`gid`/`umask` and `flush`, so `mobrod` writes directly. Simpler, but the FAT is writable all the time.
  - (c) udisks2

  *(Recommendation: (a). It matches the privilege model's "narrowly scoped mechanism" and keeps the boot partition ro.)*

Acceptance ideas:
- Changing wifi through the save endpoint switches networks without a reboot.
- A broken wifi change recovers on its own.
- A corrupted file shows a readable error page, not a black screen.
- Power cut during a save: the next boot has either the old or the new config, never a broken one.
- A page loaded in the kiosk can't change the config through the save endpoint (a form POST and a `fetch` are both rejected), like the CDP origin check in `config-and-discovery`.

Risks:
- Writing to FAT on power loss can corrupt the config or the boot partition. Mitigation: rare writes, temp + fsync + rename, and the last good copy on `/data`.
- The FAT remount is a privileged action that polkit doesn't cover. Mitigation: Q4.3.
- Remote content in the kiosk browser calling localhost endpoints (cross-site request forgery). Mitigation: the preflight-only rule above, with its acceptance test.

## setup-wizard

**Goal:** a Pi with no usable network can be set up from a phone, and every setting can be changed without touching the SD card. This combines PLAN.md steps 5 and 6. It saves through `config-write`.

Tasks, hotspot and captive portal (step 5):
- Hotspot fallback through NetworkManager's AP mode with its built-in DHCP (shared mode), replacing `create_ap`. Shared mode needs `dnsmasq-base`, which `network-manager` only recommends, so it must be added to the package set.
- Captive portal:
  - a DNS redirect of all names to the Pi
  - answers to the Android, iOS and Windows connectivity-check URLs, so phones open the setup page on their own
- Fallback rules:
  - Configured wifi fails for N minutes → hotspot.
  - While in hotspot mode, retry the configured wifi now and then (optional).
- The status page shows the hotspot SSID and password, plus a QR code for joining the wifi and one for opening the setup page.
- A wifi scan through NetworkManager for the SSID list.
- The regulatory domain is set before the wifi comes up. `config-and-discovery` already does this at boot. Live changes need it too.
- Pi 3 check: the hotspot and scanning work on its older wifi chip.
- Port 80: `mobrod` listens on `127.0.0.1:8080` so far (base-image, Q3.5). The captive portal and the LAN wizard probably need port 80 and a LAN-facing listener. Use systemd socket activation: a `.socket` unit with `ListenStream=80` opens the port as root and hands the listener to `mobrod`. `mobrod` then keeps zero capabilities, as the privilege foundation requires. Giving it `CAP_NET_BIND_SERVICE` would break that foundation for no gain.

Tasks, wizard (step 6):
- UI design: phone first, since most users arrive through the hotspot.
- Pages and flow: one page per settings section that exists by then (network, discovery, advanced, plus display and screensaver if those changes came first), with a summary before saving. Later changes add their own pages (see "Settings added late").
- Server-side validation, shared with the config package.
- Live feedback: wifi scan results, "testing connection…", progress after saving.
- Localization, if wanted.

Open questions:
- Q5.1 Hotspot SSID and password: keep `MoBro_Configuration` and the IP `192.168.4.1`? Open network, or a password, maybe printed on screen?
- Q5.2 Should the wizard also be reachable over the LAN when the Pi is already connected (as in legacy)?
- Q5.3 What starts the hotspot: only no network configured or a failing connection, or also a manual action (a key combo, a long press on a touch screen)?
- Q6.1 Frontend approach: server-rendered HTML + htmx, a small SPA (Svelte / Preact) built to static files and embedded, or plain HTML/JS. There's no internet in hotspot mode, so everything is bundled. *(Recommendation: decide after a UI sketch. htmx or Svelte both fit.)*
- Q6.2 Authentication: anyone on the LAN can change the Pi's wifi today. A PIN shown on screen, a password, or LAN read-only / hotspot read-write?
- Q6.3 Languages: English only, or also German etc.?
- Q6.4 Styling: MoBro branding assets and a design system to follow?

Acceptance ideas:
- A fresh image with no config: the hotspot appears, a phone joins, the setup page opens on its own (Android and iOS), wifi is saved, and the Pi connects and finds MoBro.
- A wrong wifi password falls back to the hotspot.
- A fresh Pi can be fully set up from a phone without touching the SD card. Every setting that exists at that point can be edited, and there are no dead legacy fields.

Risks:
- Captive portal detection differs between phone OSes, so the wizard may not open on its own. Mitigation: test Android and iOS, and always show the URL and a QR code on screen.
- Pi 3 wifi chip limits (AP mode, scanning while in AP mode). Mitigation: test early in this change.
- No auth on the wizard: anyone on the LAN can reconfigure the Pi. Mitigation: Q6.2.

## display

**Goal:** HDMI and official DSI screens work without fiddling, including rotation and touch.

Tasks:
- Auto-detect connected outputs: HDMI (the Pi 4/5 have two ports), DSI and no screen.
- Rotation through labwc output config (kanshi / wlr-randr), with touch input mapped to the rotated output. The `resolution` sent to MoBro is the size after rotation.
- Resolution: auto by default, with an optional override if Q2.4 keeps it.
- Official DSI displays: the Touch Display 2 and the original 7" display. Check the auto-detect overlays on the Pi 4/5, and rotation and touch.
- Headless: a Pi with no screen still runs the hotspot and wizard (needs `setup-wizard`). Whether it also connects to MoBro is Q7.2. `config-and-discovery` currently stays on the status page while the screen size is 0x0.
- Chromium GPU acceleration on each model, and scaling for small screens.
- Settings in `device-config`: rotation, and the resolution override if kept.
- Touch on the DSI display: run the `kiosk` spec's touch scenarios from `base-image`, which couldn't be checked without a touch screen. Taps reach dashboard actions in every rotation, and a swipe or pinch neither navigates nor zooms. Also check whether a long press opens Chromium's context menu (base-image design, Risks).

Open questions:
- Q2.4 Keep manual HDMI resolution selection, or rely on auto-detection with only an optional override?
- Q7.1 Multiple screens (Pi 4/5 dual HDMI): mirror, primary only, or ignore?
- Q7.2 Behaviour with no screen attached? (Legacy detects this.)
- Q7.3 A zoom / scaling setting for small, high-DPI screens?

Acceptance ideas:
- On every test Pi, HDMI works at native resolution with 0/90/180/270 rotation.
- The DSI display works with correct touch in every rotation.

Risks: DSI rotation and touch mapping under Wayland may give a broken touch experience. Mitigation: test them explicitly in this change.

## device-api

**Goal:** a clean, versioned REST API with Pi metrics and device status, replacing legacy `web/api/*`.

Tasks:
- Endpoints under `/api/v1/` (first idea):
  - `system`: model, serial, version, uptime
  - `metrics`: CPU use per core, load, memory, temperature, throttling and undervoltage flags, clock, disk use, network throughput
  - `network`: interfaces, IPs, SSID, signal
  - `status`: daemon state, connected host
  - `config`: with secrets redacted
  - `logs`
  - actions: `restart-kiosk`, `reboot`, `shutdown`
- Metrics from `/proc` and `/sys`. Throttle flags through the firmware interface, which `config-and-discovery` already reads for logging.
- Side-effect actions (`restart-kiosk`, `reboot`, `shutdown`) follow `config-write`'s preflight-only rule. The LAN-facing listener (socket activation) and authentication come from `setup-wizard`.
- `restart-kiosk`: `mobrod` restarts `kiosk.service` through a polkit rule that allows `manage-units` for that one unit (Q1.6 option b). Restarting after a crash stays with the kiosk itself (base-image).
- `reboot` and `shutdown` through logind with polkit.
- An OpenAPI spec in the repo, replacing `rest_api_doc.txt`.
- Redact secrets (the wifi password) everywhere.
- No compatibility with the legacy `web/api/*` paths is needed: nothing calls them (Q3.10, answered in `config-and-discovery`).
- `logs` is the only way users can get logs off a device. With `persistent = true` (`config-and-discovery`), logs go to ext4 `/data`, which Windows can't read, and normal mode has no SSH. Legacy offered `/api/log`. So `device-api` must ship before `release`, and until then support can only get logs through developer mode.

Open questions:
- Q8.1 Who uses this: the MoBro desktop app (showing Pi stats in MoBro?), users for debugging, or both? This decides the format and the stability guarantees.
- Q8.2 Pull only (REST), or also push (WebSocket / SSE)?
- Q8.3 A Prometheus `/metrics` endpoint as well?
- Q8.4 Authentication (shared answer with Q6.2).

Acceptance ideas: documented endpoints, unit tests for the parsers, and numbers that match `top` / `vcgencmd` on the test Pis.

Risks: no auth on the API means anyone on the LAN can reboot or reconfigure the Pi. Mitigation: Q8.4.

## screensavers

**Goal:** a new set of screensavers, embedded in `mobrod`, shown after a delay while MoBro isn't connected.

Tasks:
- **Trigger:** after the configured delay while disconnected (not found or connection lost). This finishes PLAN.md step 3's acceptance item "kill MoBro → the 'lost' status page, then the screensaver after the delay".
- **Settings** in `device-config`: screensaver, delay and custom URL (legacy `display_screensaver`, `display_delay`).
- **Review the legacy set:**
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
- **Performance budget:** smooth on the Pi 3 and Zero 2 W. Measure CPU and GPU load, and avoid heavy canvas work.
- **Parameters** from the config, e.g. 12/24 h, colours, and locale/timezone for the clocks.
- **Burn-in protection** (movement) for OLED-type panels?

Open questions:
- Q9.1 Which screensavers to keep, drop or add?
- Q9.2 Can screensavers show Pi metrics (the `device-api` data)?
- Q9.3 Unsplash and other online content: keep them, given that some setups have no internet?
- Clock without network time (new, from the plan review). The Pis have no battery-backed clock (except the Pi 5), and the root is read-only, so systemd-timesyncd's saved time is reset on every boot. Each boot starts at the image build date until NTP syncs, and on a LAN without internet it never syncs: a clock screensaver shows a time months off, and log timestamps are wrong. Binding timesyncd's state directory to `/data` doesn't help: timesyncd starts before `/data` is mounted, and it saves the time only after an NTP sync. Options:
  - (a) save and restore, like `fake-hwclock`: `mobrod` writes the time to `/data/mobro` every 15 minutes and on stop, and `mobrod apply` (root, at boot) moves the clock forward to it if it's behind. Time never goes backwards, but the time the device was off is lost.
  - (b) (a), plus setting the clock from the HTTP `Date` header of MoBro's `/discover` reply when NTP never synced. This gives the right time on offline LANs, but needs a privileged set-time path (polkit and timedated, which refuses manual time while NTP is on) and a desktop app that sends `Date`.
  - (c) hide the clock screensavers, or mark the time as unsynced, until NTP has synced.

Acceptance ideas: every shipped screensaver runs smoothly on the Zero 2 W and Pi 3 for 24 h without memory growth. This builds on the 24-hour measurements in `base-image` and `config-and-discovery`.

Risks: updates are by reflash only, so Chromium and the OS stay unpatched for a long time while the kiosk may load internet content (custom URL, Unsplash). Mitigation: regular releases, and maybe an "update available" notice (Q10.3).

## usb-gadget

**Goal:** bring back legacy USB gadget networking (`network_mode=usb`): a Pi on the PC's USB port gets power and network over one cable, and finds MoBro on the PC through that link. This was deferred from `config-and-discovery` (Q2.3), which ships without it, so until then the users who need it stay on 12.x.

Tasks:
- `config.txt`: `dtoverlay=dwc2` (peripheral mode) on boards that support it, and the gadget driver (`g_ether`, or a configfs gadget for both RNDIS and NCM).
- A NetworkManager profile for `usb0`, written by `mobrod apply` when the setting is on.
- Addressing on the USB link: the Pi runs a DHCP server on `usb0` (NetworkManager shared mode, which needs `dnsmasq-base`, as in `setup-wizard`), or both sides use link-local addresses. Discovery then also has to sweep that link, which the sweep currently skips for `169.254/16`.
- A setting in `device-config`, e.g. `[network] usb = true`.
- `docs/config.md`: which boards and ports work, and how Windows sees the device.

Open questions:
- How the setting switches the USB port. Options:
  - (a) `dtoverlay=dwc2` (OTG mode) always in `config.txt`, with the gadget loaded at runtime by `mobrod apply` only when the setting is on. No write to the boot partition and no reboot, so the change depends only on `config-and-discovery`. Check that USB host mode (e.g. the Zero 2 W's OTG ethernet adapter) still works with it.
  - (b) the setting adds `dtoverlay=dwc2,dr_mode=peripheral` to `config.txt`. That's a FAT write and a reboot, so the change needs `config-write` (Q4.3).

  *(Recommendation: try (a) first. It keeps the change independent of `config-write`.)*
- Which boards: Zero 2 W only (the common case: one cable), or also the Pi 4 / Pi 5 through their USB-C port?
- RNDIS or NCM: Windows 10/11 have drivers for both. Which one works without user action on current Windows?
- Addressing: DHCP from the Pi (a fixed subnet like legacy `config/usb0`) or link-local?

Acceptance ideas:
- A Zero 2 W powered only from a Windows PC's USB port finds MoBro on that PC and shows it, with no other network.
- With the setting off, `usb0` doesn't exist and the USB port behaves as before.

Risks: Windows driver behaviour for USB network gadgets has changed between versions. Mitigation: test on current Windows 10 and 11.

## release

**Goal:** a releasable image and documentation, and `rewrite` merged into `master`.

Tasks:
- **Version and tags** per the versioning foundation: `v2.0.0`, and the version is always exactly `MAJOR.MINOR.PATCH`. The version is compiled into `mobrod` and sent to MoBro in the kiosk URL (already done in `base-image` and `config-and-discovery`). Restart `CHANGELOG.md` for the new line.
- **Beta builds** (if Q10.2 says yes) can't use a pre-release suffix like `2.0.0-beta.1`: `make image` rejects it, because the desktop app recognises the 2.x line by the three-part form. How betas are numbered is part of Q10.2.
- **Package pinning:** reproducible package snapshots, which `base-image` left out.
- **License and source obligations:** the image ships GPL software (the kernel, many Debian packages) as a binary download, and whoever distributes it must offer the matching source. Publish the exact package list with versions for each release, point to the matching Debian and Raspberry Pi source archives (pinning makes this exact), and add the licenses of shipped assets (fonts, screensaver artwork) to the release notes.
- **Release checklist:**
  - build
  - the full test matrix, run by hand from the checklist in `docs/testing.md`
  - checksums
  - a compressed `.img.xz`
- **Raspberry Pi Imager:** a custom OS list JSON, so users can pick "MoBro" in Imager. `base-image` ignores Imager's customisation files (`user-data`, `network-config`), which is PLAN.md Q2.5 option (c). So the MoBro entry must leave out `init_format`: that turns off Imager's customisation dialog. With it, a user could enter wifi there, and it would be silently ignored. Acceptance: Imager offers no customisation for the MoBro entry.
- **README rewrite:** quick start, supported hardware, config reference, troubleshooting, legacy image link.
- **Merge** `rewrite` into `master`, after the `legacy` branch exists (maintainer tasks), then delete `rewrite`.

Open questions:
- Q10.1 Where are images hosted (GitHub Releases, mod-bros.com)?
- Q10.2 A beta phase with users before the switch? If so, how are betas numbered, given that versions can't carry a suffix?
- Q10.3 Since updates are by reflash only, should `mobrod` check for newer releases (e.g. GitHub Releases) and show an "update available" notice on the status page and in the API?

Acceptance ideas: a new user goes from download to MoBro on screen following only the README, on all four test models.

Risks:
- Reflash-only updates leave Chromium and the OS unpatched for years. Mitigation: regular releases, Q10.3.
- Imager support for custom images has known issues (rpi-image-gen issue #182). Mitigation: test the OS list JSON with the current Imager.

## spi-screens (deferred, unsupported)

Only after `release`. Evaluate whether GoodTFT / Waveshare SPI screens can work on Trixie + KMS + Wayland. Possible routes are the upstream `mipi-dbi` / tinydrm overlays per screen, or letting the vendor scripts run with a big warning. The scope is decided then.

## Legacy feature mapping

What happens to each legacy feature (from `master`), and which change handles it.

| Legacy feature / file | Fate | Change |
|---|---|---|
| `service/mobro.sh` | Rewritten as `mobrod` | `config-and-discovery`, `mdns-discovery`, `setup-wizard` |
| `scripts/apply_new_config.sh` | Apply at boot, then live apply in `mobrod` | `config-and-discovery`, `config-write` |
| `scripts/fsmount.sh`, OverlayFS toggling, `/mobro` partition | Permanent read-only root, `/data` and developer mode | `base-image` |
| lighttpd + php-fpm, `web/mobro/wizard.php`, `save.php` | `mobrod` HTTP + new wizard | `setup-wizard` |
| `web/api/*` | Rebuilt in `mobrod` | `device-api` |
| `web/screensavers/*` | Redone | `screensavers` |
| `resources/*.png` status images, `feh` | HTML status pages | `base-image`, `config-and-discovery` |
| `create_ap` hotspot | NetworkManager hotspot + captive portal | `setup-wizard` |
| `wpa_supplicant` config, `iwlist` scans | NetworkManager keyfile at boot, then D-Bus | `config-and-discovery`, `config-write`, `setup-wizard` |
| `tvservice`, `xdpyinfo`, X11, matchbox | labwc / Wayland tooling | `base-image`, `display` |
| Overclocking (`getOverClocks`, `overclock()`) | Dropped | none |
| Custom `config.txt` lines (`/tmp/mobro_configtxt`) | Dropped: users edit `config.txt` directly (Q2.7) | `config-and-discovery` |
| USB gadget networking (`config/g_ether.conf`, `config/usb0`) | Deferred (Q2.3) | `usb-gadget` |
| Display driver scripts (GoodTFT/Waveshare) | Deferred, unsupported | `spi-screens` |
| `splashscreen.service` (`fbi` splash image) | Clean boot: quiet kernel, logo splash, no console text | `base-image` |
| `shutdownlog.service` | `mobrod` logging and graceful shutdown | `config-and-discovery` |
| `sudo arp-scan` | Dropped: the sweep reads the kernel neighbour table (Q3.9) | `config-and-discovery` |
| `reset.sh` release cleanup | Unnecessary: images are built clean | none |
| `/mobro/skip_service` | Developer mode, which doesn't start `mobrod` | `base-image` |
| Pi model detection duplicated in PHP and Bash | One implementation in Go (`/proc/device-tree/model`) | `config-and-discovery` |

## References

- rpi-image-gen: https://github.com/raspberrypi/rpi-image-gen
- Cloud-init on Raspberry Pi OS (Trixie): https://www.raspberrypi.com/news/cloud-init-on-raspberry-pi-os/
- Imager + rpi-image-gen cloud-init issue: https://github.com/raspberrypi/rpi-image-gen/issues/182
- Firmware overlays (`disable-bt` and others): https://github.com/raspberrypi/firmware/blob/master/boot/overlays/README
- Legacy architecture: `git show master:CLAUDE.md` (describes the pre-rewrite codebase)
