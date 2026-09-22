# D16: Semantic versioning, starting at 2.0.0

Status: accepted (2026-09-23)

## Context
Legacy versions are `v0` to `v12.3` without a consistent scheme.

## Decision
The rewrite uses semantic versioning, starting at `2.0.0`.

## Consequences
- The tag naming for the new line is still open (PLAN.md Q0.3). Legacy tags go up to `v12.3`, and a `v2` tag exists, so `v2.0.0` would sort below `v12.3` in version-aware tools.
- The version is passed to the MoBro desktop app in the kiosk URL. Whether the app compares it is still open (PLAN.md Q3.6).
