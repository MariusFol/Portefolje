<p align="center">
  <img src="../../assets/card-vehicle-computer.svg" alt="Vehicle Computer" width="100%">
</p>

# Vehicle Computer

> The central computer for Align Racing UiA's Formula Student car: a custom Raspberry Pi CM5 carrier board with 4G/LTE, a CAN-to-USB bridge and in-house power supplies. It ran on the race car through a full competition season.

## Overview

The car needed one board that could connect to its CAN bus, run Linux and stay online over the mobile network. I designed the board from schematic to finished PCB in Altium, brought it up, and wrote the firmware for its CAN bridge.

## Key features

| | |
|---|---|
| **Compute** | Raspberry Pi Compute Module 5 on a custom carrier board |
| **Connectivity** | Onboard 4G/LTE modem |
| **Vehicle bus** | STM32G4 (STM32G473) bridging the car's CAN bus to USB, with my own firmware |
| **Power** | Synchronous buck converters, designed in-house |
| **USB** | USB 2.0 routed as 90 Ω differential pairs, with ESD protection. A USB mux lets the STM32 talk to the CM5 or to an external PC for firmware updates |
| **Status** | Power and activity LEDs wired like on the Raspberry Pi 5 |
| **Stackup** | 4-layer PCB |

## Design notes

- **High-speed routing:** USB pairs routed with Altium's differential-pair rules, impedance-matched to the fab's stackup, with length matching and ground stitching vias at layer changes.
- **Firmware updates without a programmer:** the STM32 uses its built-in USB DFU bootloader (BOOT0), so it can be reflashed with `dfu-util`.
- **Embedded Linux bring-up:** USB, the PCIe/LTE modem and boot configuration on the CM5.
- **Debugging in the field:** tracked down USB enumeration issues between the CM5's controllers, the mux and the STM32 by bisecting with D+ voltage measurements and known-good devices.

## Results

- Ran on the race car through a full competition season: vibration, heat and rain included.

## Gallery

<!-- TODO: Add a 3D render of the board (Altium: View → 3D Layout Mode, then File → Export → PNG) -->
<!-- TODO: Add a photo of the board installed in the car -->
<!-- TODO: Add the season/year -->

## Files

| Folder | Contents |
|---|---|
| `hardware/` | Altium project |
| `firmware/` | STM32G4 CAN↔USB bridge firmware |
| `docs/` | Schematic PDF, 3D renders, photos |

---

<p align="center"><a href="../../README.md">← Back to portfolio</a></p>
