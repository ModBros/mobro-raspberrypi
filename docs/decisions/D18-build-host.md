# D18: Pi 4 as build host, Pi 5 later

Status: accepted (2026-09-23)

## Context
rpi-image-gen (D2) officially supports only native arm64 Debian / Raspberry Pi OS hosts. qemu and containers are possible but unsupported. Development happens on Windows.

## Decision
Build images on a Pi 4 running Raspberry Pi OS arm64, ideally from an SSD. Move to the Pi 5 once it's available.

## Consequences
- The dev loop spans two machines: edit on Windows, build on the Pi. Setting up and documenting this is part of PLAN.md step 1.
- `mobrod` itself can still be cross-compiled on Windows.
