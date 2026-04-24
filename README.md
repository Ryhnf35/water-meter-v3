# Water Meter V3 — Smart Prepaid Water Meter

[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC_BY--NC--ND_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)
![Status](https://img.shields.io/badge/status-field--tested_prototype-blue)
![Platform](https://img.shields.io/badge/MCU-ESP32--S3-red)
![Radio](https://img.shields.io/badge/radio-LoRa_915MHz-green)

> Battery-powered smart water meter retrofit with LoRa communication, micro hydro charging, and tamper detection. Designed for Indonesian PDAM (municipal water utility) deployments.

**Developer:** Rayhan — D4 Teknik Telekomunikasi, Politeknik Negeri Semarang
**Status:** Field-tested prototype · V3.0 · April 2026

---

## Field Deployment

Water Meter V3 installed on a live PDAM connection during field trials:

![Field installation](showcase/04-field-deployment.jpg)

![Meter with display open](showcase/01-field-install-open.jpg)

The OLED shows customer balance ("Saldo") and the prepaid credit remaining — the meter shuts the valve when balance reaches zero.

---

## What It Does

Water Meter V3 is a **retrofit module** that clips onto existing Itron mechanical meters and turns them into smart, prepaid, remotely-monitored devices — without replacing the underlying meter.

**Highlights:**

- **Non-magnetic pulse sensing.** Uses inductive differential coils — immune to magnet tampering (unlike reed-switch retrofits).
- **Multi-year battery life.** Hybrid deep-sleep firmware, ~50 µA sleep current, aided by micro-hydro trickle charging.
- **LoRa 915 MHz uplink.** Transmits every 2 hours — no WiFi infrastructure needed at the site.
- **Prepaid balance.** JWT-token authenticated top-ups; valve closes automatically at zero balance.
- **Tamper detection.** LDR + enclosure switch detect cover removal.
- **Indonesian grid-ready.** Designed for PDAM network topology and regional LoRa band.

---

## Evolution: V2 → V3

| Area | V2 (field trial) | V3 (this project) |
|---|---|---|
| Power | Mains only | 2× 18650 battery + micro hydro charge |
| Sleep | None — always on | Hybrid deep sleep (500 ms cycles) |
| Communication | WiFi HTTP | LoRa 915 MHz |
| Sleep current | ~8 mA | < 50 µA |
| Tamper detection | None | Dual (LDR + cover switch) |
| Target battery life | N/A — mains | > 1 year |

---

## Gallery

### Enclosure Design

| Front view | Side view |
|---|---|
| ![CAD front](showcase/07-cad-render-front.png) | ![CAD side](showcase/08-cad-render-side.png) |

### Field Installation

| | |
|---|---|
| ![Field install 1](showcase/02-field-install-closed.jpg) | ![Field install 2](showcase/03-field-black-enclosure.jpg) |
| ![Field install 3](showcase/05-field-deployment-alt.jpg) | ![Field install 4](showcase/06-field-deployment-wide.jpg) |

---

## System Architecture

At a high level, the device is built around five subsystems:

1. **Sensing** — inductive differential coils on the Itron register, paired with a comparator front-end to produce clean pulse + direction signals.
2. **Compute** — an ESP32-S3 running a deep-sleep state machine; it wakes briefly every few hundred milliseconds to sample, then sleeps again.
3. **Communications** — RFM95 LoRa radio, uplink every 2 hours with sensor, balance, and tamper status.
4. **Power** — 2× 18650 cells, MIC5219 LDO (low 178 mV dropout), and a CN3791 MPPT stage that harvests current from a micro-hydro turbine placed in the pipe.
5. **Actuation & UX** — motorized shutoff valve, OLED (wake-on-button for 2 s), status LED, and dual-channel tamper (LDR + cover switch).

---

## What's in This Repo

```
.
├── README.md     ← you are here
└── showcase/     ← field photos + CAD renders
```

**Intentionally not published:** full schematic, PCB layout, GPIO pinouts, firmware source, mechanical drawings, Bill of Materials, and sensing algorithm details. This is an in-development commercial design; those assets are kept in a private companion repository.

---

## Tech Stack

- **MCU:** ESP32-S3
- **Radio:** Semtech SX1276 (RFM95 module), 915 MHz
- **Sensing:** Inductive differential pulse detection (Cyble-compatible)
- **Power:** Li-ion 18650 2S1P, MIC5219 LDO, CN3791 MPPT for micro-hydro
- **Firmware:** Arduino framework on ESP-IDF, deep-sleep driven state machine
- **Protocol:** LoRaWAN-style uplink with JWT-authenticated prepaid tokens

---

## About

I'm Rayhan, a D4 Telecommunications Engineering student at Politeknik Negeri Semarang, Indonesia. This project is part of my work with **miSRed IoT** on smart metering infrastructure for PDAM utilities.

If you'd like to talk about smart metering, low-power IoT, or collaboration — feel free to open an issue or reach out.

---

## License

The contents of this repository (README, photos, CAD renders) are licensed under [**Creative Commons BY-NC-ND 4.0**](https://creativecommons.org/licenses/by-nc-nd/4.0/). You may view and share this work with credit, but **not use it commercially or distribute modified versions**.

The underlying Water Meter V3 **hardware design, PCB, and firmware are proprietary and not released under any open license.** Nothing in this repository grants permission to reproduce the device.

For licensing inquiries, please open an issue. See [LICENSE](LICENSE) for the full terms.
