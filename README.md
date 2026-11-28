# EURUS Old System PCB

> **EURUS** — Control System & Data Aggregation PCB (KiCad).  
> This repository contains the **public-facing visual documentation** only: board renders, routing views, schematic preview, and a full system explanation.  
> The KiCad source project files (`.kicad_pcb`, `.kicad_sch`, `.kicad_pro`) are intentionally **not** published here.

---

## 📑 Table of Contents

1. [System Overview](#system-overview)
2. [System Block Diagram](#system-block-diagram)
3. [Legend & Color Coding](#legend--color-coding)
4. [Sensor Suite](#sensor-suite)
5. [MCU — Arduino Mega (Control System & Data Aggregation)](#mcu--arduino-mega)
6. [Power Scheme](#power-scheme)
7. [Drivers](#drivers)
8. [Actuators](#actuators)
9. [Actuation Points](#actuation-points)
10. [Wireless Communication](#wireless-communication)
11. [PCB Visuals](#pcb-visuals)
    - [Schematic](#schematic)
    - [PCB Routing](#pcb-routing)
    - [3D Look](#3d-look)
12. [Folder Structure](#folder-structure)
13. [License / Access](#license--access)

---

## 🔧 System Overview

The EURUS old system is a mechatronic control platform built around an **Arduino Mega (MCU)** acting as the central **Control System & Data Aggregation** unit. It reads multiple sensor suites, conditions signals, drives stepper and DC motors through dedicated driver boards, and communicates wirelessly (Wi-Fi + Bluetooth) to a cloud channel that feeds a **MATLAB GUI**.

The system is divided into these functional domains:

| Domain | Purpose |
|---|---|
| **Sensor Suite** | Analog/digital sensing (RPM, temperature, voltage, current, absolute encoders) |
| **MCU (Arduino Mega)** | Signal conditioning, data aggregation, logic (itching, MPPT, breaking control), PWM generation |
| **Drivers** | Stepper (TB6600) and DC motor (Cytron MD10C) drivers |
| **Actuators** | Stepper motor (NEMA 17HS5941), DC motor (JY-37V) |
| **Actuation** | Lead screw, converter PWM pin, breaking cable |
| **Wireless** | Wi-Fi (ESP32), Bluetooth module → Internet channel → Cloud → MATLAB GUI |

---

## 🗺️ System Block Diagram

The figure below explains the complete EURUS system architecture, signal flow, and interconnects.

![System Block Diagram](./images/SCHEMATIC.png)

> **How to read the diagram:**  
> - Solid colored lines = power / signal connections (see color scheme below).  
> - Dashed boxes = functional block categories (Driver, Sensor, Actuator, MCU part, Service used).  
> - Right side = wireless path from the onboard modules to the Internet access point → Cloud Storage → MATLAB GUI on a laptop.

---

## 🎨 Legend & Color Coding

### Connection Types
| Signal | Description |
|---|---|
| 5V Analog | Analog sensor feedback |
| 5V Digital | Digital I/O |
| 5V PWM Signal | PWM control output |
| 12V Digital Signal | 12 V digital actuation |

### Block Types
| Block | Meaning |
|---|---|
| Driver | Motor/power driver stage |
| SENSOR | Sensing element |
| Service Used | Auxiliary service block |
| Actuator | Mechanical actuator |
| Part of MCU | Internal MCU function |
| Other Sub-Team System | External subsystem |

### Power Required (Color Scheme)
| Voltage | Color |
|---|---|
| 24V | Red |
| 12V | Orange |
| 5V | Yellow |
| No Power | Blue |

---

## 🌡️ Sensor Suite

All sensors interface to the Arduino Mega through dedicated input pins:

| Sensor | Model / Part | Interface |
|---|---|---|
| RPM Sensor | OMRON Rotary Encoder E6B2-CWZ6C | Hardware Interrupt Pins |
| Absolute Encoder (DC Motor) | — | Digital Pins |
| Temperature (2) | DS18B20 | ADC |
| Voltage Measurements (Before/After Converter) | PID | ADC |
| Current Measurements (Before/After Converter) | ACS712-30A | SPI |
| Absolute Encoder (Stepper) | MT6701 14-Bit | — |

Signal conditioning blocks present in the path:
- **Pitching Control Logic (OS-P)**
- **MPPT Control Logic (InCond)**
- **Breaking Control Logic (PU)**

---

## 🧠 MCU — Arduino Mega

**Role:** Control System & Data Aggregation

The Arduino Mega is the central brain. It aggregates sensor data, runs the control logics above, and generates the PWM/digital outputs to the driver stages.

Internal functional blocks inside the MCU boundary:
- Hardware Interrupt Pins
- Digital Pins
- ADC
- SPI
- DigitalPWM Pins
- UART (to communications modules)

---

## ⚡ Power Scheme

Power is distributed at **24V / 12V / 5V** according to the color scheme. Some subsystems are marked **No Power** (logic-only / signal routing blocks).

Power enters the board and is routed to:
- Sensor supply rails
- MCU (Arduino Mega)
- Driver boards (stepper & DC)
- Wireless modules (Wi-Fi ESP32, Bluetooth)

---

## 🛞 Drivers

Two driver stages sit between the MCU and the actuators:

### Stepper Motor Driver — TB6600
- Receives step/direction + enable signals from the MCU
- Drives the stepper motor (NEMA 17HS5941)

### DC Motor Driver — Cytron MD10C
- Receives PWM + direction from the MCU
- Drives the DC motor (JY-37V)

---

## ⚙️ Actuators

| Actuator | Part | Driven By |
|---|---|---|
| Stepper Motor | NEMA 17HS5941 | TB6600 Driver |
| DC Motor | JY-37V | Cytron MD10C Driver |

---

## 🎯 Actuation Points

| Point | Description |
|---|---|
| Lead Screw | Linear actuation from stepper motor |
| Converter PWM Pin | PWM control to DC-DC converter |
| Breaking Cable | Mechanical breaking actuation |

---

## 📡 Wireless Communication

Onboard wireless modules connect to the MCU via UART:

- **WiFi Module (ESP32)** — Wi-Fi communications
- **Bluetooth Module** — Bluetooth communications

Data path:

```
MCU (UART) → WiFi / Bluetooth Module → Channel → Internet Access Point → Cloud Storage (Things Speak) → MATLAB GUI (Laptop)
```

The **MATLAB GUI** runs on a laptop and visualizes/logs data received from the cloud channel.

---

## 🖼️ PCB Visuals

> ⚠️ These are **render/export images only**. The editable KiCad source files are kept private.

### Schematic

![Schematic](./images/SCHEMATIC.png)

### PCB Routing

![PCB Routing](./images/PCB%20ROUTING.png)

![PCB Routing 2](./images/PCB%20ROUTING%202.png)

### 3D Look

![PCB 3D Look 1](./images/PCB%203D%20LOOK%201.png)

![PCB 3D Look 2](./images/PCB%203D%20LOOK%202.png)

---

## 📁 Folder Structure

```
EURUS old system pcb/
├── README.md                      # This file (public documentation)
├── .gitignore                     # Ignores KiCad cache/backups & OS files
├── images/                        # Public visual assets
│   ├── SCHEMATIC.png              # Schematic preview + system block diagram
│   ├── PCB ROUTING.png            # Top-layer routing view
│   ├── PCB ROUTING 2.png          # Bottom-layer / alternate routing view
│   ├── PCB 3D LOOK 1.png          # 3D render angle 1
│   └── PCB 3D LOOK 2.png          # 3D render angle 2
└── (KiCad source files kept locally, not published)
   ├── uerus.kicad_pro
   ├── uerus.kicad_sch
   └── uerus.kicad_pcb
```

---

## 🔒 License / Access

This repository is **private**. Only the visual documentation (images + this README) is shared within the repository.  
The actual KiCad design files are **not** included and remain under local control.

If you need the source project files, contact the repository owner directly.

---

## 🙋 Quick Reference

| Item | Detail |
|---|---|
| MCU | Arduino Mega |
| Stepper Driver | TB6600 |
| DC Driver | Cytron MD10C |
| Stepper Motor | NEMA 17HS5941 |
| DC Motor | JY-37V |
| Wireless | ESP32 (Wi-Fi) + Bluetooth Module |
| GUI | MATLAB GUI (laptop) |
| Cloud | Things Speak / Cloud Storage |
| Format | KiCad project |
