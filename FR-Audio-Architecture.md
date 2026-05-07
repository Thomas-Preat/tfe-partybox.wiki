# Architecture audio

Le système audio repose sur une chaîne numérique complète basée sur l’ESP32.

## Chaîne audio

Bluetooth A2DP → Décodage PCM → Buffer audio → I2S → Amplificateur → Haut-parleur

---

## Fonctionnement

### 1. Réception Bluetooth
L’ESP32 reçoit un flux audio compressé via A2DP.

### 2. Décodage
Le flux est converti en signal PCM 16 bits.

### 3. Transmission I2S
Le signal est envoyé via le bus I2S vers l’amplificateur.

### 4. Amplification
L’amplificateur transforme le signal en sortie haute puissance.

---

## Particularité du projet

L’ESP32 reste actif en continu pour :

- éviter les coupures audio
- maintenir le flux I2S actif
- réduire les parasites lors des transitions

---

## Contraintes

- dépendance au Bluetooth
- latence variable selon source
- limitation de bande passante audio