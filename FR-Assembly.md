# Assemblage général

Cette page décrit l’assemblage global du système PartyBox Open Source.

## Principe général

Le système est conçu en modules indépendants :

- module audio (ESP32)
- module amplification
- module LED
- alimentation
- structure mécanique

---

## Étapes d’assemblage

### 1. Préparation du châssis
- Vérifier les supports imprimés 3D
- Prévoir les fixations des modules
- Organiser les passages de câbles

### 2. Installation électronique
- Fixer l’ESP32
- Connecter l’amplificateur
- Installer la matrice LED
- Vérifier les masses communes

### 3. Câblage audio
- ESP32 → I2S → Amplificateur
- Vérification des broches BCLK, LRCLK, DATA

### 4. Alimentation
- Distribution 5V
- Vérification stabilité tension
- Ajout éventuel de condensateurs de filtrage

---

## Vérifications finales

- Test Bluetooth audio
- Test BLE contrôle
- Test LEDs
- Test volume

---

## Objectif

Obtenir un système fonctionnel, modulaire et facilement démontable.