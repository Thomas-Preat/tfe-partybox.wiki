# Logiciel et firmware

## Présentation

Le système repose principalement sur un ESP32 utilisant un firmware embarqué pour gérer :
- le Bluetooth audio ;
- les LEDs ;
- les contrôles audio ;
- les interactions utilisateur.

---

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| ESP-IDF / Arduino | Firmware ESP32 |
| Bluetooth A2DP | Réception audio |
| I2S | Transmission audio |
| PWM | Contrôle amplificateur |
| GitHub | Versioning |

---

## Fonctionnalités logicielles

- Réception Bluetooth
- Contrôle LEDs
- Gestion du volume
- Gestion de la balance
- Synchronisation lumineuse

---

## Structure logicielle

Le firmware est séparé en plusieurs modules :
- audio ;
- LEDs ;
- Bluetooth ;
- contrôle utilisateur ;
- diagnostic.

---

## Mise à jour du firmware

Le firmware peut être mis à jour :
- via USB ;
- via OTA (optionnel).

---

## Logs et debug

Le système dispose :
- d’une sortie série ;
- de logs de debug ;
- d’informations de diagnostic.