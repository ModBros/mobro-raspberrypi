# D11: Updates by reflashing

Status: accepted (2026-09-23)

## Decision
New versions are installed by reflashing the SD card. There is no in-place update mechanism for now.

## Consequences
- No update infrastructure, signing or A/B partitions are needed for 2.0.
- User settings are lost on reflash unless the user keeps a copy of the config file.
