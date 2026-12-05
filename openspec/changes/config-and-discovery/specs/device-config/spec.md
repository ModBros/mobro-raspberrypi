# Spec Delta

## Purpose

Defines the MoBro config file on the boot partition: where it is, what it may contain, how the device reacts to valid, missing or broken files, and how it applies the settings on every boot without exposing secrets.

## ADDED Requirements

### Requirement: Config file location
The device SHALL read its configuration from `mobro.toml` in the root of the boot partition (`/boot/firmware/mobro.toml`). If that file doesn't exist but `mobro.toml.txt` does, the device SHALL read that one instead, because Windows may add `.txt` when saving.

#### Scenario: File saved with a hidden .txt extension
- **WHEN** the boot partition holds only `mobro.toml.txt` with valid settings
- **THEN** the device applies those settings as if the file were named `mobro.toml`

#### Scenario: Both files exist
- **WHEN** the boot partition holds both `mobro.toml` and `mobro.toml.txt`
- **THEN** the device reads only `mobro.toml`

### Requirement: Default file in the image
A freshly flashed image SHALL contain a `mobro.toml` that lists every supported setting, commented out, with a short explanation and its default value. With that file unchanged, the device SHALL behave exactly as with no file.

#### Scenario: Fresh image
- **WHEN** a freshly flashed card is opened on a PC
- **THEN** the boot partition contains `mobro.toml`, and every setting in it is commented out and documented

### Requirement: File format
The file SHALL be TOML. The device SHALL accept it in UTF-8 with or without a byte order mark, and with either LF or CRLF line endings.

#### Scenario: Saved by Windows Notepad
- **WHEN** the file is saved by Windows Notepad as UTF-8 with BOM and CRLF line endings
- **THEN** the device reads it without errors

### Requirement: Schema version
The file MAY contain `version = 1`. A missing `version` SHALL be treated as `1`. Any other value SHALL be a validation error.

#### Scenario: Unknown version
- **WHEN** the file contains `version = 2`
- **THEN** the device reports an unsupported config version and runs with the defaults

### Requirement: Wifi settings
The `[network]` section SHALL accept `wifi_ssid` (default empty, meaning wifi is off), `wifi_password` (default empty, meaning an open network) and `wifi_hidden` (default `false`). A non-empty SSID SHALL be at most 32 bytes. A non-empty password SHALL be 8–63 bytes in UTF-8 or exactly 64 hex digits. Neither SHALL contain control characters. Every other character SHALL reach the network unchanged. Wired ethernet is always enabled.

#### Scenario: Special characters in the password
- **WHEN** `wifi_password` is `pa\ss word;#1` and that is the network's real password
- **THEN** the device connects to the network

#### Scenario: Wifi configured
- **WHEN** the file sets `wifi_ssid`, a valid `wifi_password` and the wifi country, and the network is in range
- **THEN** the device connects to it on boot without any user action

#### Scenario: Ethernet and wifi both available
- **WHEN** wifi is configured and an ethernet cable with a working DHCP server is also connected
- **THEN** the device uses ethernet for its default route

#### Scenario: Password too short
- **WHEN** `wifi_password` has 7 characters
- **THEN** the device reports the invalid password length without showing the password

#### Scenario: Password too long in bytes
- **WHEN** `wifi_password` has 60 characters, ten of them `ä`, so it is 70 bytes in UTF-8
- **THEN** the device reports the invalid password length, as for any other invalid value

### Requirement: Localization settings
The `[localization]` section SHALL accept `country`, a two-letter ISO 3166 code (default empty), and `timezone`, an IANA zone name (default `UTC`). `country` SHALL be required when `wifi_ssid` is set. It sets the wifi regulatory domain.

#### Scenario: Wifi without country
- **WHEN** `wifi_ssid` is set and `country` is empty
- **THEN** the device reports that the country is required for wifi

#### Scenario: Timezone applied
- **WHEN** the file sets `timezone = "Europe/Vienna"`
- **THEN** the device's local time after boot is Vienna time

#### Scenario: Unknown timezone
- **WHEN** the file sets `timezone = "Europe/Atlantis"`
- **THEN** the device reports the unknown timezone

### Requirement: Discovery settings
The `[discovery]` section SHALL accept `mode`, either `auto` or `manual` (default `auto`), `key` (default `mobro`), and `ip`, an IPv4 address. `ip` SHALL be required when `mode` is `manual`.

#### Scenario: Manual mode without IP
- **WHEN** the file sets `mode = "manual"` and no `ip`
- **THEN** the device reports that an IP is required in manual mode

### Requirement: Persistent logging setting
The `[logging]` section SHALL accept `persistent` (default `false`). When it is `true`, the device SHALL keep its system log on the data partition across reboots, capped at 32 MB. When it is `false`, logs are kept in memory only.

#### Scenario: Persistent logging on
- **WHEN** `persistent = true` and the device reboots
- **THEN** the log entries from the previous boot are still available

#### Scenario: Persistent logging off
- **WHEN** `persistent = false` and the device reboots
- **THEN** only the current boot's log entries are available

#### Scenario: Persistent logging off after developer mode
- **WHEN** the device booted once in developer mode with `persistent = true`, then boots with `persistent = false`
- **THEN** only the current boot's log entries are available, kept in memory

### Requirement: Invalid files are rejected as a whole
If the file can't be parsed, contains an unknown section or key, or has an invalid value, the device SHALL ignore the whole file, apply the defaults, and show every problem on the status page. Each problem names the setting (section and key). Syntax errors and unknown keys also name the line. The user can then fix the file on a PC.

#### Scenario: Typo in a key
- **WHEN** the file contains `wifi_sid = "Home"` in `[network]`
- **THEN** the status page shows that `wifi_sid` on that line is unknown, and the device runs with the defaults (ethernet only, auto discovery)

#### Scenario: Several problems
- **WHEN** the file has an unknown timezone and an invalid discovery mode
- **THEN** the status page lists both problems

### Requirement: Missing file means defaults
If neither `mobro.toml` nor `mobro.toml.txt` exists, the device SHALL run with the defaults and SHALL NOT report an error.

#### Scenario: File deleted
- **WHEN** the user deletes `mobro.toml` and the device boots
- **THEN** it connects over ethernet and discovers MoBro in auto mode with the key `mobro`

### Requirement: Applied on every boot before networking
The device SHALL read and apply the file on every boot. The wifi country, timezone, wifi connection and logging mode SHALL be in place before the network comes up. Changes made to the file on a PC SHALL take effect on the next boot.

#### Scenario: File edited on a PC
- **WHEN** the user changes `wifi_ssid` on a PC and boots the device
- **THEN** the device connects to the new network and no longer to the old one

#### Scenario: Regulatory domain before wifi
- **WHEN** the file sets `country = "AT"` with wifi configured
- **THEN** the wifi regulatory domain is `AT` before the device first tries to associate

### Requirement: The device does not write the file
The device SHALL NOT create, modify or delete the config file.

#### Scenario: File untouched after boot
- **WHEN** a device boots with a valid or an invalid config file and is then shut down
- **THEN** the file on the boot partition is byte-for-byte unchanged

### Requirement: Secrets stay protected
The wifi password SHALL NOT appear in any log, on the status page, or in any other device output. The config file SHALL NOT be readable by the `kiosk` user.

#### Scenario: Password not in logs
- **WHEN** the device boots with a configured wifi password and its full log is read
- **THEN** the password doesn't appear anywhere in it

#### Scenario: Kiosk user can't read the file
- **WHEN** the `kiosk` user tries to read `/boot/firmware/mobro.toml`
- **THEN** access is denied
