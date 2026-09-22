# Decision records

Short records of the decisions behind the 2.x rewrite. Each file states the context, the decision, the alternatives considered and the consequences. The overall plan and the open questions are in [`PLAN.md`](../../PLAN.md).

To change a decision, add a new record that supersedes the old one and update the old one's status. Don't rewrite history.

| # | Decision | Status |
|---|---|---|
| [D1](D01-base-os.md) | Raspberry Pi OS Trixie, arm64, Lite base | accepted |
| [D2](D02-image-build.md) | Build the image with rpi-image-gen | accepted |
| [D3](D03-build-location.md) | Local builds only, CI later | accepted |
| [D4](D04-display-stack.md) | labwc (Wayland) + Chromium kiosk | accepted |
| [D5](D05-language.md) | Go, single daemon `mobrod` | accepted |
| [D6](D06-filesystem.md) | Read-only root, config on boot partition, ext4 `/data` | accepted |
| [D7](D07-config-model.md) | Config file is the source of truth, applied on every boot | accepted |
| [D8](D08-privileges.md) | Unprivileged daemon + polkit, separate kiosk user | accepted |
| [D9](D09-supported-models.md) | 64-bit models only | accepted |
| [D10](D10-supported-screens.md) | HDMI + official DSI displays | accepted |
| [D11](D11-updates.md) | Updates by reflashing | accepted |
| [D12](D12-overclocking.md) | Overclocking dropped | accepted |
| [D13](D13-repository.md) | Same repository, rewrite from scratch | accepted |
| [D14](D14-plan-format.md) | Plan kept in `PLAN.md` | accepted |
| [D15](D15-test-hardware.md) | Test hardware: Pi 3, Zero 2 W, Pi 4, Pi 5, DSI display | accepted |
| [D16](D16-versioning.md) | Semantic versioning, starting at 2.0.0 | accepted |
| [D17](D17-branch.md) | Rewrite branch `next` | accepted |
| [D18](D18-build-host.md) | Pi 4 as build host, Pi 5 later | accepted |
