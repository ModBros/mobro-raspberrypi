# Tasks

## 1. Repo scaffolding

- [ ] 1.1 Add `VERSION` containing `2.0.0`, and add `out/` and the build work directory to `.gitignore`. Verify: `git status` stays clean after a build.

## 2. Build host

- [ ] 2.1 Set up the Pi 4 build host: Pi OS Trixie arm64, ideally on an SSD, plus git, Go and the rpi-image-gen dependencies. The repo gets there with `git pull` on the Pi. Document the setup in `docs/build.md`, including the test hardware from design.md (Foundations): the micro-USB OTG ethernet adapter for the Zero 2 W, and a USB keyboard and mouse. Verify: rpi-image-gen's own `trixie-minbase` example builds and boots on the Pi 4, and a Zero 2 W gets an address through the adapter.

## 3. Spike: layout and read-only root (time box: 3 working days)

- [ ] 3.1 Create `image/` with a YAML config based on Trixie minbase, an empty `mobro` layer, and a custom MBR layout: FAT32 boot 512 MB, ext4 root, ext4 data 128 MB, first-boot resize removed. Verify: `lsblk -f` on the booted Pi 4 shows the three partitions with the right types and sizes, unchanged after a second boot.
- [ ] 3.2 Add initramfs + overlayroot (`auto_initramfs=1`) and the `local-bottom/mobro-mode` script from design.md. In the spike it already mounts the boot partition for real (found from the root's `PARTUUID`, with `vfat` and the NLS modules listed in `/etc/initramfs-tools/modules`) and records whether `mobro-dev` exists, but always writes `overlayroot="tmpfs:recurse=0"` to `/conf/conf.d/overlayroot`. Make sure `cmdline.txt` has no `overlayroot=` and no bare `ro`, has `fsck.repair=yes`, and that the image has no `/etc/overlayroot.conf`. Add the fstab entries, all by `PARTUUID` (`<disk id>-01/-02/-03`): `/boot/firmware` ro, `/` `defaults,noatime` (no `ro`, design.md decision 2), `/data` `rw,noatime,nofail,x-systemd.device-timeout=5s` with pass `2`. Verify on the Pi 4:
  - `findmnt /` shows an overlay
  - a file touched in `/etc` is gone after a reboot
  - a file in `/data` survives
  - writing to `/boot/firmware` fails
  - with `mobro-dev` placed on the boot partition, the initramfs records that it found the file
  - with the `/data` partition wiped (`wipefs`), the device still boots to a login-less system with no emergency shell, and `systemd-analyze blame` shows no device wait for it (`data.mount` fails within a few seconds, not after 90)
  - with `/data` damaged so that only `fsck -y` repairs it (e.g. a cleared inode bitmap block via `debugfs`), the next boot repairs and mounts it
- [ ] 3.3 Boot the spike image on the Pi 3 and Zero 2 W. Verify: both reach a login-less boot with the overlay root active.
- [ ] 3.4 Record the outcome in design.md:
  - **If it works:** update decisions 2–4 with what the spike found (MBR, three partitions, `/data` nofail with `fsck.repair=yes`, overlayroot with the mode chosen per boot through `/conf/conf.d/overlayroot` and `recurse=0`, the boot partition lookup and modules, the two initramfs scripts).
  - **If not:** replace decision 1 and the image-build foundation with the pi-gen fallback and the reason, and adjust this task list before continuing.

  Verify: design.md describes what the spike image actually does.

## 4. `mobrod` skeleton

- [ ] 4.1 Create the Go module in `daemon/` with `cmd/mobrod`: an embedded status page (logo + version) served on `127.0.0.1:8080`, with the version injected via `-ldflags`, and `READY=1` sent to `$NOTIFY_SOCKET` after the listener is open (skipped when the variable is unset). Add a handler test that checks the page contains the version, and a test that the ready message arrives on a test socket only after the port accepts connections. Verify: `go test ./...` passes, and `GOOS=linux GOARCH=arm64 go build ./cmd/mobrod` succeeds on Windows.
- [ ] 4.2 Add `system/systemd/mobrod.service` (user `mobro`, `Type=notify`, the hardening options and `Restart=always` from design.md) and install it from the `mobro` layer. Verify on a device:
  - `systemctl status mobrod` is active as `mobro`
  - `curl` to port 8080 on the LAN IP from another PC is refused
  - after `kill -9` on `mobrod`, it's active again within 5 seconds

## 5. Base system layer

- [ ] 5.1 In the `mobro` layer, create the users `mobro`, `kiosk` and `dev` as in design.md, and install the package set from design.md decision 10. Make sure cloud-init and the first-boot user setup aren't installed or enabled. Verify:
  - `dpkg -l | grep -E "cloud-init|userconf"` is empty in the image
  - a `user-data` file on the boot partition has no effect
  - `fc-list` lists at least one font
  - `ip link show wlan0` succeeds on the Pi 3, Zero 2 W and Pi 4 (wifi firmware present), and `/dev/dri/card*` exists (KMS driver loaded)
  - `/usr/share/zoneinfo/Europe/Vienna` exists (`tzdata` is installed)
  - `timedatectl` shows `System clock synchronized: yes` within a minute of getting internet access
  - `locale` shows `LANG=C.UTF-8` with no errors, and the `locales` package isn't installed
  - `bluez` isn't installed and `/sys/class/bluetooth` is empty or missing (Pi 3, Zero 2 W, Pi 4; Pi 5 when available)
  - `systemctl list-units --type=service --state=running` matches the allowlist in `docs/testing.md`
- [ ] 5.2 Configure journald (`Storage=auto`, `RuntimeMaxUse=16M`, `SystemMaxUse=32M`, no `/var/log/journal` in the image) and NetworkManager (`[connection] ipv4.dhcp-client-id=mac`, `[main] autoconnect-retries-default=0`). Verify:
  - `journalctl --disk-usage` stays under 16M, and `/var/log/journal` doesn't exist
  - the router shows the same lease across two reboots
  - with the DHCP server off for 10 minutes after boot, the device gets an address within 1 minute of turning it back on
- [ ] 5.3 Write `system/initramfs/init-bottom/mobro-identity` (`PREREQ="overlayroot"`), which writes `/etc/machine-id`, `/etc/hostname` and `/etc/hosts` (`127.0.1.1 mobro-<suffix>`) from the board serial into `${rootmnt}`, and remounts it rw first when overlayroot is disabled. Verify:
  - the hostname is `mobro-<last 4 hex>` and the machine ID is identical across two reboots of one board, and different on a second board
  - with no network, `getent hosts $(hostname)` answers at once, and `sudo true` in developer mode prints no "unable to resolve host" warning
- [ ] 5.4 Check the built image for per-device state. Verify: the mounted root partition has no SSH host keys, an empty or missing `/etc/machine-id`, and no account with a usable password.
- [ ] 5.5 Add the watchdog drop-in (`RuntimeWatchdogSec=15`). Verify: `systemctl show -p RuntimeWatchdogUSec` shows 15 s, and after `echo c > /proc/sysrq-trigger` the board reboots on its own within 1 minute.

## 6. Developer mode

- [ ] 6.1 Extend `mobro-mode` to write `overlayroot="disabled"` when `/boot/firmware/mobro-dev` exists and has no `overlay=on` line (BOM and `\r` stripped first). Verify:
  - with the file present, a file in `/etc` survives a reboot, and the hostname and machine ID are still the serial-derived ones
  - with the file removed, the root is read-only again
  - with `overlay=on` in the file, `findmnt /` shows the overlay and a file in `/etc` is gone after a reboot, also when the file was saved by Notepad with a BOM and CRLF and `overlay=on` is its first line
- [ ] 6.2 Add `mobro-dev.service` (strips a BOM and `\r` first, keys from `mobro-dev` into `authorized_keys`, `password=` line via `chpasswd` on stdin, otherwise `passwd -l dev`, `ssh-keygen -A`, creates `/run/mobro-dev-hold` unless the file has `overlay=on`), the `mobrod.service` condition on that file, `/etc/sudoers.d/dev` (`NOPASSWD`), the `ssh.service` condition drop-in and `sshd_config.d/mobro.conf`, and mask the other gettys. Verify:
  - port 22 is refused without the flag
  - on the first developer-mode boot of a freshly flashed card, `ssh.service` is active and host keys exist under `/etc/ssh`
  - a flag file saved by Windows Notepad (BOM + CRLF) with a comment-less key and `password=` works for both key and password login
  - with the flag, `systemctl is-active mobrod` is `inactive`, and after `sudo rm /run/mobro-dev-hold && sudo systemctl start mobrod` it's `active`
  - without the flag, `mobrod` starts as usual
  - with `overlay=on` in the flag (test mode), `mobrod` starts as usual and key login as `dev` works
  - with only a key in the flag, key login as `dev` works and `sudo -n true` succeeds
  - with `password=`, password login works
  - after the line is removed and the device reboots, the old password is rejected
  - `journalctl -b | grep -F "<password>"` finds nothing
- [ ] 6.3 Write `docs/development.md` covering the dev loop: enable developer mode, cross-compile on Windows, `scp`, `systemctl restart mobrod`. Also cover test mode: when to use it (every check of normal-operation behaviour), and that its SSH host keys change on every boot. Verify by following it once end to end.

## 7. Kiosk

- [ ] 7.1 Add `system/systemd/kiosk.service` (user `kiosk`, tty1, `PAMName=login`, `Restart=always`, `After=mobrod.service`) and the labwc config with an `autostart` Chromium loop and the flags from design.md. Verify: after boot, the status page is fullscreen on HDMI on the Pi 4 with no browser UI, and every compositor and browser process runs as `kiosk`. Over 10 cold boots, the status page appears every time, never Chromium's error page.
- [ ] 7.2 Ship the transparent cursor theme and set `XCURSOR_THEME`. Ship the Chromium policy file `/etc/chromium/policies/managed/mobro.json` from design.md decision 6. Make sure no idle or blanking daemon is installed. Verify:
  - after 30 minutes with no input, the page is still visible and no cursor is shown
  - `chrome://policy` lists the policies as applied
  - a German-language test page loaded by hand in developer mode shows no translate bubble
- [ ] 7.3 Lock down input, keeping clicks, taps and typing on the page (design.md decision 6, Input):
  - the policies `DeveloperToolsAvailability`, `PrintingEnabled`, `AllowFileSelectionDialogs` and `DownloadRestrictions`
  - the flags `--overscroll-history-navigation=0` and `--disable-pinch`
  - labwc `rc.xml` with one keybind with no action, only the `Client` focus mousebinds, and no menus
  - `XKB_DEFAULT_OPTIONS=srvrkeys:none` for the session

  Verify on the Pi 4 with a USB keyboard and mouse, on a test page with a button and a text field loaded by hand in test mode:
  - clicking the button runs its action, and typing reaches the text field
  - F12, Ctrl+Shift+I, Ctrl+O, Ctrl+P and Ctrl+S open nothing
  - Alt+Tab and Alt+F4 do nothing, and a click during the 1-second Chromium restart gap opens no menu
  - Ctrl+Alt+F2 and Ctrl+Alt+F3 don't leave the kiosk
  - Ctrl+W brings the page back within 15 seconds
  - whether a right-click opens Chromium's context menu, recorded in `docs/testing.md` (design.md Risks)

  The touch scenarios are checked on the DSI display in `display`, because no touch screen is on hand before then.
- [ ] 7.4 Verify crash recovery: `kill -9` on Chromium, then on labwc, each brings the status page back within 15 seconds, with no "Restore pages?" bubble or other browser UI.
- [ ] 7.5 Boot the Pi 4 and the Zero 2 W without a screen. Verify:
  - over 30 minutes, `journalctl -u kiosk` shows at most one kiosk restart a minute on average. If labwc or Chromium exit without an output, add the restart backoff from design.md decision 11 and re-verify.
  - a screen plugged in afterwards shows the status page within 15 seconds, without a reboot

## 8. Clean boot

- [ ] 8.1 Ship `config.txt` from the `mobro` layer: the Pi OS Trixie default copied as it is, plus a MoBro block under `[all]` with `disable_splash=1` and `dtoverlay=disable-bt` (design.md decision 8). Check that the copied default has `dtoverlay=vc4-kms-v3d`, `auto_initramfs=1`, `display_auto_detect=1`, `arm_boost=1` and the `[cm4]`/`[cm5]` USB lines, and record any difference from the expected list in design.md. Also ship `cmdline.txt` (quiet flags, `console=tty3`; no `overlayroot=` and no bare `ro`, see design.md decision 3). Add the Plymouth logo theme, which quits when `kiosk.service` starts. Verify: a recorded cold boot on HDMI shows only black or the splash until the status page appears. If Plymouth delays the first frame by more than 2 seconds, drop it and re-verify. Also verify that `diff` against the Pi OS Trixie default `config.txt` shows only the MoBro block.

## 9. Build command

- [ ] 9.1 Add the `Makefile` with `make image`: arm64 host check, `VERSION` format check (`MAJOR.MINOR.PATCH` only), `go build` with the version, rpi-image-gen with `-S image/`, output `out/mobro-$(VERSION)-arm64.img`. Update `docs/build.md`. Verify:
  - a fresh clone on the build host produces `out/mobro-2.0.0-arm64.img`
  - `make image` on a non-arm64 host fails immediately with a clear message
  - with `VERSION` set to `2.0.0-beta.1`, `make image` fails immediately with a clear message

## 10. Acceptance on hardware

- [ ] 10.1 Create `docs/testing.md` with a checklist covering every scenario in this change's specs, and run it on the Pi 3, Zero 2 W and Pi 4. Every check of normal-operation behaviour that needs a shell runs in test mode (`overlay=on`), never in plain developer mode. The checklist says for each check which mode it runs in, and the running-services allowlist names `ssh.service` as the one extra in test mode. The Zero 2 W is reached through the USB ethernet adapter. Mark the Pi 5, Pi 400/500 and Compute Modules as pending until that hardware is available. Verify: the checklist is filled in for the three available boards.
- [ ] 10.2 In test mode, run the 24-hour memory measurement on the Zero 2 W (`MemAvailable` and overlay tmpfs use every 10 minutes, logged to `/data`). Then, still in test mode, point Chromium by hand at a running MoBro desktop app and log the same values for at least 4 hours. Record both results in `docs/testing.md`, and decide on zram and Chromium flags if needed. Verify: `MemAvailable` is at least 100 MB at 24 hours with the status page. With MoBro shown, the measurement either stays at or above 100 MB, or `docs/testing.md` names what `config-and-discovery` must change before it starts.

## Workflow follow-up

- Archive `base-image` before `config-and-discovery`, so that change's `kiosk` additions apply to the main spec.
- Re-run the checklist from 10.1 on the Pi 5 when it arrives.
