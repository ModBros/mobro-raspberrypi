# Tasks

## 1. Contract questions

- [x] 1.1 Answer the two open contract questions:
  - PLAN.md Q3.6: the app displays `version` and doesn't compare it. It will tell the 2.x line from legacy 12.x by the three-part `MAJOR.MINOR.PATCH` form.
  - PLAN.md Q3.10: nothing calls the legacy Pi HTTP API on port 80.

  Both answers are in design.md (Risks) and removed from `docs/roadmap.md`. No change on the app side is needed for this change.

## 2. Config package

- [ ] 2.1 Implement `daemon/internal/config`: file lookup (`mobro.toml`, then `mobro.toml.txt`), BOM stripping, strict TOML decoding, defaults, and validation that collects every problem with its line and key. Verify: table-driven tests cover BOM + CRLF, an unknown key, an unknown section, `version = 2`, wifi without country, a 7-character password, a 60-character password that is 70 bytes in UTF-8 (rejected), a 63-byte password (accepted), a 64-hex password, a password or SSID with a control character, a 33-byte SSID, an unknown timezone, manual mode without IP, a missing file, and a password value never appearing in any error string. Syntax errors and unknown keys carry their line, and value errors carry `[section] key`.
- [ ] 2.2 Write the default `image/.../mobro.toml` with every setting commented out and documented, and install it on the boot partition. Add a test that parses this exact file and checks it yields the defaults. Verify: the test passes, and the file is on the boot partition of a built image.
- [ ] 2.3 Write `docs/config.md`: every setting, its defaults and validation, the WPA3-only limitation, and a table mapping legacy `mobro_config` keys to new ones. The legacy table says that `network_mode=usb` waits for the `usb-gadget` change (users who need it stay on 12.x), that `mobro_configtxt` is dropped in favour of editing `config.txt`, and that the password may be given as the 64-hex PSK instead of the passphrase. Verify: every key in the config struct appears in the doc (checked by a test that greps the doc for each key).

## 3. Boot-time apply

- [ ] 3.1 Implement `mobrod apply`:
  - the wifi NetworkManager keyfile (0600, route metric 600, `hidden`, open or `wpa-psk`), with GLib key file escaping
  - the timezone
  - loading `cfg80211`, `iw reg set` and `rfkill unblock wifi`
  - creating `/data/mobro` and `/data/log/journal` with their owners and modes when `/data` is mounted
  - the persistent journal: create the `/var/log/journal` mount point, bind mount + `journalctl --flush`, skipped when `/data` isn't mounted, with no journald drop-in. When persistence is off and `/var/log/journal` exists, `journalctl --relinquish-var` and remove it.

  Unit-test the generated keyfile content and the generated file paths against a temp root. Include passwords and SSIDs with `\`, a leading space, `;`, `#` and non-ASCII characters, checking that GLib's unescaping gives back the original value. Verify: `go test ./...` passes.
- [ ] 3.2 Do the system changes:
  - Add `system/systemd/mobro-apply.service` (root oneshot, `After=data.mount`, `Before=NetworkManager.service avahi-daemon.service network-pre.target`).
  - Add `wpasupplicant`, `iw`, `rfkill` and `wireless-regdb` to the package set, and mask `systemd-rfkill.service` and `systemd-rfkill.socket`.
  - Change `mobrod.service` to `ExecStart=mobrod run` with `ReadWritePaths=-/data/mobro` and `After=data.mount mobro-apply.service` (ordering only), keeping the developer-mode condition from base-image. No tmpfiles entry: `mobrod apply` creates the directories (design.md decision 1).
  - Change the `/boot/firmware` mount options to `gid=mobro,fmask=0137,dmask=0027`.

  Verify on a Pi 4, in test mode except where developer mode is named:
  - wifi connects from the file on boot
  - a password containing `\` and a space connects
  - `iw reg get` shows the configured country
  - `timedatectl` shows the timezone
  - `sudo -u kiosk cat /boot/firmware/mobro.toml` is denied
  - in developer mode, wifi connects from the file, SSH works, and `mobrod` isn't running
  - `mobrod` starts and discovery works with `/data` wiped
  - on a freshly flashed card, `/data/mobro` exists on the data partition after the first boot (check with `/data` unmounted: nothing at `/data/mobro` in the RAM layer)
  - `systemd-analyze critical-chain mobro-apply.service` lists `data.mount` before it
- [ ] 3.3 Verify on a Pi 4, in test mode, that the password never leaks: `journalctl -b | grep -F "<password>"` finds nothing. With `persistent = true`, the previous boot's log is available after a reboot and `/data/log/journal` stays under 32 MB. With `false`, only the current boot's log is available. Then boot once in developer mode with `persistent = true`, add `overlay=on` to `mobro-dev` to switch to test mode, set `false` and reboot: `/var/log/journal` doesn't exist, and only the current boot's log is available.
- [ ] 3.4 Verify on the Pi 3, Zero 2 W and Pi 4 that the regulatory domain takes effect for brcmfmac (`iw reg get`, and a channel 13 network with `country = "AT"`). Apply the fallback from design.md if needed.

## 4. Device identity

- [ ] 4.1 Implement serial, model and URL building (`daemon/internal/device`). Verify with tests:
  - the serial is parsed from captured 12.x and Trixie `cpuinfo` samples
  - the trailing NUL is trimmed from the model
  - the exact kiosk URL from the `mobro-client` spec scenario, with `%20` and the parameter order
  - a model containing `+`, `&` and `=` comes out as `%2B`, `%26` and `%3D`
- [ ] 4.2 On a board that still runs 12.x, record the `uuid` it sends (from the URL in its log). Then flash 2.0.0 and compare. Verify: the values are identical, and the desktop app shows the board as the same device.

## 5. Fake MoBro

- [ ] 5.1 Add `daemon/cmd/fakemobro` (`/discover` key check with `200`/`403`, and `/` echoing the query). Verify: tests hit it via `httptest`, and the binary runs on Windows and the Pi.

## 6. Discovery and health

- [ ] 6.1 Implement the state machine and manual/auto rounds (`daemon/internal/discovery`), with the HTTP client settings from design.md. Verify with tests against fake MoBro instances:
  - manual mode accepts `403`
  - auto mode skips `403` and connects to the `200` host
  - the last host is tried first and no sweep happens when it answers
  - the first `200` wins and cancels the rest
- [ ] 6.2 Implement the sweep: interface/prefix enumeration with the /22 cap, one deduplicated host set across interfaces, neighbour-table ordering, waves of 64, and the last host re-probed before each wave. Verify with tests:
  - `10.0.5.7/16` yields the `10.0.4.0/22` host list
  - two interfaces in the same /24 sweep each host once
  - neighbour entries come first
  - the last host is probed as part of every wave (not before it), and a `200` from it ends the sweep
  - a /24 sweep with no responders, against a dialer that simulates timeouts, finishes within the 15-second budget. The dialer's timeouts are injected and scaled down, so the test doesn't wait for real.
- [ ] 6.3 Implement last-host persistence (temp + fsync + rename, write on change only, quiet failure when `/data` is missing). Verify with tests:
  - a second identical write doesn't touch the file
  - a missing directory makes discovery start with the sweep, without an error

  On a device, check that the first request after a reboot goes to the stored IP.
- [ ] 6.4 Implement the health loop (10 seconds, 3 failures mean lost, no key, `200`/`403` reachable) and reconnect. Verify with tests using a controllable fake clock and fake server:
  - 2 failures keep CONNECTED
  - 3 failures move to LOST and restart discovery
  - recovery returns to CONNECTED

## 7. Browser control

- [ ] 7.1 Add the remote-debugging flags to the kiosk's Chromium launch (`127.0.0.1:9222`, no allow-origins, keeping `--user-data-dir`). Verify on a device:
  - port 9222 is listening on `127.0.0.1`
  - connecting to port 9222 from the LAN is refused
  - a page in the kiosk that opens `ws://127.0.0.1:9222/...` is rejected
- [ ] 7.2 Implement the CDP client and reconcile loop from design.md decision 5:
  - `/json` target lookup
  - `Runtime.evaluate` of origin + screen size, with a 2-second timeout
  - origin-only comparison
  - `Page.navigate`, then a 15-second grace period, ended early by a change of the desired URL
  - `Browser.close` only after 30 seconds of continuous failures outside the grace period

  Verify with tests against a fake CDP endpoint:
  - a different origin triggers navigate, the same origin doesn't
  - `chrome-error://chromewebdata` triggers navigate
  - an evaluate that never answers triggers navigate after the timeout, and `Browser.close` only after 30 seconds of failures past the grace period
  - an evaluate that times out for 10 seconds right after a navigate, then answers with the right origin, causes no second navigate and no `Browser.close`
  - a change of the desired URL during the grace period navigates at once
  - a changed screen size triggers exactly one navigate with the new `resolution`
  - a `0x0` screen size never navigates to MoBro

  On a device, check that the browser PID stays the same across status → MoBro → status.
- [ ] 7.3 Verify crash restore on a device while MoBro is shown:
  - killing the Chromium browser process brings MoBro back within 20 seconds without a discovery round
  - killing only the page's renderer process ("Aw, Snap!") brings MoBro back within 20 seconds

## 8. Status page

- [ ] 8.1 Add `/api/state` and the status page (states, IPs, hostname, SSID, mode, version, config problems, `/data` mounted; no password field in the state struct). Verify with a handler test that the JSON never contains the password. On a device, check the "no network", "wifi failed" (wrong password), "config error" and "storage unavailable" (`/data` wiped) pages.
- [ ] 8.2 Add state-transition logging with temperature and throttle flags. Verify: `journalctl -u mobrod` shows each transition with both values on a Pi 4.
- [ ] 8.3 Add graceful shutdown from design.md decision 8. Verify with a test that cancelling the context stops the run loop and the HTTP server within 2 seconds. On a device, `systemctl stop mobrod` returns within 3 seconds, and the journal shows the stop line with the last state.

## 9. Acceptance on hardware

- [ ] 9.1 Extend `docs/testing.md` with every scenario of this change's specs, and run it on the Pi 3, Zero 2 W and Pi 4 against the current MoBro desktop release and `fakemobro`. Checks that need a shell run in test mode, as in base-image. Cover at least:
  - cold boot to MoBro, recording the measured time against the 60- and 90-second limits
  - closing MoBro shows "connection lost" within 45 seconds
  - restarting MoBro reconnects within 30 seconds, also with ethernet and wifi both connected to the same subnet
  - the PC changing its IP
  - booted without a screen: the status page stays until a screen is attached, then MoBro loads with its `resolution`
  - the screen swapped for one with a different size while MoBro is shown: MoBro reloads once with the new `resolution`
  - the renderer killed while MoBro is shown
  - on the Zero 2 W, a cold load of the MoBro dashboard causes no browser restart (`journalctl -u kiosk`)
  - `/data` wiped: the device still finds and shows MoBro
  - manual mode
  - a foreign-key MoBro is skipped
  - ethernet is preferred over wifi
  - the edited-file-on-PC flow
  - the `mobro.toml.txt` flow

  Verify: the checklist is filled in for the three boards, with the Pi 5 marked pending.
- [ ] 9.2 In test mode, run the 24-hour memory measurement from base-image again on the Zero 2 W, this time with the current MoBro desktop release's default dashboard shown. Log `MemAvailable`, overlay tmpfs use and the number of renderer and browser restarts every 10 minutes to `/data`, and record the results in `docs/testing.md`. Verify: `MemAvailable` is at least 100 MB at 24 hours, and MoBro is still shown.

## Workflow follow-up

- Archive only after `base-image` is archived, because this change adds requirements to its `kiosk` spec.
