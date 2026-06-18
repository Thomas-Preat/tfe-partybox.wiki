# Prototype Overview

<img width="306" height="408" alt="image" src="https://github.com/user-attachments/assets/87cb6965-a666-4fd3-b042-a5848ce814f2" />

## Overview

This open-source party box was developed as part of a final-year engineering project. The goal is to provide a portable, modular, and repairable speaker system with fully documented hardware and software.

The project combines Bluetooth audio streaming, music-reactive lighting effects, and remote control via a mobile application, while prioritizing the use of standard and easily replaceable components.

---

## Features

The prototype currently supports:

- Bluetooth A2DP audio playback  
- Bluetooth Low Energy (BLE) connection to a mobile application  
- control of LED colors and animations  
- music-synchronized lighting effects  
- volume control  
- audio equalization (gain, bass, treble)  
- USB-C Power Delivery power supply  

---

## System Architecture

The system is built around several independent modules:

| Component | Function |
|-----------|----------|
| ESP32 | Bluetooth reception, system control, LED management |
| WONDOM JAB5 | DSP and audio amplification |
| WS2812B LEDs | Addressable lighting effects |
| Flutter application | User interface and control |
| USB-C PD Trigger module | Power management |

The ESP32 receives the Bluetooth audio stream from a smartphone and forwards it digitally to the audio module via I2S.

In parallel, the same audio stream is analyzed to generate synchronized lighting effects.

---

## Project Philosophy

The system is designed around several core principles:

- use of open-source technologies  
- repairability of all hardware modules  
- minimal use of proprietary components  
- public documentation  
- ease of replication  
- modular architecture allowing upgrades and replacements  

This approach enables users to rebuild, modify, or adapt the system to their own needs.

---

## Current Status

The prototype is fully functional and meets the main objectives of the project.

Audio playback, lighting effects, and control features run simultaneously on a single ESP32 while maintaining stable performance under normal usage conditions.

All source code, documentation, and maintenance information are available in this repository.