# Spec Delta

## Purpose

Defines how the built system behaves on the device: which boards it runs on, what is writable and what survives a reboot, how each device identifies itself, how developers get access, and the limits on boot output and memory use.

## ADDED Requirements

### Requirement: Supported boards
The image SHALL boot to the kiosk on the Raspberry Pi 3, 3+, Zero 2 W, 4, 400, 5 and 500, and on the matching Compute Modules (CM3, CM3+, CM4, CM5). Boards older than these are not supported.

#### Scenario: Boot on each supported board
- **WHEN** the same image is flashed and booted on each supported board with an HDMI screen attached
- **THEN** each one reaches the kiosk's status page

### Requirement: Read-only root
The root filesystem SHALL be mounted read-only with a RAM overlay, so that any change to it is lost on reboot. This holds in normal operation and in test mode; only developer mode without test mode makes the root writable.

#### Scenario: Changes to the root are discarded
- **WHEN** a file is created under `/etc` while the device runs normally, and the device reboots
- **THEN** the file is gone after the reboot

#### Scenario: Power loss
- **WHEN** power is cut while the device runs normally
- **THEN** the root partition needs no filesystem repair on the next boot

### Requirement: Read-only boot partition
The boot partition SHALL be mounted read-only at `/boot/firmware` in normal operation.

#### Scenario: Boot partition is not writable
- **WHEN** a process on the running device tries to write to `/boot/firmware`
- **THEN** the write fails

### Requirement: Persistent data partition
The data partition SHALL be mounted read-write at `/data` and SHALL keep its contents across reboots. It is the only place where the device keeps state between boots.

#### Scenario: Data survives a reboot
- **WHEN** a file is written under `/data` and the device reboots
- **THEN** the file is still there with the same content

#### Scenario: Broken data partition
- **WHEN** the data partition is corrupt or can't be mounted
- **THEN** the device still boots to the kiosk, without an emergency shell or any other prompt, and runs without persistent state

#### Scenario: Repairable data partition
- **WHEN** the data partition has filesystem errors that a filesystem check can repair, for example after a power cut
- **THEN** the device repairs them during boot without user action, and `/data` is mounted read-write with its contents

### Requirement: Stable device identity
Each device SHALL derive its identity from its board serial number: the same machine ID and the same hostname on every boot, different from every other board. The hostname SHALL be `mobro-` followed by the last four hex digits of the serial, in lowercase, and SHALL NOT be configurable. Both SHALL be in place before networking starts. The device SHALL resolve its own hostname without the network.

#### Scenario: Same identity after reboot
- **WHEN** a device with serial `10000000abcd1234` boots twice
- **THEN** its hostname is `mobro-1234` both times and `/etc/machine-id` has the same value both times

#### Scenario: Own hostname resolves locally
- **WHEN** `getent hosts mobro-1234` is run on the device with hostname `mobro-1234`, with no network connected
- **THEN** it returns a loopback address at once

#### Scenario: Different boards differ
- **WHEN** the same image boots on two different boards
- **THEN** their machine IDs differ

#### Scenario: Network sees the final name
- **WHEN** the device requests a DHCP lease on boot
- **THEN** the lease request already carries the hostname `mobro-<suffix>`, and the device gets the same lease as on its previous boot if the router still has it

### Requirement: Developer mode
The device SHALL enter developer mode when a file named `mobro-dev` exists on the boot partition. In developer mode the root filesystem is writable and changes persist, and `mobrod` SHALL NOT start until the developer starts it; everything else starts as in normal operation. Test mode (below) is the exception to both.

#### Scenario: Developer mode on
- **WHEN** the file `mobro-dev` is placed on the boot partition from a PC and the device boots
- **THEN** a file created under `/etc` is still there after the next reboot, and `mobrod` isn't running

#### Scenario: Developer mode off
- **WHEN** the file `mobro-dev` is removed and the device boots
- **THEN** the root is read-only again, as in normal operation

### Requirement: Test mode
When `mobro-dev` contains the line `overlay=on`, the device SHALL run in test mode: exactly as in normal operation (read-only root with the RAM overlay, `mobrod` started), except that the developer-mode SSH login is available. Test mode exists so that normal-operation behaviour can be checked from a shell.

#### Scenario: Test mode on
- **WHEN** `mobro-dev` contains a public key and the line `overlay=on`, and the device boots
- **THEN** `dev` can log in over SSH with that key, `findmnt /` shows the overlay, `mobrod` is running, and a file created under `/etc` is gone after the next reboot

#### Scenario: Test mode line saved by Windows Notepad
- **WHEN** `overlay=on` is the first line of a `mobro-dev` saved by Windows Notepad with a byte order mark and CRLF line endings
- **THEN** the device boots in test mode

### Requirement: Login access
In normal operation the device SHALL offer no login: no SSH service and no login prompt on any screen or console. In developer mode, test mode included, it SHALL accept SSH logins for the user `dev`, who can run commands as root. Logins SHALL use the public keys listed in `mobro-dev`, or the password from a `password=<pw>` line in that file. Without such a line, password logins are rejected.

#### Scenario: No SSH in normal operation
- **WHEN** a PC on the same network connects to port 22 of a device in normal operation
- **THEN** the connection is refused

#### Scenario: SSH with a key in developer mode
- **WHEN** `mobro-dev` contains a public key and the matching private key is used to connect as `dev`
- **THEN** the login succeeds

#### Scenario: Root access with a key only
- **WHEN** `mobro-dev` contains only a public key and `dev` is logged in with it
- **THEN** `dev` can run commands as root without being asked for a password

#### Scenario: SSH with a password in developer mode
- **WHEN** `mobro-dev` contains `password=s3cret` and someone logs in as `dev` with that password
- **THEN** the login succeeds

#### Scenario: Flag file saved by Windows Notepad
- **WHEN** `mobro-dev` is saved by Windows Notepad with a byte order mark and CRLF line endings, and contains a public key without a comment and `password=s3cret`
- **THEN** both the key login and the password login with `s3cret` succeed

#### Scenario: First developer-mode boot of a fresh image
- **WHEN** a freshly flashed card boots in developer mode for the first time
- **THEN** the SSH service is running and accepts logins, using host keys generated on that device

#### Scenario: No password line
- **WHEN** `mobro-dev` contains no `password=` line and someone tries to log in over SSH with any password
- **THEN** the login is rejected

#### Scenario: Password line removed
- **WHEN** the `password=` line is removed from `mobro-dev` and the device boots
- **THEN** the previous password no longer works

#### Scenario: Password not logged
- **WHEN** the device boots in developer mode with a `password=` line and its full log is read
- **THEN** the password doesn't appear in it

### Requirement: Clean boot
From power-on until the kiosk shows its first page, the screen SHALL show no rainbow screen, no kernel or service messages, and no login prompt. It SHALL show either a black screen or the MoBro splash.

#### Scenario: Cold boot on HDMI
- **WHEN** a device with an HDMI screen is powered on
- **THEN** the screen shows only black or the MoBro splash until the status page appears

### Requirement: Network time
The device SHALL set its clock from the network whenever it has internet access, because the supported boards (except the Pi 5) have no battery-backed clock.

#### Scenario: Clock after boot
- **WHEN** the device boots with internet access
- **THEN** its clock is synchronized within 1 minute of the network coming up

### Requirement: Unattended recovery
The device SHALL recover from the following failures without anyone touching it:
- a hung kernel or init: the board reboots
- a network that isn't available at boot: the device keeps trying to connect

#### Scenario: System hang
- **WHEN** the kernel crashes or hangs
- **THEN** the board reboots on its own within 1 minute

#### Scenario: Network comes up late
- **WHEN** the DHCP server is unavailable for 10 minutes after boot and then comes back
- **THEN** the device gets an address within 1 minute of it coming back

### Requirement: Bounded memory use
The system SHALL keep its RAM use bounded over long uptimes, including what accumulates in the RAM overlay and in the logs. On a Zero 2 W (512 MB) showing the status page, available memory SHALL stay at or above 100 MB after 24 hours.

#### Scenario: 24 hours on the Zero 2 W
- **WHEN** a Zero 2 W runs the kiosk for 24 hours after boot
- **THEN** `MemAvailable` in `/proc/meminfo` is at least 100 MB

#### Scenario: Logs do not grow without limit
- **WHEN** the device runs for 24 hours
- **THEN** the in-memory system log stays at or below its configured size cap
