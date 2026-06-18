# LED System

The LED system is fully controlled by the ESP32.

---

## Operation

The audio signal is analyzed using STFT (Short-Time Fourier Transform), a method that splits the audio signal into successive time windows in order to extract its frequency content over time. This enables real-time frequency-based visual effects.

Each frequency band controls:

- LED column height  
- light intensity  
- color  

---

## Independence

The LEDs are not directly connected to the amplifier.

They operate as an independent visual subsystem driven by the ESP32.

---

## Modes

- dynamic audio spectrum visualization  
- static color mode  
- gradient effects  
- animated patterns  

---

## Objective

To create a real-time visual representation of the audio signal synchronized with the music.