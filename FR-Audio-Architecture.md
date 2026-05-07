# Architecture audio

Le système audio repose sur une architecture entièrement pilotée par l’ESP32.

---

## Chaîne audio principale

Téléphone → Bluetooth A2DP → ESP32 → I2S → Amplificateur DSP → Haut-parleurs

---

## Rôle de l’ESP32

L’ESP32 est responsable de :

- réception du flux audio Bluetooth (A2DP)
- décodage du signal en PCM
- traitement temps réel (FFT pour visualisation)
- transmission audio via bus I2S

---

## Sortie audio (I2S)

Le signal audio est envoyé via I2S vers l’amplificateur.

Avantages :

- faible latence
- transmission numérique stable
- réduction du bruit analogique

---

## Rôle de l’amplificateur (WONDOM JAB5)

Le module amplificateur est utilisé comme :

- convertisseur numérique → analogique
- amplificateur de puissance
- processeur audio DSP (optionnel)

---

## DSP intégré

Le ADAU1701 permet :

- égalisation audio
- filtrage
- ajustement tonal
- amélioration du rendu sonore

---

## Conclusion

L’ESP32 est le cœur audio du système, tandis que l’amplificateur agit comme étage de puissance et de traitement final du signal.