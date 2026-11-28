# Development and Verification Status

## Confirmed on Development PC

- OpenWrt compilation completed successfully
- CKB01 target selected
- Linux 6.18.55 image generated
- CKB01 Device Tree embedded in the FIT image
- FIT magic and declared file size validated
- FIT kernel and Device Tree entries recognized by mkimage
- Package manifest generated

## Not Yet Confirmed

- Successful boot on the physical CKB01
- Stock U-Boot environment and USB loading behavior
- Ethernet interface functionality
- Wi-Fi operation
- SDX55 cellular modem operation
- Hardware power management and thermal behavior
- Long-term stability
- Persistent storage configuration

## Known Technical Questions

- SDX55 PCIe reset behavior
- USB boot partition and file lookup rules
- FIT payload verification and device boot compatibility
- Hardware driver initialization during first boot

## Project Policy

Results are identified as build-verified, hardware-verified, or unverified.

Prebuilt images are not distributed.

Hardware experiments and independent builds are performed at the reader's own risk.