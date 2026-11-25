# AnalogPulse

AnalogPulse is a cat-themed desktop monitor for my Ubuntu server. Instead of opening a web dashboard, it uses two physical MG90S servo needles to show CPU/GPU load and RAM usage over Wi-Fi, with a 0.96" OLED screen in the middle and a WS2812B LED strip behind the mouth slot.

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

## Repository Structure

- `v1/` - Initial OLED and potentiometer test code (`SnapDash.ino`)
- `V2/firmware/` - Main ESP32-S3 code (`main.ino`)
- `3D_disign/` - Autodesk Fusion files (`.f3d`, `.step`, `.stl`)
- `images/` - Screenshots of the Fusion 3D model
- `BOM.csv` - Parts list with prices and links