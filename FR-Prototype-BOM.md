# Composants utilisés

Cette page recense les principaux composants utilisés dans le prototype de la party box open source.

L'objectif est de faciliter la maintenance, la réparation et le remplacement des différents éléments du système. Les références indiquées correspondent aux composants utilisés lors du développement, mais peuvent être remplacées par des équivalents compatibles lorsque cela est pertinent.

## Contrôleur principal

| Composant | Référence |
|-----------|------------|
| Microcontrôleur | ESP32 DevKit |

### Rôle
- Réception audio Bluetooth A2DP
- Communication BLE avec l'application mobile
- Contrôle des effets lumineux
- Analyse audio pour les animations LED

## Amplification audio

| Composant | Référence |
|-----------|------------|
| Amplificateur DSP | WONDOM JAB5 (AA-JA33286) |

### Rôle
- Traitement audio via DSP intégré
- Amplification des haut-parleurs
- Réception du flux audio numérique via I2S

## Éclairage

| Composant | Référence |
|-----------|------------|
| LEDs adressables | WS2812B / NeoPixel |

### Rôle
- Effets lumineux synchronisés avec la musique
- Affichage de couleurs fixes et animations

## Alimentation

| Composant | Référence |
|-----------|------------|
| Module USB-C PD Trigger | Module USB-C Power Delivery 15 V |

### Rôle
- Négociation de la tension avec l'alimentation USB-C
- Alimentation du système audio

Le système peut être alimenté :
- par un chargeur USB-C Power Delivery compatible ;
- par une batterie externe USB-C Power Delivery compatible.

## Haut-parleurs

Les haut-parleurs utilisés dans le prototype proviennent de matériel de récupération.

L'architecture du projet permet néanmoins l'utilisation d'autres haut-parleurs compatibles avec les caractéristiques de l'amplificateur retenu.

## Remplacement des composants

L'un des objectifs du projet est la réparabilité.

Les différents modules (ESP32, amplificateur, LEDs, alimentation) sont indépendants et peuvent être remplacés sans modifier l'ensemble du système.

Lors d'un remplacement, il est recommandé de vérifier :
- la compatibilité électrique ;
- les tensions d'alimentation ;
- les interfaces de communication utilisées (I2S, BLE, GPIO).