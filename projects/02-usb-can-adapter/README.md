<p align="center">
  <img src="../../assets/card-usb-can-adapter.svg" alt="USB-CAN Adapter" width="100%">
</p>

# USB-CAN Adapter

> A USB-to-CAN bus adapter built around an STM32G4, designed for Align Racing UiA so the team can talk to the car's CAN bus from a laptop.

## Overview

I designed an STM32G4-based adapter that plugs into USB and shows up as a CAN interface on the computer.

## Key features

| | |
|---|---|
| **MCU** | STM32G4 with the FDCAN peripheral and USB Full-Speed |
| **Host side** | USB device, works with standard CAN tools on Linux and Windows |
| **Firmware updates** | Built-in USB DFU bootloader via BOOT0 |
| **Design tool** | Altium Designer |

## Design notes

- **FDCAN bring-up:** kernel clock, bit timing (around an 87.5 % sample point) and the message-RAM layout configured for the G4's FDCAN peripheral.
- **USB clocking:** the USB peripheral needs an accurate 48 MHz clock, provided from the HSE or the CRS-trimmed HSI48.
- **Protocol:** the adapter speaks an open USB-to-CAN protocol, so existing tools (SocketCAN, `can-utils`, python-can) work without custom drivers.

<!-- TODO: State which protocol the firmware uses (SLCAN or gs_usb/candleLight) and the exact STM32G4 part number. -->

## Gallery

<!-- TODO: Add a render or photo of the adapter -->
<!-- TODO: Add a screenshot of candump or another CAN tool receiving data -->

## Files

| Folder | Contents |
|---|---|
| `hardware/` | Altium project |
| `firmware/` | Adapter firmware |
| `docs/` | Schematic PDF, renders, photos |

---

<p align="center"><a href="../../README.md">← Back to portfolio</a></p>
