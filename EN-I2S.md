# I2S

The I2S (Inter-IC Sound) bus is used to transmit the digital audio stream between the ESP32 and the amplifier.

---

## Purpose

The I2S interface is responsible for:

* transmitting PCM audio data
* providing low-latency communication
* maintaining a stable and continuous digital audio signal

Unlike analog audio connections, I2S keeps the signal in digital form until it reaches the amplifier's DSP and conversion stages.

---

## I2S Signal Chain

ESP32 → I2S → WONDOM JAB5 → Speakers

---

## Signals Used

The I2S connection is composed of three main signals:

* **BCLK (Bit Clock)** – synchronizes individual audio bits
* **LRCLK (Left/Right Clock)** – indicates the active audio channel
* **DATA** – carries the PCM audio samples

These signals allow reliable transmission of stereo audio between devices.

---

## Advantages

* higher audio quality compared to direct analog output
* reduced susceptibility to electrical noise
* low latency
* direct compatibility with the amplifier's integrated DSP
* fewer unnecessary digital-to-analog conversions
* simplified audio signal path

---

## Conclusion

I2S provides a reliable and efficient digital audio connection between the ESP32 and the WONDOM JAB5 amplifier. By keeping the signal digital throughout most of the audio chain, it helps improve sound quality while reducing noise and integration complexity.
