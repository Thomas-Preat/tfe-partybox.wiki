# I2S

Le bus I2S est utilisé pour transmettre le flux audio numérique entre l’ESP32 et l’amplificateur.

---

## Rôle

- transmission audio PCM
- faible latence
- signal stable et continu

---

## Chaîne I2S

ESP32 → I2S → WONDOM JAB5 → haut-parleurs

---

## Configuration

- BCLK
- LRCLK
- DATA

---

## Avantage

- meilleure qualité que sortie analogique directe
- réduction du bruit
- compatibilité avec DSP interne de l’ampli