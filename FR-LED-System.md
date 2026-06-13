# Système LED

Le système LED est entièrement contrôlé par l’ESP32.

---

## Fonctionnement

Le signal audio est analysé via STFT (Short-Time Fourier Transform), méthode consis-
tant à découper le signal audio en fenêtres temporelles successives afin d’en extraire
l’évolution fréquentielle dans le temps, permettant ainsi de générer des effets lumineux
réactifs en temps réel.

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