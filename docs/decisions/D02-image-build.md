# D2: Build the image with rpi-image-gen

Status: accepted (2026-09-23)

## Context
The legacy image was set up by hand on a running Pi and then cleaned with `reset.sh` before release. That isn't reproducible, and it's easy to ship leftovers.

## Decision
Build the image declaratively with Raspberry Pi's [rpi-image-gen](https://github.com/raspberrypi/rpi-image-gen), which uses YAML config, layers, hooks and genimage partition layouts. Start with a time-boxed spike. If it gets in the way, fall back to pi-gen and record why in a new decision record.

## Alternatives considered
- **pi-gen:** builds the official Raspberry Pi OS and is battle-tested, but its Bash stages are clunky to customise.
- **Modifying the official Lite `.img`** (loop mount + chroot, e.g. with sdm): the simplest start, but harder to change the partition layout and less reproducible.

## Consequences
- rpi-image-gen is under active development, so expect some friction.
- It officially supports only native arm64 build hosts (see D18).
- Custom partition layouts (boot / root / data, see D6) are supported through genimage.
