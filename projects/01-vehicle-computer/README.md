<img src="../../assets/projects/vehicle-computer.svg" alt="Vehicle computer" width="100%">

Raspberry Pi CM5 carrier board for Align Racing UiA's Formula Student car. Designed in Altium, from schematic to finished board. It ran on the car through a full competition season.

- 4G/LTE modem
- STM32G473 bridging the car's CAN bus to USB, with my own firmware
- Synchronous buck converters
- USB 2.0 routed as 90 Ω differential pairs, with a mux so the STM32 can be reached from the CM5 or an external PC
- STM32 firmware updates over USB DFU
- Linux bring-up on the CM5: USB, LTE modem, boot configuration

<!-- TODO: 3D render, photo in the car, year -->

---
[← Back](../../README.md)
