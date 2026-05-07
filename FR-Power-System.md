# Gestion de l’alimentation

Le système peut être alimenté de plusieurs façons selon la configuration.

## Architecture actuelle

- alimentation fournie par l’amplificateur
- tension 5V utilisée pour l’ESP32

---

## Distribution

- ESP32 alimenté via régulateur interne
- LEDs alimentées séparément selon configuration
- amplificateur alimenté directement

---

## Contraintes

- stabilité de tension critique
- pics de consommation lors des LEDs
- nécessité de filtrage

---

## Sécurité

- protection contre inversion de polarité
- limitation des courts-circuits
- gestion thermique de l’amplificateur