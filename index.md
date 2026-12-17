---
title: "Arch Linux ARM on the ASUS Vivobook S 16 S3607QA OLED"
description: "Windows and Arch Linux ARM dual-boot notes for the Snapdragon X1-26-100 OLED model."
---

# Arch Linux ARM on the ASUS Vivobook S 16 S3607QA OLED

I got Arch Linux ARM and Windows 11 ARM64 booting on the same ASUS Vivobook. This page records the hardware checks, the boot stack that got me to a working live system, and how I prepared the internal install. It leaves out desktop customization.

**Scope:** ASUS Vivobook S 16 **S3607QA OLED**, Snapdragon X1-26-100 (X1P42100), UEFI ARM64. The LCD version has a different device tree even though the laptop has the same model number. This is a record of one install, not a universal installer. The final EFI paths and installed kernel release still need to be checked against the final boot record before this can be used as a copy-and-paste recipe.

## What actually booted

| Checkpoint | Result |
| --- | --- |
| Early USB hardware test | Ventoy AA64 launched the kernel. An early userspace probe later ran, but that attempt did not enumerate the internal NVMe. |
| Working live system | The directly booted Omarchy Edge **2026.11.11.487 AArch64** OLED entry reached a live terminal and saw the internal NVMe. Its kernel was **`7.3.0-47-omarchy`**. |
| Installed system | Arch Linux ARM booted from the internal drive through GRUB, and Windows still booted. |
| Final installed boot files | The prepared design is recorded below. The exact final kernel and EFI paths are not independently verified here. |

The Omarchy live image supplied the hardware-aware boot environment. The installed system was Arch Linux ARM, not the Omarchy desktop distribution.

## 1. Identify the model and protect Windows

Confirm that the machine has the OLED panel. The target device-tree compatible is `asus,vivobook-s16-s3607qa-oled`. [Omarchy’s ARM64 kernel notes](https://github.com/omacom/omarchy-pkgs/blob/master/pkgbuilds/linux-omarchy-aarch64/README.md) list the OLED and LCD trees separately.

Before changing partitions or UEFI entries:

- Back up files and save the Windows BitLocker or Device Encryption recovery key somewhere you can reach without this laptop. Boot-order or firmware changes can trigger recovery. Follow [Microsoft’s BitLocker guidance](https://learn.microsoft.com/windows/security/operating-system-security/data-protection/bitlocker/recovery-process).
- Record the GPT layout and distinguish the Windows EFI System Partition (ESP), Windows volume, and OEM and recovery partitions from space you can safely dedicate to Linux.
- Keep a bootable ARM64 recovery USB. Never reformat the Windows ESP, overwrite `EFI/Microsoft`, or copy the disk layout from another machine.

## 2. Prove the live system can see the internal drive

I first used Ventoy AA64 to load a test kernel, an OLED device tree and a custom initramfs. Reaching Linux did not mean the installation could proceed: the first tests showed deferred Qualcomm platform and PCIe probes, and no internal NVMe block device. Loading the NVMe modules and adding `clk_ignore_unused pd_ignore_unused` did not fix that specific test.

The working checkpoint was the **stock Omarchy Edge 487 ARM64 live environment**, booted from its own USB using the OLED entry. Use the live shell to check the machine; do not launch an automated disk installer to reproduce this manual setup.

Check the architecture:

```sh
uname -m
```

Record the working kernel release:

```sh
uname -r
```

Check which device tree reached Linux:

```sh
tr '\0' '\n' < /sys/firmware/devicetree/base/compatible
```

Distinguish the internal drive from USB media:

```sh
lsblk -o NAME,PATH,TRAN,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL
```

**Stop here if the internal drive is missing.** Changing partitions cannot fix a drive the kernel has not enumerated. Save the kernel log and compare the whole boot stack: kernel, matching modules, OLED device tree, firmware and initramfs. The early failed probe did not establish why the drive was missing.

## 3. Prepare the Arch Linux ARM root and boot files

The offline build used the signed generic AArch64 Arch Linux ARM filesystem as its base. See [Arch Linux ARM’s AArch64 documentation](https://archlinuxarm.org/platforms/armv8/generic) and [release downloads](https://archlinuxarm.org/about/downloads). Use those references for the root filesystem and signing information, not as a replacement for the Vivobook-specific boot stack.

The prepared boot bundle paired the Edge 487 kernel with that build’s exact OLED device tree and matching modules. It also included the necessary Qualcomm and ASUS firmware. The installed root needed **its own initramfs** with the early storage driver chain. Copying the live image’s initramfs unchanged could leave it looking for the live USB or overlay instead of the internal root.

The staged installation flow:

1. Verify the rootfs signature and the boot bundle checksums. Keep a copy of the working live USB and the pinned files before updating anything.
2. After rechecking the GPT layout, use only the verified Linux space. The prepared layout used an **ext4 Linux root** and a **separate FAT32 Linux ESP**, leaving Windows boot and recovery partitions intact.
3. Extract the root filesystem preserving ownership and permissions. Set credentials and basic system configuration. In `fstab`, use the new Linux filesystem identifiers and confirm that `/` and the Linux ESP resolve to the intended partitions.
4. Install the matching kernel, module tree and firmware. Generate an installed-root initramfs with the early Qualcomm PCIe and NVMe drivers. Check its contents before rebooting.
5. Build and inspect the ARM64 EFI files using the real filesystem identifiers. A RAM rehearsal can validate the generated files; it cannot prove that the firmware will boot them or that the installed root will mount.

## 4. Boot Arch and keep Windows independently bootable

The **prepared design** was ARM64 GRUB on the Linux ESP, chainloading a unified kernel image (UKI). That UKI bundled the kernel, OLED device tree, the installed-root initramfs and a command line pointing at the Linux root by filesystem UUID. These were the paths in the staged bundle, not instructions to overwrite existing files:

| Staged file | Role |
| --- | --- |
| `/EFI/BOOT/BOOTAA64.EFI` | Standalone ARM64 GRUB on the Linux ESP |
| `/EFI/Arch487/arch-487.efi` | UKI for the installed Arch root |

See [GNU GRUB](https://www.gnu.org/software/grub/manual/grub/grub.html) and [systemd’s UKI builder](https://www.freedesktop.org/software/systemd/man/latest/ukify.html) for the toolchain. The final GRUB entry, kernel arguments and EFI mount paths should come from the actual running installation rather than the rehearsal files.

On the first installed boot, check that `/` is on the internal drive, not a live overlay:

```sh
findmnt -no SOURCE,FSTYPE /
```

Read the firmware boot entries without modifying them:

```sh
sudo efibootmgr -v
```

Reboot into Windows using its own firmware entry, then boot Linux again. Keep the known-good kernel, matching boot files and recovery USB before testing a kernel update.

## Troubleshooting and remaining checks

- **Boot reaches a shell but the SSD is missing:** do not partition. Check the OLED device tree and storage driver chain in the exact build you booted.
- **Live boot sees NVMe but installed boot cannot find root:** verify the root UUID, installed initramfs and matching modules before changing the partition layout.
- **Black screen:** confirm the OLED rather than LCD device tree first. A working boot console does not establish GPU acceleration.
- **Wi-Fi, audio, webcam and suspend:** verify each on the specific build you boot. The prepared 487 bundle still had an open Wi-Fi board-data question; that is not a claim that Wi-Fi is broken on every later build.
- **RAM:** Windows and Linux reported different usable memory on this unit. The cause of the difference was not established. That result does not establish missing physical RAM or a fix.

## References

- [ASUS S3607QA specifications](https://www.asus.com/in/laptops/for-home/vivobook/asus-vivobook-s16-s3607q/techspec/)
- [Omarchy ARM platform notes](https://github.com/omacom/omarchy/discussions/15702)
- [Historical Edge 487 AArch64 image](https://nightly.omarchy.org/edge-aarch64/2026.11.11.487/omarchy-edge-2026.11.11.487-aarch64.iso) (exact build from the live test; old nightly availability may change)
- [Arch Linux ARM AArch64 root filesystem](https://archlinuxarm.org/platforms/armv8/generic)
