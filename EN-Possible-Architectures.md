# Possible Architectures

The project can be implemented using different architectures depending on the intended use, performance requirements, and budget.

## 1. ESP32-Based Architecture (Current Design)

* ESP32 handles Bluetooth audio, system control, and LED management
* I2S connection to the amplifier
* LED matrix connected directly to the ESP32

Advantages:

* low cost
* compact design
* all-in-one solution
* reduced component count

Limitations:

* limited processing power
* restricted advanced audio processing capabilities

---

## 2. Architecture with External DAC

* ESP32 used mainly for Bluetooth reception
* external DAC for audio conversion
* separate amplifier module

Advantages:

* improved audio quality
* clear separation between functional blocks
* greater flexibility when selecting audio components

Limitations:

* increased hardware complexity
* additional wiring and components
* higher overall cost

---

## 3. Advanced Modular Architecture

* dedicated Bluetooth module
* external DSP for audio processing
* separate microcontroller for LED control

Advantages:

* maximum scalability
* optimal repairability
* independent replacement of subsystems
* easier experimentation with different audio chains

Limitations:

* higher integration complexity
* increased number of potential failure points
* higher development and maintenance costs

---

## Conclusion

The current architecture represents a compromise between:

* simplicity
* cost
* performance
* modularity

It provides the features required for the project while remaining accessible, repairable, and easy to reproduce.
