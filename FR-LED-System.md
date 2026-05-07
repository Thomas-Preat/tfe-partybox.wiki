# Système LED

Le système LED est entièrement contrôlé par l’ESP32.

---

## Fonctionnement

Le signal audio est analysé via FFT.

Chaque bande de fréquence contrôle :

- hauteur des colonnes LED
- intensité lumineuse
- couleur

---

## Indépendance

Les LEDs ne sont pas directement connectées à l’ampli.

Elles fonctionnent comme un système visuel indépendant piloté par ESP32.

---

## Modes

- spectre audio dynamique
- couleur fixe
- dégradés
- animations

---

## Objectif

Créer une visualisation temps réel du signal audio.