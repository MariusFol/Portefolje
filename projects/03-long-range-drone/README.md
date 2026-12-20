<p align="center">
  <img src="../../assets/card-long-range-drone.svg" alt="Long-Range Drone" width="100%">
</p>

# Long-Range Drone

> Drones designed from scratch as Embedded Engineer at UMV Dynamics. One of them flies fully autonomously, with a companion computer that keeps it connected over LTE.

## Overview

At UMV Dynamics I've designed two drones from the ground up, covering the airframe, the electronics and the software stack. The long-range platform pairs an ArduPilot flight controller with a Raspberry Pi CM5 companion computer.

## System architecture

```
┌─────────────────────┐  MAVLink  ┌──────────────────────────┐   LTE   ┌────────────────┐
│ Flight controller   │◀─────────▶│ CM5 companion computer   │◀───────▶│ Ground station │
│ ArduPilot           │           │ mission logic, telemetry │         │                │
└─────────────────────┘           └──────────────────────────┘         └────────────────┘
```

| | |
|---|---|
| **Flight control** | ArduPilot, flying autonomous missions |
| **Companion computer** | Raspberry Pi CM5 on a custom carrier board with LTE and CAN |
| **Link** | MAVLink between the flight controller and the CM5, and 4G/LTE to the ground |
| **Next step** | Combining the companion computer and the flight controller on a single board to cut weight |

## My role

- Designed the drones from scratch, from system architecture to electronics
- Integrated ArduPilot with the CM5 companion computer over MAVLink and LTE
- Took part in international meetings on behalf of the company

<!-- TODO: Add test results (range, flight time) once UMV Dynamics has OK'd sharing them publicly. -->

## Gallery

<!-- TODO: Add photos of the drone (if UMV Dynamics allows it) -->

> Hardware files for this project belong to UMV Dynamics and are not published here.

---

<p align="center"><a href="../../README.md">← Back to portfolio</a></p>
