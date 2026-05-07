# Bluetooth

Le système utilise deux technologies Bluetooth distinctes.

## 1. Bluetooth audio (A2DP)

Utilisé pour :

- réception du son
- streaming audio

Fonctionnement :
- connexion à un appareil source
- réception du flux audio
- décodage automatique PCM

---

## 2. Bluetooth Low Energy (BLE)

Utilisé pour :

- contrôle du système
- configuration en temps réel

Paramètres modifiables :
- couleur des LEDs
- volume
- modes d’affichage
- gain audio
- basses et aigus

---

## Communication

Les données BLE sont envoyées sous forme de paquets binaires optimisés pour réduire la latence.

---

## Limites

- portée limitée
- interférences possibles
- dépendance au protocole A2DP pour l’audio