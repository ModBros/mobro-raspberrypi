# D4: labwc (Wayland) + Chromium kiosk

Status: accepted (2026-09-23)

## Context
The legacy stack is X11 + matchbox, with `feh` for status images and Chromium for pages. One is killed before the other starts on every screen change.

## Decision
Run Chromium in kiosk mode on **labwc**, the Wayland compositor Raspberry Pi OS itself uses. Chromium stays running, and `mobrod` switches pages over the Chrome DevTools Protocol (localhost only). Status screens become HTML pages served by `mobrod`.

## Alternatives considered
- **cage:** a minimal single-app kiosk compositor. Leaner, but less tested on Pi hardware, and rotation / touch mapping is less configurable.
- **X11:** the legacy path on current Pi OS. Its only upside is compatibility with the vendor SPI display scripts.

## Consequences
- Rotation and touch-to-output mapping are configured through labwc / wlr tooling.
- `feh`, the PNG status images and X11 go away.
- GoodTFT / Waveshare vendor scripts assume X11 and legacy framebuffers, and will likely not work (see D10).
