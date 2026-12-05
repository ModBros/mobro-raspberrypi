# Design

## Context

See `proposal.md` for the motivation. The branch `rewrite` has no application code yet. The fixed constraints are the foundations below.

### Foundations

These were decided before OpenSpec was adopted, in `PLAN.md` and the former decision records D1–D18 (both are in git history at commit `6cf3c6f`). Question numbers such as "Q5.1" refer to that version of `PLAN.md`. They bind every later change. A change that revisits one says so in its proposal and gives the new decision and its reasons in its design. The short form is in `openspec/config.yaml` (`context`).

- **Base OS: Raspberry Pi OS Trixie, arm64, minimal package set.**
  - Why: the legacy OS release lacks Pi 5 support and much of what it relied on is gone. `tvservice` doesn't exist on the Pi 5, `/boot` moved to `/boot/firmware`, NetworkManager replaced `wpa_supplicant` + dhcpcd, and the display stack moved to KMS / Wayland. None of the legacy scripts carry over as they are.
  - Rejected:
    - plain Debian, which loses Raspberry Pi's firmware, kernel and tooling
    - staying on an older release: no Pi 5, and a shrinking support window
- **Supported boards: 64-bit only.** Pi 3 / 3+, Zero 2 W, Pi 4 / 400, Pi 5 / 500 and the matching Compute Modules. The legacy image stays the download for older boards.
  - Why:
    - current Chromium builds most likely don't support ARMv6
    - one image instead of separate 32-bit and 64-bit builds halves the build and test effort, and users can't pick the wrong image
    - a modern browser on a single-core ARMv6 board would be sluggish
  - The Zero 2 W (512 MB) is the lowest target.
- **Image build: rpi-image-gen**, after a time-boxed spike (decision 1).
  - Why: the legacy image was set up by hand on a running Pi and cleaned with `reset.sh`. That isn't reproducible, and leftovers ship easily.
  - Rejected:
    - pi-gen: battle-tested, but its Bash stages are clunky to customise. It stays the fallback.
    - modifying the official Lite `.img` (loop mount + chroot, e.g. sdm): harder to change the partition layout, and less reproducible
- **Build location: local, on a native arm64 host.** A Pi 4 now, the Pi 5 later. CI can come once the build is stable.
  - Why: rpi-image-gen supports only native arm64 Debian / Pi OS hosts, and QEMU or containers are unsupported. One documented build command keeps a later move to CI easy.
- **Display stack: labwc (Wayland) + Chromium in kiosk mode.** Chromium runs once, `mobrod` switches pages over the DevTools Protocol (localhost only), and status screens are HTML pages served by `mobrod`.
  - Why: labwc is the compositor Raspberry Pi OS itself uses. The legacy stack (X11 + matchbox, `feh` for images) killed and restarted a program on every screen change.
  - Rejected:
    - cage: leaner, but less tested on Pi hardware, and rotation / touch mapping is less configurable
    - X11: its only upside is the vendor SPI display scripts
- **Language: one Go daemon, `mobrod`,** with assets embedded through `go:embed`. It owns the lifecycle and discovery state machine, the HTTP server and browser control, and later NetworkManager and systemd over D-Bus. It's cross-compiled on Windows for the dev loop and compiled on the build host for release images (decision 1).
  - Why: the legacy runtime is spread over Bash, PHP on lighttpd + php-fpm, and sudoers entries. Logic such as model detection is duplicated.
  - Rejected:
    - Python: venv management in the image, more memory, weaker as a long-running daemon
    - .NET: heavier; only worth it for a C#-heavy team
    - Rust: best footprint, but slower to develop in
    - Node: too heavy for 512 MB devices
  - Bash remains only for image build hooks and small glue (initramfs scripts, `mobro-dev.service`).
- **Filesystem:** a permanently read-only root with a RAM overlay, the config file on the FAT boot partition (mounted ro), and a small ext4 `/data` for state and logs (decisions 2–3).
  - Why: legacy toggled its overlay off for every config change, with two reboots.
  - Rejected:
    - everything on the boot partition, because frequent writes like logs would go to FAT, which is fragile on power loss
    - no persistent state, because the last host and logs would be lost at every reboot
- **Config model:** the config file on the boot partition is the single source of truth and is applied on every boot. Changes apply live wherever possible (from `config-write` on). An invalid file leads to a readable on-screen error, never a black screen.
- **Privileges:** `mobrod` runs as the unprivileged user `mobro`, with no capabilities, and labwc + Chromium run as the separate user `kiosk`. Privileged work happens only through narrowly scoped mechanisms:
  - a root oneshot at boot (`mobrod apply`, from `config-and-discovery`)
  - polkit rules for runtime actions (from `config-write` on)
  - root helper units started through polkit

  No service uses sudo. The only sudo is for the `dev` login in developer mode (decision 5).
  - Why: `mobrod` runs an HTTP server that is reachable on the LAN and later on the hotspot. In legacy, `www-data` could sudo into scripts, and `modbros` had passwordless sudo.
  - Rejected:
    - root + systemd hardening: a bug in the network-facing server means root
    - unprivileged + sudo helper scripts: keeps Bash, and sudoers is coarse
- **Screens: HDMI and official DSI displays,** detected without configuration on current kernels. SPI vendor screens (GoodTFT / Waveshare) are deferred until after the first release, and if added, only as "unsupported, may not work". The vendor scripts assume X11 and legacy framebuffers.
- **Updates: by reflashing.** No update infrastructure, signing or A/B partitions. Users lose their settings on a reflash unless they keep a copy of the config file.
- **Overclocking: dropped.**
  - Why: the legacy presets were defined in two places, and the Pi 5 is very different. Users who want it can edit `config.txt` on the boot partition.
- **Versioning: semver, starting at `2.0.0`, tags `v2.0.0`.** The version is always exactly `MAJOR.MINOR.PATCH`, three numbers with no pre-release or build suffix.
  - Why: the desktop app displays the `version` from the kiosk URL and doesn't compare it. It tells the 2.x line from legacy 12.x by the three-part form, because legacy versions had two parts (`12.3`). App features that depend on the version will rely on this, and simply won't work with the legacy image. A suffix such as `2.0.0-beta.1` could fail that check.
  - Accepted: `v2.0.0` sorts below `v12.3` in semver-aware tools and sits next to an old `v2` tag. GitHub orders releases by date, so this doesn't matter in practice.
  - Rejected:
    - starting at `13.0.0`: only needed if the app compared versions, which it doesn't
    - prefixed tags (`image-v2.0.0`): fixes sorting only, which doesn't matter
- **Repository: this repo, rewritten from scratch on the long-lived branch `rewrite`,** merged into `master` when ready, then deleted.
  - Why `rewrite`: it says what the branch is, and that it ends with the merge.
  - Rejected:
    - `v2`: ambiguous, because a legacy tag `v2` exists
    - `next`: says nothing about what the branch holds
    - `develop`: suggests git-flow, with regular releases from it into `master`, which isn't the plan
    - a new repository, which loses the history, issues and the URL users know
    - a subfolder next to the legacy code, which mixes two codebases on `master`
- **Test hardware:** Pi 3, Zero 2 W, Pi 4 and Pi 5 on HDMI, plus the Pi 5 (or Pi 4) with an official DSI display. The Pi 5 and the DSI display still have to be bought, so they stay unverified until then.
  - A micro-USB OTG ethernet adapter for the Zero 2 W. It has no ethernet port, and wifi is configured only from `config-and-discovery` on, so without the adapter it can't be reached over SSH in developer or test mode during `base-image`. NetworkManager's automatic wired connection picks it up with no configuration.
  - A USB keyboard and mouse, for the input checks of the `kiosk` spec on boards without a built-in keyboard.
- **Plan and decisions live in OpenSpec.** Specs say what the system does. Each change's `design.md` holds its decisions with reasons and alternatives. `docs/roadmap.md` lists the changes still to be proposed. There are no separate decision records.

The legacy image (`master`) gives the behaviour to replace, not code to port: `scripts/fsmount.sh` (its own initramfs overlay script, toggled with reboots), `service/mobro.sh` (X11 + matchbox + feh/Chromium killed and relaunched for every screen), `config/cmdline.txt` (`quiet logo.nologo console=tty3`), `splashscreen.service` (fbi).

Facts checked for this design: rpi-image-gen uses YAML configs, layers and hooks, accepts an external source directory (`-S`), ships `mbr/simple_dual` and `gpt/ab_userdata` image layouts plus `slim`, `webkiosk`, `multi-user-kiosk` and `splash-screen` examples, and supports only native arm64 Bookworm/Trixie hosts. It has no documented read-only-root feature.

## Goals / Non-Goals

**Goals:**
- Lock in the parts that are expensive to change later: partition layout, read-only root mechanism, users, boot chain, build pipeline.
- Prove the riskiest assumption early: labwc + Chromium fit on the Zero 2 W.
- Leave a `mobrod` skeleton and a dev loop that the next change can build on directly.

**Non-Goals:**
- No config file, wifi, discovery or Chrome DevTools Protocol (CDP) control. Those are in `config-and-discovery`.
- No rotation, DSI or multi-screen handling. With two HDMI screens, the kiosk shows on whichever output labwc picks. No headless-specific behaviour beyond surviving a boot without a screen (decision 11).
- No reproducible package snapshots. The build pulls the current Trixie packages. Pinning can come with the release change.
- No compression, checksums or Imager JSON. Those are in the release change.

## Decisions

### 1. Build: rpi-image-gen with an external source directory

`image/` is passed to rpi-image-gen with `-S`. It holds:
- a YAML config based on the Trixie minbase config
- one custom layer, `mobro`, that installs packages, users, units and files from `system/`
- a custom image layout

`make image` on the build host:
1. reads `VERSION`
2. builds `mobrod` natively with `-ldflags "-X main.version=$(VERSION)"`
3. runs rpi-image-gen
4. renames the output to `out/mobro-$(VERSION)-arm64.img`

Go is installed on the build host for this. Cross-compiling on Windows stays available for the dev loop (decision 7), but the release build compiles on the Pi, so one command does everything.

The spike is time-boxed to 3 working days. If rpi-image-gen can't produce the layout or the read-only root in that time, fall back to pi-gen. Record why here, and update the image-build foundation and this task list.

*Alternatives:* building `mobrod` only on Windows and copying it to the Pi breaks "one command". Docker or QEMU on Windows is unsupported by rpi-image-gen.

### 2. Partition layout: MBR, three partitions, no resize

| # | FS | Size | Mount | Options |
|---|---|---|---|---|
| 1 | FAT32 | 512 MB (Pi OS default) | `/boot/firmware` | `ro` |
| 2 | ext4 | content + headroom | `/` | `defaults,noatime` (made read-only by overlayroot, not by fstab) |
| 3 | ext4 | 128 MB | `/data` | `rw,noatime,nofail,x-systemd.device-timeout=5s` |

The layout is a custom genimage layout, derived from `mbr/simple_dual`. MBR, because the Pi 3 and Zero 2 W boot ROMs can't boot GPT. The spike confirms this on real boards. The first-boot resize is removed, so the card's remaining space stays unallocated.

fstab names every partition by `PARTUUID` (`<disk id>-01`, `-02`, `-03`), never by filesystem `UUID=` or `LABEL=`. A wiped or badly damaged `/data` filesystem has no filesystem UUID, so a `UUID=` entry would make systemd wait its default 90 seconds for a device that never appears, and every unit ordered `After=data.mount` (`mobro-apply`, `mobrod` and, through `mobro-apply`, NetworkManager, from `config-and-discovery` on) would wait with it. The partition itself still exists, so with `PARTUUID` the mount fails at once. `x-systemd.device-timeout=5s` caps the wait for the case where the partition is really gone.

The root entry must not say `ro`. In normal mode overlayroot replaces the fstab in the overlay with its own. In developer mode the real fstab is used, and `systemd-remount-fs` remounts `/` with its options early in boot: an `ro` there would undo `mobro-identity`'s rw remount (decision 4) and leave developer mode read-only.

`/data` is `nofail`: a corrupt or missing data partition must not stop the boot in emergency mode (decision 11). Its fstab pass number is `2`, so systemd-fsck checks it on every boot, and `fsck.repair=yes` on the kernel command line (decision 8) lets fsck fix every error it can, not only the safe ones it fixes by default. Without that, damage after a power cut that needs more than the default fixes would keep `/data` unmounted on every boot until a reflash. The root is never written and the boot partition is only written from a PC, so the option makes no difference for them.

`nofail` has a second effect: the mount is no longer ordered before `local-fs.target`, so units that use `/data` must order themselves `After=data.mount` (ordering only, no `Requires=`, so they still start without it). `config-and-discovery` relies on this.

*Alternatives:* `gpt/ab_userdata` doesn't boot on the Pi 3 / Zero 2 W. Growing `/data` to fill the card adds a first-boot step and little value (decided: 128 MB, no grow).

### 3. Read-only root: overlayroot in the initramfs

The `overlayroot` package, which is what `raspi-config`'s overlay option uses, mounts the root partition read-only and puts a `tmpfs` upper layer on top, from the initramfs (`init-bottom` stage, initramfs-tools). Both Pi kernel flavours (v8 for Pi 3/4/Zero 2 W/CM, 2712 for Pi 5/CM5) need an initramfs, which is enabled through `auto_initramfs=1` in `config.txt`.

The mode is chosen per boot by `mobro-mode` (decision 4), not on the kernel command line. Overlayroot reads its settings in this order, the last one winning (checked in its trixie source):
1. `/conf/conf.d/overlayroot` inside the initramfs
2. `/etc/overlayroot.conf` and `/etc/overlayroot.local.conf` on the root
3. `overlayroot_cfgdisk`
4. the kernel command line

So:
- `cmdline.txt` carries no `overlayroot=`, because nothing could override it. It also has no bare `ro`, which makes overlayroot remount the merged root read-only.
- The image ships no `/etc/overlayroot.conf`, because it would win over the initramfs file.
- The mode string is `tmpfs:recurse=0`, not plain `tmpfs`. With recursion, which appears to be overlayroot's default, it also puts RAM overlays over the other fstab mounts. `/data` writes would then be lost at reboot, and a missing fstab device can stop the boot (Launchpad bug 2049271). The spike checks both.

`/conf/conf.d/overlayroot` is an implementation detail of overlayroot, not a documented setting. The spike proves it. If it stops working, fall back to `overlayroot_cfgdisk` pointing at the boot partition, or to an own overlay mount in `mobro-mode`.

*Alternatives:* a custom initramfs script, as in legacy `fsmount.sh`, means more code to maintain. A custom systemd-based ro mount + tmpfs `/etc`/`/var` breaks packages that expect a writable root.

### 4. Two initramfs scripts for developer mode and device identity

Overlayroot runs in `init-bottom`. One script can't run both before it (to pick the mode) and after it (to write into the merged root), so there are two:

1. **`system/initramfs/local-bottom/mobro-mode`** runs before every `init-bottom` script. It mounts the boot partition read-only and checks for `mobro-dev`. It writes `/conf/conf.d/overlayroot` with `overlayroot="disabled"` if the file exists and has no `overlay=on` line, otherwise `overlayroot="tmpfs:recurse=0"` (decision 3). The line check strips a UTF-8 BOM and `\r` first, as `mobro-dev.service` does (decision 5), because the file is usually written in Notepad.
   - It finds the boot partition from the root's `PARTUUID` on the kernel command line: the root is `<disk id>-02`, so the boot partition is `<disk id>-01`. No device name such as `mmcblk0p1` is hard-coded, so the lookup also holds on the Compute Modules' eMMC, and on USB or NVMe should booting from them ever be supported.
   - The initramfs must contain `vfat` and the NLS modules for the kernel's default FAT codepage and character set. They are listed in `/etc/initramfs-tools/modules`, because module detection is unreliable when the initramfs is built in a chroot.
   - If the boot partition can't be mounted, it falls back to normal mode.
2. **`system/initramfs/init-bottom/mobro-identity`** declares `PREREQ="overlayroot"`. It writes `/etc/machine-id`, `/etc/hostname` and `/etc/hosts` into `${rootmnt}`.
   - The machine ID is the first 32 hex digits of the SHA-256 of `/proc/device-tree/serial-number`. The hostname is `mobro-<last 4 hex of serial>`.
   - `/etc/hosts` maps `localhost` and the hostname (`127.0.1.1 mobro-<suffix>`), as Debian does. Without it, `sudo` warns "unable to resolve host" and may wait for a DNS timeout. Legacy shipped `config/hosts` for the same reason.
   - The hostname is fixed: no setting changes it, in this or a later change. It's unique per board and shown on the status page, so users can find the device in their router without configuring anything.
   - In normal mode `${rootmnt}` is the writable overlay. In developer mode it is the real root, still mounted read-only at this point, so the script runs `mount -o remount,rw ${rootmnt}` first.

Both files are in place before PID 1 reads them. In normal mode they live in the RAM layer and are rewritten identically on every boot.

NetworkManager's config (`/etc/NetworkManager/conf.d/mobro.conf`):
- `[connection] ipv4.dhcp-client-id=mac`, so the router hands out the same lease after every reboot.
- `[main] autoconnect-retries-default=0`: retry auto-connecting forever (decision 11).

*Alternatives:* `systemd.machine_id=` on the kernel command line can't be per-device in a shared image. Persisting the machine ID on `/data` comes too late, because `/data` is mounted after PID 1 needs it. A random ID per boot would mean a new DHCP lease and new journal identity on every reboot.

### 5. Users and login

| User | Kind | Purpose |
|---|---|---|
| `mobro` | system, no login | runs `mobrod` |
| `kiosk` | system, no login, groups `video`, `render`, `input` | runs labwc + Chromium |
| `dev` | normal, locked password, passwordless `sudo` (`/etc/sudoers.d/dev`: `dev ALL=(ALL) NOPASSWD: ALL`) | developer-mode SSH only |

- `mobro-dev.service` is a root oneshot with `ConditionPathExists=/boot/firmware/mobro-dev` that runs `Before=ssh.service mobrod.service` on every developer-mode boot. It parses the flag file:
  - It first strips a UTF-8 BOM and every `\r`. The file is usually written in Windows Notepad. With CRLF line endings the password would end in `\r`, and a key without a comment would get a broken base64 blob. With a BOM the first key wouldn't be recognised.
  - Lines that look like public keys are written to `/home/dev/.ssh/authorized_keys` (0600). The file is replaced every boot, so removed keys stop working.
  - A `password=<pw>` line sets the `dev` password with `chpasswd`, fed on stdin so it never appears in a process list or the log.
  - Without that line, it runs `passwd -l dev`, so a password from an earlier boot stops working.
  - Other lines are ignored.
  - It runs `ssh-keygen -A`, which creates any missing SSH host keys. Plain Debian has no unit that regenerates them (Pi OS's comes from `raspberrypi-sys-mods`, which isn't installed), and `ssh.service` fails its `sshd -t` check without them. Once the keys exist, the command does nothing.
  - It creates `/run/mobro-dev-hold`, which keeps `mobrod` from starting (see below), unless the file has an `overlay=on` line (test mode, below).
- `ssh.service` gets a drop-in with the same condition, so release mode has no sshd.
- In developer mode `mobrod` isn't started, as with legacy `skip_service`, so a developer can run their own build. `mobrod.service` has `ConditionPathExists=!/run/mobro-dev-hold`. To run the installed service, the developer deletes the file and starts it. `/run` is cleared on every boot, so the hold is back after a reboot. Until `mobrod` runs, the kiosk shows Chromium's error page for `127.0.0.1:8080`.
- `sshd_config.d/mobro.conf` sets `AllowUsers dev`, `PermitRootLogin no` and `PasswordAuthentication yes`. A locked account rejects every password, so key-only setups stay key-only.
- SSH host keys are generated on the first developer-mode boot by `mobro-dev.service` (`ssh-keygen -A`, above). Because the root is writable in developer mode, they persist from then on.
- `getty@tty1` is replaced by the kiosk. Other gettys and `serial-getty` are masked.

**Test mode:** an `overlay=on` line in `mobro-dev` keeps everything as in normal operation (RAM overlay, `mobrod` started) and only adds the developer-mode SSH login.
- Why: normal operation has no shell by design, and plain developer mode changes exactly what the acceptance checks measure: the root is writable, there's no overlay using RAM, and `mobrod` is held. Checks such as "a file in `/etc` is gone after a reboot", the running-services allowlist, and the memory measurements with the overlay's RAM use need a shell on a system that otherwise runs as in normal operation.
- `mobro-dev.service` runs as in developer mode, so keys, password and sudo work the same way. In test mode it writes them into the RAM layer, which is fine because it rewrites them on every boot. SSH host keys created in test mode are also in RAM and change on every boot, unless an earlier developer-mode boot created them on the real root. `docs/testing.md` says so.
- In test mode `ssh.service` runs in addition to the normal-operation services. The allowlist in `docs/testing.md` lists it as the one expected extra.
- Rejected:
  - always keeping the overlay in developer mode: the dev loop would still work in RAM, but installing debug tools or keeping a modified unit across reboots would no longer be possible
  - a test-only unit that logs measurements in normal operation: covers the memory runs, but not the other checks that need a shell

There is no default password baked into the image, unlike legacy. A password exists only if the person who placed `mobro-dev` wrote one, which requires physical access to the card.

`sudo` is passwordless because a key-only `dev` has a locked password, and `sudo` would otherwise ask for it. The account is reachable only in developer mode, which already requires physical access to the card.

*Alternative considered:* pointing sshd's `AuthorizedKeysFile` at the FAT file directly. That can't carry a password, and it ties sshd's permission checks to the FAT mount options.

### 6. Kiosk: labwc on tty1, Chromium in a restart loop

`kiosk.service` runs as `kiosk` with:
- `PAMName=login`, `TTYPath=/dev/tty1`, so it gets a logind seat session and `XDG_RUNTIME_DIR`
- `ExecStart=labwc`
- `Restart=always`, `RestartSec=2`

labwc's `autostart` runs a short shell loop that restarts Chromium 1 second after it exits. Together, these cover both crash cases in the `kiosk` spec.

Chromium flags:
- `--kiosk --noerrdialogs --disable-infobars --no-first-run --ozone-platform=wayland`
- `--incognito`, as in legacy: no session restore, so no "Restore pages?" bubble after a crash
- `--disk-cache-size=8388608`
- `--user-data-dir` under the `kiosk` home in the RAM layer. This is required from `config-and-discovery` on: since Chrome 136, the remote-debugging flags are ignored with the default profile directory.
- `--check-for-update-interval=31536000` (legacy carried a similar workaround)
- `--overscroll-history-navigation=0` and `--disable-pinch`: a horizontal swipe doesn't go back a page, and a pinch doesn't zoom the dashboard with no way to zoom back out

Its start URL is `http://127.0.0.1:8080/`. `kiosk.service` is ordered `After=mobrod.service`, and `mobrod` is `Type=notify` (decision 7), so Chromium's first load can't race `mobrod` binding the port and get stuck on an error page. In this change nothing would reload it. It's ordering only, so in developer mode, where `mobrod` doesn't start, the kiosk still starts.

Browser prompts that flags don't cover are switched off with a managed policy file, `/etc/chromium/policies/managed/mobro.json`:
- `TranslateEnabled: false`: Chromium's UI is `en-US` (decision 10), so a dashboard with German labels would otherwise get a "Translate this page?" bubble
- `PasswordManagerEnabled: false`, `AutofillAddressEnabled: false`, `AutofillCreditCardEnabled: false`
- `DefaultNotificationsSetting: 2`, `DefaultGeolocationSetting: 2`: no permission prompts
- `DefaultBrowserSettingEnabled: false`
- `DeveloperToolsAvailability: 2`: F12 and Ctrl+Shift+I open nothing
- `PrintingEnabled: false`, `AllowFileSelectionDialogs: false`, `DownloadRestrictions: 3`: no print, open or save dialogs, and no downloads

Usually nobody can dismiss these prompts, and where a keyboard exists they shouldn't open in the first place.

**Input:** some MoBro dashboards have actions, so clicks, taps and typing must reach the page. Only browser and compositor UI is shut off:
- The Chromium policies and flags above.
- labwc's `rc.xml` defines its own bindings, so labwc's defaults are never loaded. labwc falls back to its defaults (Alt+Tab, Alt+F4, the root menu on a desktop click, and others) whenever `rc.xml` defines no keybind or no mousebind (checked in labwc's `rcxml.c`). So it defines one keybind with no action, and only the `Client` mousebinds that focus the window on a click, so input reaches Chromium. No root menu, no window menu.
- `XKB_DEFAULT_OPTIONS=srvrkeys:none` for the session: Ctrl+Alt+F*n* is a plain F*n* key, so a keyboard can't switch to a text console (tty3 shows kernel messages, decision 8).
- Touch events go straight to the page. labwc has no touch gestures of its own.
- Shortcuts that close the browser (Ctrl+W, Ctrl+Shift+Q) aren't blocked: no policy covers them. The Chromium restart loop below brings the page back.

The Pi 400 and 500 always have a keyboard, and the official DSI displays have touch, so this isn't an edge case.

Cursor and blanking:
- **Cursor:** labwc has no hide option, so the image ships a transparent Xcursor theme and sets `XCURSOR_THEME` for the session.
- **Blanking:** no idle daemon (swayidle) is installed, so nothing blanks the screen. `consoleblank=0` covers the text console.

*Alternatives:* cage has less configurable rotation and touch mapping (see Foundations). A display manager with autologin is an extra component with its own session handling.

### 7. `mobrod` skeleton

`daemon/` is a Go module with `cmd/mobrod`. In this change it only:
- serves one embedded HTML status page (logo + version) on `127.0.0.1:8080`
- logs to stdout (journald)

`mobrod.service` runs as `mobro` with:
- `Type=notify`: `mobrod` sends `READY=1` to `$NOTIFY_SOCKET` once its listener is open, so `kiosk.service` (`After=mobrod.service`, decision 6) starts only when the page can load. A unixgram write with the standard library is enough, no extra dependency.
- hardening: `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`
- `Restart=always`, `RestartSec=2`

Binding to `127.0.0.1` makes the status page unreachable from the LAN without any firewall.

`ProtectSystem=strict` makes the whole filesystem read-only for the service. Every path `mobrod` writes must be listed in `ReadWritePaths=`, with a `-` prefix if it may be missing. The skeleton writes nothing.

The port is 8080 because a high port needs no `CAP_NET_BIND_SERVICE`. Port 80 can come with the wizard if the LAN or captive portal needs it.

Dev loop (documented in `docs/development.md`):
1. Cross-compile on Windows with `GOOS=linux GOARCH=arm64`.
2. `scp` the binary to a developer-mode Pi.
3. `sudo rm -f /run/mobro-dev-hold && sudo systemctl restart mobrod`.

### 8. Clean boot

- `config.txt` is the Raspberry Pi OS Trixie default `config.txt`, kept as it is, with a MoBro block appended under `[all]`. The `mobro` layer ships the whole file, so it doesn't depend on what rpi-image-gen's defaults happen to contain.
  - The default must stay because it carries settings the supported boards need:
    - `dtoverlay=vc4-kms-v3d`: the KMS graphics driver. Without it there is no `/dev/dri` and labwc can't start.
    - `auto_initramfs=1` (decision 3)
    - `display_auto_detect=1`: the official DSI displays are detected without configuration (Screens foundation)
    - `arm_boost=1`: newer Pi 4 boards run at their full stock clock (this isn't overclocking)
    - `[cm4] otg_mode=1` and `[cm5] dtoverlay=dwc2,dr_mode=host`: the Compute Modules' USB ports work
    - `max_framebuffers=2`, `disable_fw_kms_setup=1`, `arm_64bit=1`
  - The MoBro block adds:
    - `disable_splash=1`, so there's no rainbow
    - `dtoverlay=disable-bt` (decision 10)
  - The default is copied from the Pi OS Trixie image when the layer is written. The list above is what it's expected to contain, and the copy wins where they differ. A later Pi OS default change is picked up by copying the file again, never by editing the MoBro block.
  - *Rejected:* a minimal file with only the lines MoBro needs. It silently drops DSI detection, the Pi 4's stock clock and the Compute Modules' USB, and these are hard to spot on the boards at hand.
- `cmdline.txt`: `quiet loglevel=3 logo.nologo vt.global_cursor_default=0 consoleblank=0 console=tty3 fsck.repair=yes`, with `splash` when Plymouth is used. `fsck.repair=yes` belongs to decision 2.
- MoBro splash: Plymouth with a static logo theme, following rpi-image-gen's `splash-screen` example. If Plymouth measurably delays the first kiosk frame, a black screen is acceptable under the spec, and Plymouth is dropped.
- Plymouth quits when `kiosk.service` starts.

### 9. Memory bounds

- **journald:** `Storage=auto`, `RuntimeMaxUse=16M`, `SystemMaxUse=32M`. The image ships no `/var/log/journal`, so `auto` keeps logs in memory. `config-and-discovery` makes them persistent by bind-mounting a directory from `/data` there and flushing. `SystemMaxUse` only applies then, and it has to be in the base config because journald reads its config only at start.
- **Chromium:** cache capped and incognito (decision 6), and the profile lives in the RAM layer.
- **zram:** if Trixie's default swap setup (zram) is present, it's kept. If not, whether to add zram is decided from the Zero 2 W measurement.
- The 24-hour measurement records `MemAvailable` and the overlay's `tmpfs` use every 10 minutes into `/data`. It runs in test mode (decision 5), because plain developer mode has no overlay and holds `mobrod`. The results go into `docs/testing.md`.
- The status page alone says little about whether the Zero 2 W fits, because the real load is the MoBro dashboard. So the measurement also runs for a few hours with Chromium pointed at a running MoBro by hand (test mode, the start URL changed in the RAM layer), before any `config-and-discovery` work. The full 24-hour run with MoBro is in `config-and-discovery`.

### 10. Package set

On top of minbase, the `mobro` layer installs:
- **Boot and root:** `initramfs-tools`, `overlayroot`, `plymouth` (if kept, decision 8)
- **Network:** `network-manager`, `avahi-daemon`, `systemd-timesyncd`
- **Firmware:** the Raspberry Pi wifi firmware (`firmware-brcm80211` in the Pi OS archive), so `wlan0` exists on every board. The spike checks whether an rpi-image-gen layer already pulls it in; it's listed here either way.
- **System:** `tzdata`. `config-and-discovery` validates the timezone against `/usr/share/zoneinfo`. Without this package, every zone except UTC would be invalid, and strict validation would reject the whole config, wifi included.
- **Kiosk:** `labwc`, `chromium`, `libpam-systemd` (logind session for `kiosk.service`), `fonts-liberation`
- **Developer mode:** `openssh-server`, `sudo`

Packages that are only recommended aren't pulled in, so everything the image needs is listed explicitly. Chromium only *recommends* a font, for example, and without one text renders as empty boxes. `network-manager` only recommends `wpasupplicant` (needed for any WPA network) and `dnsmasq-base` (needed for its shared / hotspot mode): `config-and-discovery` adds the first, `setup-wizard` the second.

`systemd-timesyncd` is needed because the Pis have no battery-backed clock (except the Pi 5), so the time is wrong until it syncs.

The wifi tools (`wpasupplicant`, `iw`, `rfkill`, `wireless-regdb`) come with `config-and-discovery`.

**Locale:** `/etc/default/locale` sets `LANG=C.UTF-8`. It's built into glibc, so no `locales` package and no generated locale are needed. Chromium falls back to `en-US` for its own UI and `Accept-Language`.

**Left out:** Bluetooth. `bluez` isn't installed, and `config.txt` has `dtoverlay=disable-bt`, so the kernel doesn't bring up the onboard chip. On boards before the Pi 5 this also gives the UART back to the GPIO pins. The firmware's `disable-bt-pi5` overlay only refers to `disable-bt`, so one line covers every board. The Pi 5 is checked when it arrives.

Nothing runs that this design doesn't name. The acceptance checklist compares the running services with an allowlist.

### 11. Unattended recovery

The device runs for days with nobody watching it. Every failure that would otherwise need a power cycle has a recovery:
- **Hardware watchdog:** `RuntimeWatchdogSec=15` in a `system.conf.d` drop-in. If the kernel or PID 1 hangs, the board reboots. It's off by default in systemd.
- **`mobrod` crash:** `Restart=always` (decision 7).
- **Browser or compositor crash:** decision 6.
- **Network down at boot (router still starting):** `autoconnect-retries-default=0` (decision 4). Without it, NetworkManager gives up after 4 tries and blocks auto-connect for 5 minutes, which isn't configurable.
- **`/data` corrupt or missing:** `fsck.repair=yes` repairs what fsck can, and `nofail` boots without the partition, with no device wait thanks to the `PARTUUID` entry and the 5-second device timeout (decision 2). Everything that uses `/data` must work without it, with no last host and no persistent logs. From `config-and-discovery` on, the status page says when `/data` isn't available.
- **No screen at boot:** the kiosk must keep running, or at least not restart in a tight loop, until a screen is attached. Then the status page appears without a reboot. Whether labwc and Chromium start with no output at all is checked on hardware (tasks 7.5). If they exit, `kiosk.service` gets a restart backoff (`RestartSteps=`/`RestartMaxDelaySec=`).

### 12. Version

- `VERSION` at the repo root holds `2.0.0`. Make and the Go build read only this file.
- `make image` stops if `VERSION` isn't exactly three numbers (`^[0-9]+\.[0-9]+\.[0-9]+$`), so a suffix can never reach the desktop app (see Versioning in Foundations).
- The device reports the version through `mobrod` (status page). No separate version file is needed on the device.

## Risks / Trade-offs

- [rpi-image-gen is young and may not support a third partition or an initramfs hook cleanly] → 3-day spike first; pi-gen as the fallback.
- [Overlayroot's `/conf/conf.d/overlayroot` is undocumented and could change] → the spike verifies it, and the acceptance checklist covers both modes. Fallbacks are in decision 3.
- [overlayroot recurses into `/data` despite `recurse=0`] → the spike checks that a file in `/data` survives a reboot and that a wiped `/data` still boots.
- [The initramfs can't mount the boot partition (missing FAT modules, the partition not found)] → the spike mounts it for real (tasks 3.2). Developer mode falls back to normal mode if the mount fails.
- [labwc or Chromium exit when no screen is connected] → checked on hardware (tasks 7.5). The fallback is a restart backoff (decision 11).
- [MBR assumption or Compute Module boot differences] → boot the spike image on the Pi 3 and Zero 2 W before building anything else on it; CMs are checked when available.
- [overlayroot or the initramfs behaves differently on the Pi 5 kernel] → the Pi 5 isn't on hand yet. Its acceptance is deferred, and the risk stays open until it arrives.
- [Zero 2 W runs out of memory with labwc + Chromium] → measured inside this change, before any feature work. Options if it fails: zram, Chromium low-memory flags, or reduced features on the Zero 2 W.
- [A right-click or a long press on a touch screen opens Chromium's context menu (Back, Reload)] → no policy turns it off, so the `kiosk` spec doesn't promise it. Checked on hardware: a mouse in this change, touch on the DSI display in `display`. A page can suppress it by cancelling the `contextmenu` event, so if it shows up on MoBro dashboards, the fix is a request to the desktop app. A Back from the menu is undone by the reconcile loop in `config-and-discovery`.
- [Transparent cursor theme doesn't hide the cursor under labwc] → fallback: move the pointer off-screen at start, or patch labwc's config if a hide option exists by then.
- [RAM overlay fills from writes nobody expected] → the 24-hour measurement watches overlay `tmpfs` use. Growth means finding the writer and moving it to tmpfs with a cap or to `/data`.
- [The machine ID is derived from the serial, so it's predictable] → the machine ID isn't a secret in this system. Nothing uses it for authentication.

## Migration Plan

None on devices. 2.0.0 is a fresh image, and the legacy 12.x image stays the download for older boards.

## Open Questions

- Exact root partition headroom. This is set after the first build shows the content size.
- Artwork for the splash and the placeholder status page. The existing logo is used until MoBro branding assets are provided.
