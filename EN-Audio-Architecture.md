# Audio Architecture

The audio system is based on an architecture entirely controlled by the ESP32.

---

## Main Audio Chain

Phone → Bluetooth A2DP → ESP32 → I2S → DSP Amplifier → Speakers

---

## Role of the ESP32

The ESP32 is responsible for:

* receiving the Bluetooth audio stream (A2DP)
* decoding the audio signal into PCM data
* performing real-time processing (STFT-based audio analysis for lighting effects)
* transmitting audio through the I2S bus

---

## Audio Output (I2S)

The audio signal is transmitted digitally to the amplifier using the I2S protocol (Inter-IC Sound).

Advantages:

* low latency
* stable digital transmission
* reduced analog noise and interference
* fewer unnecessary signal conversions

---

## Role of the Amplifier (WONDOM JAB5)

The amplifier module is used as:

* a digital-to-analog converter
* a power amplifier
* an audio DSP platform

---

## Integrated DSP

The onboard ADAU1701 DSP provides:

* audio equalization
* filtering
* tone adjustment
* sound enhancement

The DSP can be configured using SigmaStudio to adapt the audio response to different speaker configurations and listening environments.

---

## Conclusion

The ESP32 serves as the central audio controller, handling Bluetooth reception, audio analysis, and I2S transmission, while the amplifier performs digital signal processing and power amplification before driving the speakers.
