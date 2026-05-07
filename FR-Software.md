# Firmware ESP32 + App

Le système logiciel est réparti entre :

- ESP32 (temps réel)
- application Flutter (interface utilisateur)

---

## Rôle de l’ESP32

- réception Bluetooth A2DP
- traitement FFT
- gestion LEDs
- réception commandes BLE
- contrôle DSP ampli

---

## Rôle de l’application

- interface utilisateur
- configuration système
- envoi commandes BLE
- sélection des modes

---

## Communication

Application ↔ BLE ↔ ESP32 ↔ I2S ↔ Amplificateur

---

## Contraintes

- synchronisation BLE / audio
- gestion latence
- stabilité connexion