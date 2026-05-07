# I2S

Le bus I2S est utilisé pour transmettre le signal audio numérique entre l’ESP32 et l’amplificateur.

## Rôle

- transport du signal audio PCM
- transmission stable et continue
- faible latence

---

## Connexion

ESP32 → I2S → Amplificateur

Signaux utilisés :
- BCLK
- LRCLK
- DATA

---

## Avantages

- qualité audio stable
- faible bruit
- adapté au streaming audio

---

## Particularité du projet

Le flux I2S est maintenu actif en permanence afin d’éviter :

- les pops audio
- les coupures lors des pauses Bluetooth