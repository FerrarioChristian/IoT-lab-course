# SmartMuseumCase - Distributed IoT Security & Environmental Monitoring

[![Language](https://img.shields.io/badge/Language-C%2B%2B%20%2F%20Arduino-00979D.svg?style=flat-square&logo=arduino)](https://www.arduino.cc/)
[![Hardware](https://img.shields.io/badge/Hardware-NodeMCU%20ESP8266-E7352C.svg?style=flat-square&logo=espressif)](https://www.espressif.com/)
[![Protocol](https://img.shields.io/badge/Protocol-MQTT-660066.svg?style=flat-square&logo=mqtt)](https://mqtt.org/)
[![Database](https://img.shields.io/badge/Telemetry-InfluxDB-22ADF6.svg?style=flat-square&logo=influxdb)](https://www.influxdata.com/)
[![Bot](https://img.shields.io/badge/Notifications-Telegram%20Bot%20API-24A1DE.svg?style=flat-square&logo=telegram)](https://core.telegram.org/bots)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Academic%20Project%20%2F%20Archived-lightgrey.svg?style=flat-square)]()

A multi-node, distributed Internet of Things (IoT) monitoring and intrusion-detection system designed for museum artifact preservation and premises safety. Built on the **NodeMCU ESP8266** platform, SmartMuseumCase integrates anti-tamper showcase sensors, environmental hazard detectors, and a centralized master alarm node communicating asynchronously over **MQTT**.

Developed by **Christian Ferrario** as part of the **Internet of Things Laboratory Course** at the **University of Milano-Bicocca**.

---

## System Architecture

```mermaid
flowchart TD
    subgraph EdgeNodes["Edge Sensing Nodes (ESP8266)"]
        TECA["TecaNode (Showcase Protection)<br/>• Ultrasonic HC-SR04 (Proximity)<br/>• Knock/Vibration (Tamper)<br/>• DHT11 (Temp/Humidity)<br/>• Photoresistor (Ambient Light)"]
        FIRE["FireNode (Hazard Safety)<br/>• Optical Flame Sensor (Analog/Digital)<br/>• Interrupt-driven Fire Detection"]
    end

    subgraph Broker["MQTT Broker"]
        MQTT[("Central MQTT Broker")]
    end

    subgraph CentralNode["Master Coordinator (CentralAlarmNode - ESP8266)"]
        CORE["Alarm Logic Engine"]
        WEB["Embedded HTTP Dashboard (PROGMEM)"]
        ACT["Actuators (Buzzer, Status LEDs, OLED)"]
    end

    subgraph ExternalServices["Cloud & Messaging Integration"]
        TG["Telegram Bot API (Remote Alerts & Control)"]
        INFLUX[("InfluxDB Time-Series Telemetry")]
    end

    TECA -- "Telemetry & Sensor Alerts (MQTT)" --> MQTT
    FIRE -- "Emergency Trigger (MQTT)" --> MQTT
    MQTT -- "Pub/Sub Messaging" --> CORE
    CORE --> ACT
    CORE --> WEB
    CORE -- "Bi-directional Control" <--> TG
    CORE -- "Sensor Metrics Push" --> INFLUX
```

---

## Hardware Nodes & Sensor Configurations

### 1. Central Alarm Node (`CentralAlarmNode`)
The central orchestrator of the distributed network. It aggregates state from all peripheral edge nodes and manages alerts:
- **Embedded Web Dashboard:** Serves a modern dark-mode responsive dashboard directly from ESP8266 flash memory (`PROGMEM`), showing real-time sensor metrics and threshold controls.
- **Telegram Bot Remote Control (`UniversalTelegramBot`):** Pushes high-priority alerts with sound to security personnel. Supports interactive chat commands:
  - `/status` — Query current network and sensor states.
  - `/arm` & `/disarm` — Toggle intrusion detection active state.
  - `/mute` — Silence active acoustic buzzers.
  - `/test_fire` & `/test_impact` — Simulate emergency triggers.
- **Time-Series Telemetry:** Streams environmental and intrusion metrics to an **InfluxDB** instance for long-term audit logs.
- **Physical Actuators:** Drives audio buzzers, warning LEDs, and local status display.

### 2. Showcase Protection Node (`TecaNode`)
Monitors the micro-climate and physical integrity of valuable display cases:
- **HC-SR04 Ultrasonic Sensor:** Tracks visitor proximity to detect unauthorized boundary crossings.
- **Piezo Knock / Shock Sensor:** Hardware-interrupt driven detection of physical impacts or glass-cutting attempts.
- **DHT11 Sensor:** Continuously monitors conservation ambient temperature and relative humidity.
- **LDR Photo-Resistor:** Detects illumination shifts and display case opening.

### 3. Fire & Environmental Hazard Node (`FireNode`)
Dedicated early-warning node for fire hazard detection:
- **Optical Flame Sensor:** Combines analog flame intensity sampling with a digital comparator interrupt for instantaneous fire detection.

---

## Network & Communication Protocols

- **MQTT Messaging:** Standardized publish/subscribe topics decouple edge nodes from the master alarm unit:
  - Telemetry topics: `museum/nodes/<node_id>/telemetry`
  - Alarm triggers: `museum/alarms/<node_id>/trigger`
  - Control topics: `museum/config/<node_id>/thresholds`
- **Wi-Fi Provisioning:** Integrates `WiFiManager` to provide an on-demand captive portal for Wi-Fi credential provisioning without hardcoding passwords.
- **Local Testing Mock Server:** Includes `mock_webserver.py`, a lightweight Python server that dynamically extracts the `PROGMEM` HTML dashboard from `Dashboard.h` to preview and test the UI locally without flashing firmware.

---

## Circuit Schematics & Deliverables

Full hardware wiring schematics created in **Fritzing** are included in the repository:
- `SmartMuseumCase/presentazione_1/`: Initial breadboard schematics and circuit diagrams (`.fzz`, `.svg`, `.png`).
- `SmartMuseumCase/presentazione_2/`: Multi-node schematics for CentralAlarm, TecaNode, and FireNode (`.fzz`, `.png`).

---

## Getting Started

### Prerequisites
- **Arduino IDE** (or **PlatformIO**) with the **ESP8266 Board Package** installed.
- Required Arduino Libraries:
  - `ESP8266WiFi`
  - `PubSubClient` (for MQTT)
  - `WiFiManager`
  - `UniversalTelegramBot`
  - `DHT sensor library`
  - `Adafruit Unified Sensor`

### Flashing Firmware
1. Open the target node sketch in Arduino IDE:
   - `SmartMuseumCase/nodes/CentralAlarmNode/CentralAlarmNode.ino`
   - `SmartMuseumCase/nodes/TecaNode/TecaNode.ino`
   - `SmartMuseumCase/nodes/FireNode/FireNode.ino`
2. Configure Wi-Fi, MQTT Broker IP, and Telegram Bot tokens in `Config.h`.
3. Select board: `NodeMCU 1.0 (ESP-12E Module)`.
4. Connect via USB and flash the firmware.

### Running the Local Dashboard Mock Server
To preview and test the embedded dashboard interface on your desktop:

```bash
python3 mock_webserver.py
```
Open `http://localhost:8000` in your web browser.

---

## Status & Disclaimer

> [!NOTE]
> **Academic Project — Completed & Archived.**
> This repository represents academic coursework completed for the IoT Laboratory course at the University of Milano-Bicocca. It is preserved for portfolio and demonstration purposes.
