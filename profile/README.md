# Hisense A9

Community-maintained development, research and open source tooling for the
**Hisense A9** E Ink Android phone (`HLTE556N`, Snapdragon 662 / SM6115).

**Hisense A9 is part of the [E-Paper Development (epaper-dev)](https://github.com/epaper-dev) initiative**, which brings together software and device-specific projects for E Ink and E-Paper devices.

![Hisense A9 connected over USB](./assets/hisense-a9-og.jpg)

Our focus is on extending the useful life of the Hisense A9, improving the
experience of using E Ink displays, and exploring more open and flexible
Android and Linux environments.

## Projects

### Device information, recovery and firmware

| Repository | Description |
| --- | --- |
| [information](https://github.com/hisense-a9/information) | Device wiki covering stock firmware, system apps, bootloader unlocking, root, backup, recovery and Generic System Images (GSIs). |
| [TWRP](https://github.com/hisense-a9/TWRP) | Unofficial TWRP recovery device tree for the Hisense A9. |
| [patching](https://github.com/hisense-a9/patching) | Tools for patching Android system images to add Hisense A9 E Ink features. |
| [package](https://github.com/hisense-a9/package) | Android integration package, native service and installation tooling for compatible GSIs. |

### Linux and system development

| Repository | Description |
| --- | --- |
| [hisense-a9-kernel](https://github.com/hisense-a9/hisense-a9-kernel) | Mainline Linux kernel development for the Hisense A9, including device-specific patches, configuration fragments and bring-up tools. |
| [toolkit](https://github.com/hisense-a9/toolkit) | Device research, host-side utilities, backup and flashing scripts, EDL tooling, and Android/mainline Linux integration. |

### E Ink experience and Android utilities

| Repository | Description |
| --- | --- |
| [palette](https://github.com/hisense-a9/palette) | Pure black-and-white Android system UI for E Ink, using overlays and a Magisk module to reduce ghosting. Tested on LineageOS 21 (Android 14). |
| [ink-keyboard](https://github.com/hisense-a9/ink-keyboard) | E Ink-optimized, offline Android keyboard based on HeliBoard, with monochrome rendering and reduced visual effects. |
| [otg-enable](https://github.com/hisense-a9/otg-enable) | Enable USB-OTG at boot on rooted devices. Documentation: [English](https://github.com/hisense-a9/otg-enable/blob/master/README.md) · [Deutsch](https://github.com/hisense-a9/otg-enable/blob/master/README.de.md) · [Español](https://github.com/hisense-a9/otg-enable/blob/master/README.es.md). |

### Termux and mobile development

| Repository | Description |
| --- | --- |
| [termux](https://github.com/hisense-a9/termux) | Local entry point for [Termux E-Paper](https://github.com/epaper-dev/termux), an E Ink-optimized Termux distribution with matching plugin apps and Claude Code integration. Development takes place in epaper-dev. |

> **RootBridge has moved.** The original [termux-root-bridge](https://github.com/hisense-a9/termux-root-bridge) repository is archived. Development continues in [epaper-dev/termux/rootbridge](https://github.com/epaper-dev/termux/tree/main/rootbridge), with its full history. Use the new repository for documentation, releases and issues.

## Part of E-Paper Development

[epaper-dev](https://github.com/epaper-dev) connects device-specific development
with projects that can benefit multiple E Ink devices. The Hisense A9 organization
remains the home for A9-specific research, firmware, recovery and tooling, while
shared projects such as Termux E-Paper are developed within epaper-dev.

Explore the wider initiative:

- [epaper-dev/hisense-a9](https://github.com/epaper-dev/hisense-a9): directory entry for this organization.
- [Termux E-Paper](https://github.com/epaper-dev/termux): E Ink-friendly terminal environment, plugin apps and RootBridge.
- [BOOX Max Lumi](https://github.com/epaper-dev/booxmaxlumi): project entry for the BOOX Max Lumi.
- [Bigme HiBreak Pro](https://github.com/epaper-dev/bigme-highbreak-pro): project entry for the Bigme HiBreak Pro.

## Start here

- New to the Hisense A9? Begin with the [device information and maintenance guide](https://github.com/hisense-a9/information).
- Interested in recovery or firmware? Explore [TWRP](https://github.com/hisense-a9/TWRP), [patching](https://github.com/hisense-a9/patching) and [package](https://github.com/hisense-a9/package).
- Interested in native Linux? Start with the [toolkit](https://github.com/hisense-a9/toolkit) and [kernel](https://github.com/hisense-a9/hisense-a9-kernel) repositories.
- Want a more readable Android interface? Explore [palette](https://github.com/hisense-a9/palette) and [Ink Keyboard](https://github.com/hisense-a9/ink-keyboard).
- Want to develop directly on your phone? Visit [Termux E-Paper](https://github.com/epaper-dev/termux).

> [!WARNING]
> These are unofficial community projects, not affiliated with Hisense.
> Bootloader unlocking, root, firmware modifications and flashing can erase data
> or render a device unbootable. Verify the exact device and firmware build,
> keep a tested, restorable backup, and follow the safety notes in each repository.
> Experimental mainline Linux work is not a promise of production-ready support.

## Contributing

Issues, pull requests, documentation improvements and reproducible device
research are welcome. When reporting problems, include the device model,
Android or firmware build, exact steps and relevant logs. For shared E-Paper
projects, use the corresponding repository in [epaper-dev](https://github.com/epaper-dev).

Each repository has its own licensing and upstream credits. Please respect
the original developers and the terms of the respective project.

[All Hisense A9 repositories](https://github.com/orgs/hisense-a9/repositories) · [E-Paper Development](https://github.com/epaper-dev)
