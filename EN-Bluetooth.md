# Bluetooth

The system uses Bluetooth as its primary interface for both audio reception and remote control.

---

## 1. Audio Bluetooth (A2DP)

The ESP32 operates as a Bluetooth audio receiver.

Functions:

* receiving the audio stream from a smartphone or other device
* decoding the audio data into PCM samples
* forwarding the audio stream to the amplifier through I2S

---

## 2. Control Bluetooth (BLE)

Bluetooth Low Energy (BLE) is used for system control and configuration.

Functions:

* volume control
* LED mode management
* audio parameter adjustment
* user interaction through the mobile application

---

## Separation of Roles

The Bluetooth stack is divided into two independent functions:

* **A2DP** → audio streaming only
* **BLE** → control and configuration only

This separation allows audio playback and user commands to operate simultaneously without interrupting each other.

---

## Advantages

* wireless audio playback
* real-time system control
* low-power communication for configuration
* compatibility with most modern smartphones

---

## Conclusion

Bluetooth is divided into two independent channels: A2DP for audio streaming and BLE for control. This architecture improves system stability while maintaining flexibility and ease of use.
