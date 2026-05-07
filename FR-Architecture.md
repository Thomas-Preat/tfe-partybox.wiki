# Architecture du système

## Vue générale

Le système repose sur une architecture embarquée centrée autour d’un ESP32.

L’ESP32 agit comme :
- récepteur Bluetooth audio ;
- contrôleur principal ;
- gestionnaire des LEDs ;
- interface de contrôle pour l’amplificateur.

Cette approche permet :
- une faible consommation énergétique ;
- un coût réduit ;
- une architecture simplifiée ;
- une meilleure réparabilité.

---

## Architecture matérielle

### ESP32

L’ESP32 est le composant central du système.

Fonctions :
- réception audio Bluetooth ;
- traitement des commandes utilisateur ;
- contrôle LEDs ;
- contrôle de l’amplificateur ;
- gestion du système.

---

### Amplificateur audio

Le signal audio est transmis depuis l’ESP32 via le protocole I2S vers un amplificateur numérique.

Fonctions :
- amplification du signal ;
- sortie vers les haut-parleurs ;
- gestion du volume et de l’équilibrage.

---

### Contrôle audio

L’équilibrage et certains réglages audio sont réalisés via PWM envoyé sur les potentiomètres de contrôle de l’amplificateur.

Cela permet :
- contrôle logiciel du volume ;
- balance gauche/droite ;
- automatisation des réglages.

---

### LEDs

Les LEDs sont pilotées directement par l’ESP32.

Fonctions :
- effets lumineux ;
- synchronisation musicale ;
- animations configurables.

---

## Communication entre modules

| Module | Méthode |
|---|---|
| ESP32 → Amplificateur | I2S |
| ESP32 → LEDs | GPIO |
| ESP32 → Contrôle ampli | PWM |
| Smartphone → ESP32 | Bluetooth |

---

## Philosophie de conception

Le système est conçu pour :
- utiliser des composants standards ;
- faciliter le remplacement des modules ;
- simplifier le diagnostic ;
- réduire le nombre de composants propriétaires.