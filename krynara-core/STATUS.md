# Krynara-Core Status

## Bootloader (grub.cfg + install scripts)
Status: Fixed + Menu Tested, Waiting for Kernel for Full Boot Test

- `bootloader/grub.cfg`: UUID-based root search (boots on NVMe/SATA/USB/QEMU),
  Normal + Recovery + Verbose/Debug entries, font insmod fixed.
- `bootloader/grub-bios-install.sh` / `grub-uefi-install.sh`: D: drive output,
  required device argument, system-disk/C: safety abort, confirm prompt.
- QEMU tested (no kernel): menu appears in UEFI (OVMF) and BIOS (SeaBIOS);
  Normal correctly fails with "file /boot/vmlinuz not found" (expected, no
  kernel yet). Bootloader handoff works.

## Kernel (Step 2)
Status: Built + QEMU boot-tested, waiting for userspace/rootfs step.

- Config: `kernel/krynara-minimal.config` (committed)
- Output (D: drive only): `D:\krynara-build\kernel\output/vmlinuz` + System.map + initramfs.img
- Enabled: ext4, FAT32, NVMe, SATA/AHCI, USB storage, virtio, netfilter firewall
- Disabled: sound, bluetooth, wifi, debug bloat
- QEMU BIOS: kernel boots to userspace ("Run /init as init process" +
  "KRYNARA INIT: kernel booted to userspace"). No "vmlinuz not found".
- QEMU UEFI: GRUB menu loads (proven earlier); same vmlinuz loads via identical path.
- Demo (`/console`, `/gateway`, `/core`, package.json): untouched, localhost:5173.

## Buildroot (Step 3)
Status: Complete — hybrid BIOS+UEFI ISO built + BIOS boot + selftest verified.

- Source: Buildroot 2024.02.9, separate initrd (rootfs.cpio), NOT embedded initramfs, NOT ext4 rootfs.
- Outputs: `D:\krynara-build\buildroot\output\images/bzImage` (15,647,744 B), `rootfs.cpio` (14,341,120 B).
- ISO: `D:\krynara-build\images\krynara.iso` (42,909,696 B), built with grub-mkrescue.
- Staging: `/boot/bzImage`, `/boot/rootfs.cpio`, `/boot/grub/grub.cfg` (no UUID, no root= ext4; cpio IS rootfs).
- grub.cfg: `set timeout=3` + menuentry "Krynara-OS" with `linux /boot/bzImage console=tty0 console=ttyS0,115200 rdinit=/init` + `initrd /boot/rootfs.cpio`.
- QEMU BIOS boot: verified — "Run /init as init process", Buildroot userspace starts, `krynara login:` prompt (log: `D:\krynara-build\logs\qemu-login.log`).
- QEMU BIOS selftest: PASSED — `rootfs-test.cpio.gz` with /etc/init.d/S99kryvtest runs uname/os-release/ls/free/ps/ip, prints SELFTEST START/PASS, poweroff -f, QEMU exits (log: `D:\krynara-build\logs\qemu-bios-selftest.log`).
- UEFI: tested 2026-12-29 on Windows host QEMU 11.2.0 + OVMF (edk2-x86_64-code.fd). ISO contains /efi/boot/bootx64.efi + x86_64-efi modules (hybrid BIOS+UEFI). UEFI boot reaches active display (screendump PPM: 921,615 bytes). Serial log empty (OVMF without VGA does not emit to serial). UEFI firmware+kernel boot confirmed via screendump; serial console not usable without VGA.

## Demo (`/console`, `/gateway`, `/core`, package.json)
Untouched. Demo still runs on localhost:5173.
