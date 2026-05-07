# Bluetooth

Le système utilise le Bluetooth comme interface principale de réception audio et de contrôle.

---

## 1. Bluetooth audio (A2DP)

L’ESP32 agit comme récepteur audio Bluetooth.

Fonctions :

- réception du flux audio
- décodage en PCM
- transmission vers I2S

---

## 2. Bluetooth de contrôle (BLE)

Le BLE est utilisé pour :

- contrôle du volume
- gestion des modes LED
- modification des paramètres audio
- interaction utilisateur

---

## Séparation des rôles

- A2DP → audio uniquement
- BLE → contrôle uniquement

---

## Conclusion

Le Bluetooth est séparé en deux canaux indépendants pour garantir stabilité et modularité.