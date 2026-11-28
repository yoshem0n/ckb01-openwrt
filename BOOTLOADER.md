# Bootloader and USB Boot Research

## Design

The research aims to preserve the original U-Boot bootloader and use its USB boot functionality.

Existing CKB01 research describes the `bootipq_usb` command.

## Image Format

The current build produces an ARM64 FIT image containing:

- Linux kernel 6.18.55
- OPPO CKB01 Device Tree
- Initramfs
- Default FIT configuration: config@hk09

Kernel load address: `0x41000000`

Kernel entry address: `0x41000000`

A candidate USB boot filename is:

`uImage-initramfs.itb`

## Verification Status

FIT header and component structure were validated on the development PC.

Physical USB boot, stock U-Boot environment variables, USB partition selection, and boot compatibility have not yet been verified.

No bootloader modification or internal firmware flashing has been performed as part of this validation.