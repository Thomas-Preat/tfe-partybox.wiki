# Vue générale du système

Le système PartyBox est basé sur une architecture modulaire centrée autour d’un microcontrôleur ESP32.

Il est conçu pour séparer clairement les fonctions principales :

- réception audio
- traitement du signal
- amplification
- visualisation lumineuse
- contrôle utilisateur

## Architecture globale

Le flux principal du système est le suivant :

Source Bluetooth → ESP32 → I2S → Amplificateur → Haut-parleur

En parallèle :

Audio → FFT → Analyse fréquentielle → LEDs

## Blocs fonctionnels

### Bloc audio
- Réception Bluetooth A2DP
- Décodage audio PCM

### Bloc traitement
- Analyse FFT en temps réel
- Extraction des bandes de fréquences

### Bloc sortie
- I2S vers amplificateur
- Contrôle matrice LED

### Bloc contrôle
- BLE pour configuration
- Ajustement des paramètres en temps réel

## Philosophie

Le système est conçu pour être :

- modulaire
- réparable
- évolutif
- indépendant des composants propriétaires