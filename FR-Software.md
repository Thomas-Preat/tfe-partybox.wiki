# Firmware ESP32

Le firmware ESP32 constitue le cœur du système.

---

## Fonctions principales

- réception Bluetooth A2DP
- décodage audio PCM
- transmission I2S
- analyse FFT audio
- gestion LEDs
- communication BLE

---

## Architecture logicielle

### 1. Audio
Callback Bluetooth → buffer PCM → I2S

### 2. Analyse
FFT en temps réel sur buffer audio

### 3. LED
conversion fréquence → affichage visuel

### 4. Contrôle
BLE → paramètres système

---

## Temps réel

Le système fonctionne sans blocage :

- callbacks audio continus
- FFT déclenchée automatiquement
- LED mises à jour indépendamment

---

## Point critique

La stabilité dépend fortement :

- du Bluetooth A2DP
- du timing FFT
- de la charge CPU ESP32