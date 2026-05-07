# Présentation du prototype

Le prototype représente une version fonctionnelle de la PartyBox Open Source basée sur un ESP32.

---

## Objectif

Valider :

- la chaîne audio Bluetooth
- la sortie I2S vers ampli
- le contrôle LED en temps réel
- la communication BLE

---

## Architecture réelle

ESP32 centralise :

- Bluetooth A2DP
- BLE contrôle
- FFT audio
- gestion LED

---

## Particularités du prototype

- alimentation via amplificateur
- matrice LED intégrée
- traitement audio embarqué
- contrôle mobile possible

---

## Limites

- prototype non optimisé énergétiquement
- câblage temporaire
- dépendance forte à l’ESP32

---

## Conclusion

Ce prototype valide la faisabilité du système modulaire audio + LED.