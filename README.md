# STM32 HIL Motor Controller Bench

A hardware-in-the-loop bench for BLDC motor control, built on an STM32 NUCLEO-F446RE. This project takes a BLDC motor from open-loop spin to closed-loop Field-Oriented Control (FOC), with CAN bus telemetry and Python-based data logging — built as a hands-on deep dive into embedded systems and motor control, the core skill areas I identified as gaps for automotive powertrain/e-axle engineering roles.

> **Status: Work in progress.** This repo is being built and documented in real time across an 8-week plan. See [Project Status](#project-status) below for exactly what's done vs. planned. I'm keeping this honest rather than backfilling — the commit history is the actual timeline.

## Why this project

I'm a second-year Electronics and Instrumentation Engineering student aiming for EV powertrain/e-axle/controls roles. My background is strong in mechanical systems and CAD (via [MotoManipal](#), our Formula Student-style team, where I lead Manufacturing & Transmission), but I wanted to build real depth in the embedded/controls side — sensor interfacing, closed-loop control, and vehicle networking (CAN) — rather than just knowing it in theory. This bench is that project.

## Hardware

| Component | Part | Purpose |
|---|---|---|
| MCU | STM32 NUCLEO-F446RE | Main controller (180 MHz, HAL-based) |
| Motor | A2212 1000KV BLDC | Motor under test |
| ESC | SimonK 30A | Motor drive stage |
| Position sensing | AS5600 magnetic encoder (I2C) | Rotor angle feedback |
| Current sensing | ACS712 30A ×2 | Phase current measurement |
| Temp sensing | LM35 ×3 | Thermal monitoring |
| CAN | MCP2515 ×2 + Waveshare USB-CAN | Two-node CAN network + PC logging |
| Power | 3S 2500mAh LiPo + B3 charger | Motor supply |
| Regulation | AMS1117 ×5 | 3.3V/5V rails |

## Project Status

Tracking against an 8-week build plan.

- [x] **Week 1 — Setup & sensor wiring**
  - STM32CubeIDE toolchain set up, system clock configured at 180 MHz (HSE + PLL)
  - LED blink verified (clean build/flash pipeline confirmed)
  - I2C1 configured (PB8/PB9), AS5600 wired and reading RAW_ANGLE register
  - UART (115200 baud) set up for serial debug output
  - *(in progress: confirming live angle readout over serial terminal)*
- [ ] **Week 2 — FOC theory + full sensor verification**
- [ ] **Week 3 — Open-loop 3-phase PWM spin**
- [ ] **Week 4 — Closed-loop FOC current control** (Clarke/Park transforms, PI current controller)
- [ ] **Week 5 — CAN bus two-node network**
- [ ] **Week 6 — Python CAN logging + efficiency map generation**
- [ ] **Week 7 — Simulink FOC model + hardware/model correlation**
- [ ] **Week 8 — Full documentation + final writeup**

## Repository structure

```
├── firmware/           # STM32CubeIDE project (C, HAL-based)
│   ├── Core/
│   ├── Drivers/
│   └── ...
├── python/             # CAN logging + data analysis scripts (from Week 6)
├── simulink/           # FOC model files (from Week 7)
├── docs/               # Schematics, wiring diagrams, design notes
└── README.md
```

## Getting started

1. Clone the repo and open `firmware/` in STM32CubeIDE.
2. Flash to a NUCLEO-F446RE via ST-Link (onboard USB).
3. Wire the AS5600 encoder: SDA→PB9, SCL→PB8, VCC→3.3V, GND→GND, magnet 0.5–3mm above the sensor.
4. Open a serial terminal (115200 baud, 8N1) on the ST-Link VCP to view debug output.

*(Full BOM, wiring diagrams, and setup notes are being added to `docs/` as the project progresses.)*

## Tech stack

`C` · `STM32 HAL` · `STM32CubeIDE/CubeMX` · `Python` (`python-can`) · `MATLAB/Simulink` · `CAN bus`

## Notes / learnings log

Documenting real debugging issues as they come up, not just the final working state:
- I2C addressing: the AS5600's 7-bit address (0x36) needs to be left-shifted to 8-bit (0x6C) for STM32 HAL calls — a common gotcha.
- STM32CubeIDE-generated projects often bundle unused CMSIS-NN/DSP/RTOS folders that can throw build errors unrelated to actual application code — worth checking Resource Configurations before assuming a logic bug.

## License

MIT — see [LICENSE](LICENSE).

## Author

Vansh — Electronics & Instrumentation Engineering, MIT Manipal. Manufacturing & Transmission Lead, MotoManipal.
