# Système LED

Le système LED est basé sur une matrice adressable contrôlée par l’ESP32.

## Organisation

- 12 colonnes
- 6 lignes
- chaque colonne représente une bande de fréquence

---

## Fonctionnement

Le signal audio est analysé via FFT.

Chaque bande contrôle :

- hauteur des LEDs
- intensité lumineuse
- couleur

---

## Modes

- spectre audio (FFT)
- couleur fixe
- dégradé
- animation dynamique

---

## Traitement

Les données audio sont transformées en temps réel :

Audio → FFT → Bandes → LEDs

---

## Limites

- résolution limitée
- dépendance au timing audio
- consommation électrique élevée à pleine luminosité