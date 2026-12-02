# AUTOMATIC-PLANT-WATERING-SYSTEM-USING-IoT
# Automatic Plant Watering System using IoT (ESP32)

An embedded systems and IoT prototype built around an **ESP32** microcontroller, an analog **soil-moisture sensor**, a **relay module**, and a **low-voltage DC water pump**. The firmware reads calibrated soil moisture, controls watering using hysteresis thresholds to prevent rapid relay chatter, and hosts a local **2.4 GHz Wi-Fi web dashboard** for live monitoring and threshold adjustment.

> **Author:** Panga . Durga Prasad Rao (Department of ECE, Parul University)  
> **Internship / Project Duration:** Nov 8 – Nov 18 (Academic Year 2026–2027)  
> **Repository:** <https://github.com/pangaprasad1432-netizen/AUTOMATIC-PLANT-WATERING-SYSTEM-USING-IoT>

---

## System Architecture

![High-Level Architecture](images/high_level_architecture.svg)

## Features

- **Calibrated Soil Moisture Sensing:** Reads 12-bit averaged ADC samples on `GPIO 34` (`ADC1`) and maps dry/wet calibration points to `0–100%`.
- **Hysteresis Pump Control:** Starts the pump below a configurable lower threshold (default `30%`) and stops it at or above an upper threshold (default `60%`) to avoid relay chatter.
- **Local Wi-Fi Web Dashboard:** Hosted on port `80` by the ESP32, displaying live moisture %, raw ADC value, pump status, Wi-Fi RSSI, and interactive threshold controls.
- **Dry-Run Protection:** Includes an optional maximum continuous pump runtime guard (`MAX_PUMP_RUN_MS`) with dashboard lockout reset.
- **Offline Resilience:** Moisture sensing and pump control continue even if the Wi-Fi connection temporarily drops.

![Web Dashboard Preview](images/dashboard_preview.svg)

---

## Hardware Pin Mapping

| Component | Pin / Terminal | ESP32 / Power Connection | Purpose |
| :--- | :--- | :--- | :--- |
| Soil-moisture sensor | `AO` | `GPIO 34` (ADC1 input) | Analog soil-moisture signal (`<= 3.3V`) |
| Relay module | `IN` | `GPIO 26` | Pump ON/OFF control signal |
| Relay module | `VCC` / `GND` | Module-rated supply & common `GND` | Relay input circuitry power |
| DC water pump | `+` / `-` | Separate DC supply via relay `COM` & `NO` | Switches pump safely |
| ESP32 Wi-Fi | — | 2.4 GHz Wi-Fi network | Hosts local HTTP dashboard |

> **Important:** Do not power the DC pump from ESP32 GPIO pins. Confirm your sensor's analog output voltage (`<= 3.3V`) and your relay module's active level (`RELAY_ACTIVE_LOW`) before connecting power. See [circuit_diagram/WIRING_GUIDE.md](circuit_diagram/WIRING_GUIDE.md) for full wiring details.

![Low-Level Wiring Diagram](circuit_diagram/wiring_diagram.svg)

---

## Repository Structure

```text
AUTOMATIC-PLANT-WATERING-SYSTEM-USING-IoT/
├── Automatic_Plant_Watering/
│   └── Automatic_Plant_Watering.ino   # ESP32 firmware & embedded web dashboard
├── circuit_diagram/
│   ├── WIRING_GUIDE.md                # Pinout table & pre-power safety checklist
│   └── wiring_diagram.svg             # Low-level hardware wiring diagram
├── documentation/
│   └── INTERNSHIP_REPORT.md           # Complete industrial internship report
├── images/
│   ├── control_flow.svg               # Firmware control-loop flowchart
│   ├── dashboard_preview.svg          # Local web UI layout preview
│   └── high_level_architecture.svg    # High-level block diagram
├── .gitignore
└── README.md
```

---

## Getting Started (Arduino IDE)

1. **Install ESP32 Board Support** in Arduino IDE (Boards Manager → search `esp32` by Espressif Systems).
2. **Open the Sketch:** Open `Automatic_Plant_Watering/Automatic_Plant_Watering.ino`.
3. **Configure Wi-Fi & Relay Polarity:**
   - Set `WIFI_SSID` and `WIFI_PASSWORD` to your 2.4 GHz Wi-Fi credentials.
   - Set `RELAY_ACTIVE_LOW` to `true` (active-LOW relay module) or `false` (active-HIGH) to match your hardware.
4. **Upload & Open Serial Monitor** at `115200` baud.
5. **Calibrate Sensor:**
   - Record raw ADC values in dry soil and wet soil from Serial Monitor.
   - Update `DEFAULT_DRY_ADC` and `DEFAULT_WET_ADC`, then re-upload.
6. **Open Dashboard:** Visit the IP address printed in Serial Monitor (`http://<ESP32_IP>/`) from a phone or computer on the same Wi-Fi network.

---

## HTTP Endpoints

| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Serves the local HTML monitoring & threshold control dashboard |
| `GET` | `/api/status` | Returns JSON telemetry (`moisturePercent`, `rawAdc`, `pumpOn`, `safetyLockout`, thresholds, calibration, uptime, RSSI) |
| `POST` | `/api/thresholds` | Updates hysteresis thresholds (`start` and `stop` form params, `0 <= start < stop <= 100`) |
| `POST` | `/api/reset-lockout` | Clears the dry-run safety lockout flag |

---

## Control Flow & Documentation

![Control Flow](images/control_flow.svg)

For the full problem statement, test cases (`TC-01` to `TC-06`), calibration procedure, and future scope, read the complete report in [documentation/INTERNSHIP_REPORT.md](documentation/INTERNSHIP_REPORT.md).
