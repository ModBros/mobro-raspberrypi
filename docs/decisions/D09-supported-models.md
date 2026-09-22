# D9: 64-bit models only

Status: accepted (2026-09-23)

## Context
The legacy image claims to support all Raspberry Pi models. The Pi 1, Zero and Zero W are ARMv6, single-core, 512 MB. The Pi 2 is mostly 32-bit.

## Decision
Ship one 64-bit image for:
- Pi 3 / 3+
- Zero 2 W
- Pi 4 / 400
- Pi 5 / 500
- the matching Compute Modules

The legacy image stays available as the download for older boards.

## Reasons
- Current Chromium builds most likely don't support ARMv6.
- One image instead of separate 32-bit and 64-bit builds: half the build and test effort, and users can't pick the wrong image.
- A modern browser on a single-core ARMv6 board would be sluggish, and that reflects on the product.

## Consequences
- The Zero 2 W (512 MB) is the lowest-spec target, so memory use must be measured early (PLAN.md step 1).
