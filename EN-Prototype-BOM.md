# Components Used

This page lists the main components used in the open-source party box prototype.

The goal is to facilitate maintenance, repair, and replacement of the different system elements. The references provided correspond to the components used during development, but may be replaced by compatible equivalents when appropriate.

---

## Main Controller

| Component | Reference |
|-----------|----------|
| Microcontroller | ESP32 DevKit |

### Role

- Bluetooth A2DP audio reception  
- BLE communication with the mobile application  
- LED effects control  
- Audio analysis for lighting animations  

---

## Audio Amplification

| Component | Reference |
|-----------|----------|
| DSP Amplifier | WONDOM JAB5 (AA-JA33286) |

### Role

- Audio processing via integrated DSP  
- Speaker amplification  
- Digital audio reception via I2S  

---

## Lighting System

| Component | Reference |
|-----------|----------|
| Addressable LEDs | WS2812B / NeoPixel |

### Role

- Music-synchronized lighting effects  
- Static colors and animated patterns  

---

## Power Supply

| Component | Reference |
|-----------|----------|
| USB-C PD Trigger module | USB-C Power Delivery 15 V module |

### Role

- Negotiation of voltage with USB-C power sources  
- Power distribution to the audio system  

The system can be powered by:
- a compatible USB-C Power Delivery charger  
- a compatible USB-C Power Delivery power bank  

---

## Speakers

The speakers used in the prototype come from recycled hardware.

However, the system architecture allows the use of other speakers compatible with the specifications of the chosen amplifier.

---

## Component Replacement

One of the main objectives of the project is repairability.

All modules (ESP32, amplifier, LEDs, power supply) are independent and can be replaced without modifying the rest of the system.

When replacing components, it is recommended to verify:

- electrical compatibility  
- power supply voltages  
- communication interfaces (I2S, BLE, GPIO)  