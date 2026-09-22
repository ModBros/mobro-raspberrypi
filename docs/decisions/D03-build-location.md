# D3: Local builds only, CI later

Status: accepted (2026-09-23)

## Context
The image could be built locally or in CI (e.g. on GitHub Actions arm64 runners).

## Decision
Build locally for now. CI can be added once the build is stable.

## Consequences
- Builds need a native arm64 build host (see D18).
- The build must be runnable with a single documented command, so moving it to CI later is easy.
