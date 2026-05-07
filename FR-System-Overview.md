# Vue générale du système

Le système PartyBox Open Source est une enceinte modulaire basée sur un ESP32, un amplificateur DSP et une application mobile.

---

## Architecture globale

Téléphone (Flutter App)
        ↓ BLE
ESP32 (audio + contrôle + LEDs)
        ↓ I2S
WONDOM JAB5 (DSP + amplification)
        ↓
Haut-parleurs

---

## Rôles des composants

### ESP32
- récepteur audio Bluetooth
- traitement FFT
- gestion LED
- communication BLE
- contrôle système

### Amplificateur DSP
- amplification audio
- traitement numérique du son
- égalisation intégrée
- conversion finale audio

### Application mobile
- interface utilisateur
- contrôle en temps réel
- configuration du système

---

## Philosophie

Le système est conçu autour de trois axes :

- modularité matérielle
- contrôle logiciel flexible
- réparabilité complète