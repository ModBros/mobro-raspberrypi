# mobro-raspberrypi

![GitHub](https://img.shields.io/github/license/ModBros/mobro-raspberrypi)
[![YouTube](https://img.shields.io/badge/-YouTube-red.svg)](https://www.youtube.com/channel/UCUU5DVHRzQEnGPVS5WKRg6A)
[![MoBro](https://img.shields.io/badge/-MoBro-red.svg)](https://mobro.app)
[![Discord](https://img.shields.io/discord/620204412706750466.svg?color=7389D8&labelColor=6A7EC2&logo=discord&logoColor=ffffff&style=flat-square)](https://discord.com/invite/DSNX4ds)

**Official Raspberry Pi image of MoBro**

![MoBro logo + header](./images/readme_header.png)

> [!WARNING]
> This branch is a work in progress: a from-scratch rewrite of the image (version 2.0.0). It doesn't produce a usable image yet.
> For the current, working image, see [Legacy image](#legacy-image) below.

The Raspberry Pi image turns a Raspberry Pi into a client for the [MoBro](https://mobro.app) desktop application. It finds MoBro on your local network and shows its UI fullscreen on the attached screen.

## Rewrite status

The rewrite is planned with [OpenSpec](./openspec/): specs and changes, with the decisions and their reasons in each change's design. The changes still to come are in the [roadmap](./docs/roadmap.md).

Planned for 2.0.0:
- Raspberry Pi OS (Trixie), 64-bit
- Supported models: Pi 3 / 3+, Zero 2 W, Pi 4 / 400, Pi 5 / 500, and the matching Compute Modules
- HDMI and official Raspberry Pi DSI displays without manual configuration
- Discovery via mDNS, with a fallback for older MoBro versions
- Pre-configuration by editing a file on the SD card, plus a setup wizard via hotspot

## Legacy image

The legacy image (version 12.x) supports all Raspberry Pi models, including the Pi 1, Pi 2 and Pi Zero / Zero W, which 2.0.0 no longer supports. Its source is on the [`master` branch](https://github.com/ModBros/mobro-raspberrypi/tree/master).

- [Download and flash](https://www.mod-bros.com/en/faq/mobro/raspberry/download)
- [Setup](https://www.mod-bros.com/en/faq/mobro/raspberry/setup)
- [Supported models and known limitations](https://www.mod-bros.com/en/faq/mobro/raspberry/supported-hardware)

## Support

Visit our [Forum](https://www.mod-bros.com/en/forum) or [Discord](https://discord.com/invite/DSNX4ds) if you run into issues or have questions.

## License

[GPL-3.0](./LICENSE)
