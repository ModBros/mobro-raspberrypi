# Spec Delta

## Purpose

Defines how the MoBro Raspberry Pi image is built: a reproducible, single-command build that turns this repository into a flashable, versioned image with a fixed partition layout.

## ADDED Requirements

### Requirement: Single build command
The image SHALL be built from a clean checkout of the repository with one documented command on a supported build host. A supported build host is a native arm64 machine running Raspberry Pi OS or Debian, Bookworm or Trixie. The command SHALL build the `mobrod` binary and the image in one run.

#### Scenario: Build from a clean checkout
- **WHEN** a developer runs the documented build command on a supported build host with a fresh clone
- **THEN** the build finishes without manual steps and produces one image file

#### Scenario: Unsupported host
- **WHEN** the build command is run on a host that is not arm64
- **THEN** the build stops before doing any work and reports that a native arm64 host is required

### Requirement: Versioned output
The repository SHALL hold the version in a single place. The image file name and the version reported by the device SHALL both come from it. The version follows semantic versioning, starts at `2.0.0`, and SHALL always be exactly three numbers, `MAJOR.MINOR.PATCH`, with no pre-release or build suffix. The desktop app tells this image line from the legacy 12.x image by that three-part form.

#### Scenario: Output file name
- **WHEN** the version is `2.0.0` and the build succeeds
- **THEN** the output is named `mobro-2.0.0-arm64.img`

#### Scenario: Version with a suffix
- **WHEN** the version is set to `2.0.0-beta.1` and the build command is run
- **THEN** the build stops before doing any work and reports that the version must be `MAJOR.MINOR.PATCH`

#### Scenario: Device reports the build version
- **WHEN** an image built at version `2.0.0` boots
- **THEN** the version shown on the device's status page is `2.0.0`

### Requirement: Base system
The image SHALL be based on Raspberry Pi OS Trixie, 64-bit (arm64), and SHALL contain one kernel and firmware set that boots every supported board.

#### Scenario: Release and architecture
- **WHEN** `/etc/os-release` and `dpkg --print-architecture` are read on a booted device
- **THEN** they report Debian 13 (Trixie) and `arm64`

### Requirement: Partition layout
The image SHALL use an MBR partition table with exactly three partitions in this order: a FAT32 boot partition, an ext4 root partition, and an ext4 data partition of 128 MB. The partitions SHALL NOT be resized on first boot.

#### Scenario: Partitions on a fresh card
- **WHEN** a freshly flashed card is inspected
- **THEN** it has an MBR partition table with partition 1 FAT32 (boot), partition 2 ext4 (root) and partition 3 ext4 of 128 MB (data)

#### Scenario: No resize after first boot
- **WHEN** a freshly flashed card has booted once and is inspected again
- **THEN** the partition sizes are unchanged and the rest of the card is unallocated

### Requirement: No device-specific state in the image
The image SHALL NOT contain state that must be unique per device or private to the build host: SSH host keys, a fixed machine ID, user passwords, the build host's SSH keys, or files from the build host's home directories.

#### Scenario: Image inspected for per-device state
- **WHEN** the root partition of a built image is mounted and inspected
- **THEN** it contains no SSH host keys, `/etc/machine-id` is empty or absent, and no account has a usable password

### Requirement: No first-boot provisioning frameworks
The image SHALL NOT run cloud-init or the Raspberry Pi OS first-boot user setup. The device's configuration comes only from the image and, later, from MoBro's own config file.

#### Scenario: Imager customisation files are ignored
- **WHEN** a `user-data` or `network-config` file is placed on the boot partition and the device boots
- **THEN** the device ignores them and behaves as without them
