# System Modules Overview

This project is designed as a modular, server-free smart room ecosystem. All satellite nodes communicate wirelessly with the central Main Hub over **ESP-NOW**, allowing anyone building this project to add, remove, or place nodes anywhere in their own room without changing the core architecture.

---

## 1. Main Hub (`ESP32-S3` — Custom PCBA #1)
The central controller and audio/visual interface of the system, powered by a 5V 10A supply.
- **User Interface:** A 3.5" SPI touchscreen displaying an interactive to-do list, exam/event countdowns, real-time room climate, and power consumption.
- **Voice & Audio Feedback:** Dual 4Ω 5W stereo speakers driven by MAX98357A I2S amplifiers and a MicroSD card storing spoken responses, weather briefings, and gentle wake-up alarms.
- **Top Touch Control:** A capacitive touch sensor mounted under the top shell for quick muting or dismissing alerts.
- **Local Sensors:**
  - `BME280`: Temperature, humidity, and barometric pressure.
  - `LD2410C mmWave Radar (Desk Zone)`: Short-range presence detection aimed at the workstation chair.
  - `INA219 Current Sensor`: Monitors power draw and announces when connected devices finish charging.
- **Direct Outputs:** Drives a high-power PWM-dimmable COB desk lamp (via MOSFET) and an addressable WS2812B desk under-glow strip.

---

## 2. RGB & Scene Macro Pad (`ESP32-C3` — Custom PCBA #2)
A tactile desktop macro pad for instant physical control without opening a phone or menu.
- **6 Mechanical Switches:** Trigger room-wide lighting presets, toggle the desk lamp independently, turn off all lights, or activate **Study & Do-Not-Disturb Mode** (starts a Pomodoro timer, sets task lighting to bright white, and mutes hub notifications).
- **Rotary Potentiometer:** Smoothly cycles all active RGB zones through the full color spectrum.

---

## 3. Seating / Room Presence Node (`ESP32-C3` — Mains Powered)
A plug-in node designed for a secondary seating area (e.g., armchair or sofa) and wide room coverage.
- **Ambient Lighting:** Controls a WS2812B LED strip for indirect background lighting.
- **Wide Room Radar (`LD2410C`):** Covers the center of the room with a configurable maximum distance limit (e.g., 3.5m) so it ignores open doorways or hallways while detecting room entry and morning wake-up movement.

---

## 4. Bedside / Nightstand Node (`ESP32-C3` — Mains Powered)
A compact lighting node built into a 3D-printed diffuser lamp for a nightstand or bedside shelf.
- **Sunrise Wake-Up Routine:** Gradually fades from warm amber to soft daylight 15 minutes before the scheduled alarm, paired with the Main Hub's audio alarm until the room radar confirms the user has gotten out of bed.

---

## 5. Battery Door & Cabinet Node (`ESP32-C3` — 18650 Battery)
An ultra-low-power node for wardrobes, display cabinets, or drawers without nearby wall outlets.
- **Deep Sleep Architecture:** Powered by a rechargeable 18650 Li-ion cell and a TP4056 USB-C charging module. The ESP32-C3 remains in Deep Sleep (~10µA) until woken up by a magnetic **reed switch** when a door opens.
- **Automatic Interior Lighting:** Switches on a 5V COB LED strip via an IRLZ44N MOSFET while the door is open and returns to sleep immediately when closed.