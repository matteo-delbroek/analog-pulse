# AnalogPulse 🐱⏱️

**AnalogPulse** is a cat-themed, ESP32-S3-powered analog desktop monitor featuring two physical servo-driven dial gauges, a central 0.96" OLED status display, and an addressable WS2812B LED status bar. Evolved from the initial **v1 (SnapDash / DeskPulse)** OLED & rotary dial prototype, **V2** connects over Wi-Fi to display real-time system metrics (such as CPU/GPU load and RAM usage) in a retro-style physical dashboard.

## ✨ Project Versions & Evolution

- **v1 (`v1/SnapDash.ino`):** Initial OLED & potentiometer prototype featuring a 128×64 I2C OLED UI with a weather status header and an analog-controlled 5–60 minute focus/study timer.
- **V2 (`V2/firmware/main.ino`):** Full cat-themed desktop monitor with dual MG90S servo dial gauges (`0% – 100%`), a central 0.96" OLED readout, a WS2812B RGB status bar, and an onboard status/debugging LED.

## 3D Enclosure Design

I modeled the case in Autodesk Fusion (`3D_disign/`). It has two cat ears on top, embossed `0 - 25 - 50 - 75 - 100` scales on the front for both gauges, a cutout in the middle for the OLED screen, and a slot underneath for the RGB LED strip.

![Front view of the enclosure](images/enclosure-front.png)

![Inside view of the enclosure](images/enclosure-inside.png)

## Project Versions

- **v1 (`v1/SnapDash.ino`):** First prototype using a 128x64 I2C OLED and a 10k potentiometer to build a simple focus timer UI.
- **V2 (`V2/firmware/main.ino`):** Main version for the ESP32-S3 with two MG90S servos, the OLED screen, WS2812B LEDs, and a debug LED.

## Bill of Materials

The full parts list with SKUs, prices, and TinyTronics links is in [`BOM.csv`](BOM.csv). Total component cost is **€ 46.20** (excluding shipping).

## Wiring (ESP32-S3)

| Component | Pin | ESP32-S3 Pin |
| --- | --- | --- |
| Left Servo (CPU/GPU) | Signal (Orange) | GPIO 4 |
| Right Servo (RAM) | Signal (Orange) | GPIO 5 |
| OLED Display (SSD1306) | SDA | GPIO 8 |
| OLED Display (SSD1306) | SCL | GPIO 9 |
| WS2812B LED Strip | DIN | GPIO 6 |
| Status / Debug LED | Anode (+ via 220Ω) | D9 |
| Power | VCC / 5V | 5V |
| Ground | GND | GND |

## 📁 Repository Structure

```text
analog-pulse/
├── v1/
│   └── SnapDash.ino        # Initial OLED & rotary potentiometer prototype
├── V2/
│   └── firmware/
│       └── main.ino        # Main ESP32-S3 dual-servo, OLED & LED firmware
├── 3D_disign/              # Autodesk Fusion 3D models (.step, .stl & .f3d enclosure, back cover & needles)
├── BOM.md                  # Standalone Bill of Materials with TinyTronics links
└── README.md               # Project documentation, BOM, and wiring diagram