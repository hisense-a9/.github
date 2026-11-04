# Hisense A9

Community-maintained work around the **Hisense A9** E Ink Android phone
(`HLTE556N`, Snapdragon 662 / SM6115).

![Hisense A9 connected over USB](./assets/hisense-a9-og.jpg)

This organization brings together device-specific firmware research, recovery
and root guidance, E Ink and USB-OTG improvements, Termux workflows, and
related Android tooling.

## Projects

### Device and firmware

- [TWRP](https://github.com/hisense-a9/TWRP) — unofficial TWRP device tree for the A9.
- [root](https://github.com/hisense-a9/root) — device information, bootloader, root, backup, recovery, and GSI guidance.
- [patching](https://github.com/hisense-a9/patching) — patch `system.img` to add Hisense A9 E Ink features.
- [otg-enable](https://github.com/hisense-a9/otg-enable) — enable USB-OTG at boot on rooted devices ([EN](https://github.com/hisense-a9/otg-enable/blob/master/README.md) · [DE](https://github.com/hisense-a9/otg-enable/blob/master/README.de.md) · [ES](https://github.com/hisense-a9/otg-enable/blob/master/README.es.md)).
- [termux-root-bridge](https://github.com/hisense-a9/termux-root-bridge) — Claude Code in Termux/proot: every Android-root action is confirmed inside Claude Code; browser logins and one-tap widgets included ([EN](https://github.com/hisense-a9/termux-root-bridge/blob/master/README.md) · [DE](https://github.com/hisense-a9/termux-root-bridge/blob/master/README.de.md) · [ES](https://github.com/hisense-a9/termux-root-bridge/blob/master/README.es.md)).

### Android tools

- [Deskdrop](https://github.com/hisense-a9/Deskdrop) — Android keyboard with local or cloud AI backends.
- [areclaw](https://github.com/hisense-a9/areclaw) — command-line workspace for Android reverse engineering and security analysis.
- [areclaw-plugin](https://github.com/hisense-a9/areclaw-plugin) — Claude Code plugin for Android application security analysis.

## Start here

- For device facts and recovery work, begin with the [TWRP device tree](https://github.com/hisense-a9/TWRP).
- For unlocking, backup, root, and recovery procedures, read the [root and maintenance guide](https://github.com/hisense-a9/root).
- For modifications, read each repository's warnings and verify the exact A9 firmware build before changing partitions or flashing images.

> These are unofficial community projects. Bootloader, root, firmware, and
> image-patching operations can erase data or make a device unbootable. Keep a
> tested full backup and follow the safety notes in the relevant repository.

## Contributing

Issues and pull requests are welcome. When reporting a problem, include the
device model/codename, Android or firmware build, exact commands, logs, and
whether a restorable backup is available.
