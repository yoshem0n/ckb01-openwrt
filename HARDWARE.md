# CKB01 Hardware Research

## Platform

- Device: OPPO CKB01 / SoftBank Air Terminal 5
- Main SoC: Qualcomm IPQ8072
- Cellular modem: Qualcomm SDX55 family
- OpenWrt target: qualcommax/ipq807x
- Architecture: ARM64 / Cortex-A53 target

## Device Tree

The build uses the device-specific source:

`target/linux/qualcommax/dts/ipq8072-ckb01.dts`

The Device Tree describes, among other components:

- Ethernet PHY
- PCIe interfaces
- USB controllers
- USB power regulators
- GPIO buttons and LEDs

## Validation

These descriptions were identified in the build sources.

Actual hardware functionality under this build remains unverified.