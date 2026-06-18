# ESP32 Firmware + Mobile App

The software system is split between:

- ESP32 (real-time processing)
- Flutter mobile application (user interface)

---

## ESP32 Role

- Bluetooth A2DP audio reception  
- STFT audio analysis  
- LED management  
- BLE command handling  
- audio DSP control via amplifier interface  

---

## Mobile Application Role

- user interface  
- system configuration  
- BLE command transmission  
- mode selection  

---

## Communication Flow

Application ↔ BLE ↔ ESP32 ↔ I2S ↔ Amplifier

---

## Constraints

- BLE and audio synchronization  
- latency management  
- connection stability  