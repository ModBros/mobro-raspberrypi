# D10: HDMI + official DSI displays

Status: accepted (2026-09-23)

## Context
Screens that just work are a main selling point of the image. The legacy image installs GoodTFT / Waveshare vendor scripts, which target the legacy framebuffer stack (fbtft / fbcp) and old `config.txt` conventions.

## Decision
Fully support and test HDMI and the official Raspberry Pi DSI displays. On current kernels, both are detected without configuration. SPI vendor screens are deferred to after the 2.0 release (PLAN.md step 7b). At most, they'll be allowed with a clear "unsupported, may not work" warning.

## Consequences
- The `display_driver` setting disappears for HDMI / DSI.
- An official DSI display must be available for testing (see D15).
