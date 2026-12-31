# Running from CompasOS's SD card

This branch is SonixOS with one addition: a third pill in the power menu that
hands the device back to the stock HiByOS. It is the other half of
[compas-sonix-multiboot](https://github.com/VangerXiao/compas-sonix-multiboot);
HiByOS/CompasOS keep the internal flash, SonixOS lives on the card, and the
hand-over returns to HiByOS without pulling the card or touching the recovery
partitions.

## The two directions

| From | Action | What happens |
|---|---|---|
| CompasOS | Settings -> System -> "Reboot to HiByOS" | writes `boot_target.txt=stock`; the next boot returns to HiByOS |
| SonixOS | power menu -> "Slide to reboot to HiByOS" | writes `/usr/data/boot_stock` (`stock\n`), reboots; the multi-boot hook consumes the non-empty flag, sets `boot_target.txt=stock`, and boots HiByOS |

A plain restart inside SonixOS keeps SonixOS, so the choice to leave is
explicit. To enter SonixOS from HiByOS/CompasOS, pick it in the boot menu (or
set `boot_target.txt=sonix`). The old `/sonix/boot` marker is no longer used;
`boot_compas` and `boot_stock` flags in `sonix/data` are the hand-over path.

`/usr/data` is a socket-capable tmpfs filled with bind mounts of the entries in
`sonix/data` on the card (exFAT cannot hold Unix sockets such as DLNA's). The
hook pre-creates empty `boot_compas` and `boot_stock` files and binds them, so
Sonix's non-empty write reaches the card; the hook only treats a **non-empty**
flag as a request. This also means the marker survives the tmpfs mount.

## What the card needs

```
.Firmware/sonix/rootfs.squashfs   this image
.Firmware/sonix/data/             SonixOS's /usr/data (settings, database, covers)
.Firmware/boot_target.txt         current boot choice (stock/compas/sonix/...)
/r1.upt                           recovery image for volume-up flashing
```

## Building the image

```sh
make target                      # builds the Rockbox MIPS toolchain on first run
cp sonix_player <rootfs>/usr/bin/sonix_player
cp sonix_launch <rootfs>/usr/bin/sonix_launch
mksquashfs <rootfs> rootfs.squashfs -comp lzo -b 16384 -noappend
```

## Root filesystem changes that go with it

These are in the packed image, not in this repository's source:

- `/etc/init.d/S11jpeg_display_shell` and `S21mount_ubifs` get
  `grep -q " /usr/data " /proc/mounts ||` in front of their `mount_ubifs.sh
  userdata /usr/data/` calls, so they leave the pre-mounted data directory
  alone.
- `/usr/data` is created in the image as a mount point.
- `usr/resource/sonix/components/system-info.json` carries
  `"OS_version": "1.3.4_Mutiboot"`.

Without those, SonixOS would mount the internal `userdata` volume over the card's
directory and lose its own settings on every boot.

The language entry for the new pill is in
`sonix-packer/assets/R1/usr/resource/sonix/language/*.ini`.


## Update policy (2026-12-31)

The multi-boot build no longer uses the old online firmware/player update paths:

- **Online full-firmware OTA is disabled** (both Compas and Sonix); it would write
  the OTA flag to mtd5 and flash mtd1/mtd2 through HiBy recovery, destroying the
  multi-boot hook and boot menu.
- **Old player-only updates are disabled** in Compas; the card rootfs already
  contains the player.
- **Card-rootfs updater**: checks the fork Releases
  (`VangerXiao/sonix-player` for Sonix, `VangerXiao/compas-player` for Compas),
  selects the asset for the board and line, verifies SHA-256 + squashfs magic,
  atomically replaces `.Firmware/<system>/rootfs.squashfs` (keeping a backup) and
  reboots. It never touches mtd or deletes the card-root `r1.upt`.
- **"Install from TF card" is kept**: the existing manual UPT install/recovery
  path remains as an offline/recovery escape hatch, with an explicit warning
  that it overwrites multi-boot (mtd1/mtd2). The new rootfs updater also accepts
  a local `.squashfs` on the card.
- **Two Sonix lines**: R1 uses upstream 1.3.4 (`compas-multiboot`);
  R3II 2025 uses `unrau/sonix-player` `pr/r3ii-2025-v2` (1.3.0.1) on a separate
  branch and release asset. Do not rebase 1.3.4 onto 1.3.0.1.
- `ota-repo` in `system-info.json` and `DEFAULT_REPO` in `ota.c` currently still
  point upstream (`Tartarus6/sonix-player` for R1, `Jepl4r/sonix-player` for
  unrau R3II); they must be changed to `VangerXiao/sonix-player` as part of the
  updater implementation.

The update code changes are **planned, not implemented yet**; see the local
`D:/r1fw/docs/16-当前状态与维护指南.md` for the authoritative status.
