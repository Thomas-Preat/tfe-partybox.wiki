# Vue générale du système

Le système PartyBox repose sur une architecture audio entièrement contrôlée par un ESP32.

---

## Architecture globale

Téléphone
→ Bluetooth A2DP
→ ESP32
→ I2S
→ Amplificateur DSP (WONDOM JAB5)
→ Haut-parleurs

En parallèle :

ESP32 → LEDs (visualisation audio)
ESP32 → BLE (contrôle utilisateur)

---

## Rôles des composants

### ESP32
- récepteur audio Bluetooth
- traitement FFT
- génération effets LED
- interface de contrôle BLE
- sortie audio I2S

### Amplificateur WONDOM JAB5
- amplification audio
- DSP intégré ADAU1701
- conversion signal numérique → analogique
- gestion puissance haut-parleurs

---

## Philosophie du système

Le système est conçu comme :

- un cœur audio embarqué (ESP32)
- un étage de puissance intelligent (ampli DSP)
- un système visuel indépendant (LEDs)
- un contrôle utilisateur distant (BLE)