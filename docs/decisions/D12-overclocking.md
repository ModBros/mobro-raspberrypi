# D12: Overclocking dropped

Status: accepted (2026-09-23)

## Context
The legacy image offers per-model overclock presets. They're defined in two places (`web/util.php` and `apply_new_config.sh`), and the Pi 5 is very different.

## Decision
Drop overclocking entirely.

## Consequences
- The `advanced_overclock_*` settings and their consent handling go away.
- Users who want to overclock can edit `config.txt` on the boot partition themselves.
