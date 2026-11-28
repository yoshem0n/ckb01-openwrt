# OpenWrt Integration Notes

## Build Information

- Distribution: OpenWrt SNAPSHOT
- Linux: 6.18.55
- Target: qualcommax
- Subtarget: ipq807x
- Device profile: oppo_ckb01
- Toolchain architecture: aarch64_cortex-a53

Source revision recorded in the build:

`41de77d1a07edf6e62cec1418aaac201734e07f9`

## Components

The successful build included packages for:

- LuCI
- Ethernet and networking
- USB host and USB storage
- ath11k Wi-Fi
- MHI bus and MHI networking
- MHI WWAN control
- ext4 filesystem support
- Dropbear SSH

Package inclusion does not establish working hardware support.

## Build Outcome

The initial build was interrupted during package installation because a Windows-derived relative PATH entry was rejected by GNU find.

The build resumed successfully after using a clean Linux PATH.

The final build command completed successfully.

No complete source tree or compiled firmware is distributed in this repository.