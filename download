# 🏍️ Smart Helmet-Based Rider Safety & Intelligent Bike Ignition Control System

> A real-time embedded safety platform that prevents road accidents caused by drunk driving, riding without a helmet, and unauthorized vehicle use — by physically blocking bike ignition unless all safety conditions are met.

**SIP ID:** 2526S0290
**Team:** Mr. RV. Srihari, Mr. R. Yogesh, Mr. P. Arun Vishal
**Guide:** Dr. K. Annamalai, Professor, Dept. of Automobile Engineering

![Project Poster](images/project_poster.jpg)

---

## 📖 Overview

Two major, well-documented contributors to two-wheeler fatalities are **riding without a helmet** and **drunk driving**, with **unauthorized vehicle use** (theft/underage riding) a related risk. Existing solutions are either passive (helmet laws) or reactive (post-accident response). This project takes an **active, preventive** approach: the bike simply will not start unless every safety condition is verified in real time.

Three ESP32 microcontrollers communicate wirelessly over **ESP-NOW** (no router/internet required) to enforce a **6-point safety check** before enabling ignition.

## ⚙️ How It Works

| Unit | ESP32 # | Role |
|---|---|---|
| **Helmet Unit** | #1 | Reads MQ-3 (alcohol), strap switch, IR face sensor, battery — broadcasts every 500ms |
| **Bike Control Unit** | #2 | Runs the 6-point safety check, drives the ignition relay, forwards status every 200ms |
| **HMI Unit** | #3 | TFT display + RGB LED + buzzer for real-time rider feedback |

**The 6 conditions that must all pass before ignition is enabled:**

1. Helmet paired (authorized MAC address)
2. Helmet worn (strap/capacitive sensor)
3. Face detected inside helmet (IR sensor)
4. Alcohol clear (MQ-3 below threshold)
5. Rider present on seat (FSR pressure sensor)
6. Helmet actively connected (packet received within 2s)

Full architecture, data packet formats, and the safety-logic flowchart are in [`docs/system_architecture.md`](docs/system_architecture.md).

## 📊 Prototype Results

| Metric | Result |
|---|---|
| Overall system accuracy | 96.7% (100 trials) |
| False negative rate | 0% — unsafe ignition never permitted |
| Avg. ignition response time | 1.2 seconds |
| Alcohol detection response | ~8.3 seconds (incl. MQ-3 warm-up) |
| Power consumption | ~450 mA @ 5V |

Full test scenarios and the calibration procedure are in [`docs/testing_and_validation.md`](docs/testing_and_validation.md).

## 📁 Repository Structure

```
smart-helmet-safety-system/
├── firmware/
│   ├── helmet_unit/            # ESP32 #1 — sensors & transmission
│   ├── bike_control_unit/      # ESP32 #2 — safety logic & ignition relay
│   ├── hmi_unit/               # ESP32 #3 — TFT display & alerts
│   └── utilities/
│       └── get_mac_address/    # Helper sketch to find each board's MAC
├── docs/
│   ├── system_architecture.md  # Topology, packet structs, safety flow, power
│   ├── bill_of_materials.md    # Full BOM with costs & specs
│   ├── pin_configuration.md    # GPIO pin maps for all 3 units
│   ├── testing_and_validation.md
│   └── development_phases.md   # Build plan, future scope, project summary
├── images/
│   └── project_poster.jpg
└── README.md
```

## 🚀 Getting Started

### Hardware
See the full parts list and costs in [`docs/bill_of_materials.md`](docs/bill_of_materials.md), and wiring in [`docs/pin_configuration.md`](docs/pin_configuration.md).

### Firmware Setup

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) and add ESP32 board support.
2. Install the **TFT_eSPI** library (for the HMI unit) and configure `User_Setup.h` for your specific display.
3. Flash `firmware/utilities/get_mac_address/get_mac_address.ino` to each ESP32 to find its MAC address.
4. Update the peer MAC addresses in `helmet_unit.ino` (`bikeMAC[]`) and `bike_control_unit.ino` (`hmiMAC[]`).
5. Flash the final firmware to each of the three units:
   - `firmware/helmet_unit/helmet_unit.ino` → Helmet Unit ESP32
   - `firmware/bike_control_unit/bike_control_unit.ino` → Bike Control Unit ESP32
   - `firmware/hmi_unit/hmi_unit.ino` → HMI Unit ESP32
6. Calibrate the MQ-3 alcohol sensor — see [`docs/testing_and_validation.md`](docs/testing_and_validation.md).
7. Pair a helmet to the bike by holding the Bike Unit's pair button and powering on the helmet.

## 🔭 Future Scope

- GSM-based SMS alerts to family on alcohol detection
- GPS tracking for tamper/theft events
- Companion mobile app (Bluetooth monitoring)
- MQTT cloud dashboard for fleet management
- MPU6050-based crash detection with auto-alert
- OTA firmware updates

See [`docs/development_phases.md`](docs/development_phases.md) for the full roadmap.

## 🌐 Alignment

This project aligns with **SDG 3: Good Health & Well-being** and India's National Road Safety Policy.

## 📄 License

Released under the [MIT License](LICENSE).
