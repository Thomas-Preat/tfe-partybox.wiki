# System Overview

The Open Source PartyBox is a modular speaker system built around an ESP32 microcontroller, a DSP amplifier, and a mobile application.

---

## Overall Architecture

Mobile Phone (Flutter App)
↓ BLE
ESP32 (audio + control + LEDs)
↓ I2S
WONDOM JAB5 (DSP + amplification)
↓
Speakers

---

## Component Roles

### ESP32

* Bluetooth audio receiver
* STFT audio analysis
* LED control
* BLE communication
* System management

### DSP Amplifier

* Audio amplification
* Digital signal processing
* Integrated equalization
* Final audio conversion and output

### Mobile Application

* User interface
* Real-time control
* System configuration

---

## Design Philosophy

The system was designed around three core principles:

* hardware modularity
* flexible software control
* complete repairability
