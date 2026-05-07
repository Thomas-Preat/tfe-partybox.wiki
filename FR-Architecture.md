# Architecture du système

## Vue générale

Le système est composé de plusieurs modules indépendants afin de faciliter :
- la maintenance ;
- la réparation ;
- le remplacement des composants ;
- les améliorations futures.

## Modules principaux

### Raspberry Pi
Gestion :
- lecture audio ;
- serveur web ;
- communication réseau ;
- interface utilisateur.

### Raspberry Pi Pico
Gestion temps réel :
- LEDs ;
- PWM ;
- animations lumineuses ;
- capteurs éventuels.

### Amplificateur
Amplification du signal audio vers les haut-parleurs.

### DAC audio
Conversion numérique → analogique pour améliorer la qualité sonore.

### Batterie
Alimentation autonome du système.

### LEDs
Éclairage synchronisé avec la musique.

## Communication entre modules

| Module | Communication |
|---|---|
| Pi ↔ Pico | USB / Série |
| Pi ↔ DAC | I2S |
| Pico ↔ LEDs | GPIO |
| Pi ↔ Application | Bluetooth / Wi-Fi |

## Philosophie de conception

Chaque module doit pouvoir être :
- remplacé ;
- testé ;
- démonté ;
- documenté indépendamment.