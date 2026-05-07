# Architectures possibles

Le projet peut être réalisé selon plusieurs architectures selon les besoins.

## 1. Architecture ESP32 (actuelle)

- ESP32 gère Bluetooth + traitement + LEDs
- I2S vers amplificateur
- Matrice LED connectée directement

Avantages :
- faible coût
- compact
- tout-en-un

Limites :
- puissance limitée
- traitement audio avancé restreint

---

## 2. Architecture avec DAC externe

- ESP32 uniquement Bluetooth
- DAC externe pour conversion audio
- Amplificateur séparé

Avantages :
- meilleure qualité audio
- séparation claire des blocs

---

## 3. Architecture modulaire avancée

- module Bluetooth dédié
- DSP externe pour traitement audio
- microcontrôleur séparé pour LEDs

Avantages :
- évolutivité maximale
- réparabilité optimale

---

## Conclusion

L’architecture actuelle est un compromis entre :

- simplicité
- coût
- performance
- modularité