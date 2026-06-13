# Présentation du prototype

<img width="3060" height="4080" alt="image" src="https://github.com/user-attachments/assets/87cb6965-a666-4fd3-b042-a5848ce814f2" />

## Aperçu

Cette party box open source a été développée dans le cadre d'un travail de fin d'études avec pour objectif de proposer une enceinte portable, modulaire et réparable, dont l'ensemble du matériel et du logiciel est documenté.

Le projet combine diffusion audio Bluetooth, effets lumineux réactifs à la musique et contrôle à distance via une application mobile, tout en privilégiant l'utilisation de composants standards facilement remplaçables.

---

## Fonctionnalités

Le prototype permet actuellement :

- la lecture audio via Bluetooth A2DP ;
- la connexion à une application mobile via Bluetooth Low Energy (BLE) ;
- le contrôle des couleurs et animations lumineuses ;
- la synchronisation des effets lumineux avec la musique ;
- le réglage du volume ;
- le réglage de l'égalisation audio (gain, basses et aigus) ;
- l'utilisation d'une alimentation USB-C Power Delivery.

---

## Architecture générale

Le système repose sur plusieurs modules indépendants :

| Composant | Fonction |
|------------|------------|
| ESP32 | Réception Bluetooth, contrôle général et gestion des LEDs |
| WONDOM JAB5 | DSP et amplification audio |
| LEDs WS2812B | Effets lumineux adressables |
| Application Flutter | Contrôle utilisateur |
| Module USB-C PD Trigger | Gestion de l'alimentation |

L'ESP32 reçoit le flux audio Bluetooth depuis un smartphone puis transmet le signal numériquement au module audio via une liaison I2S.

Parallèlement, le même flux audio est analysé afin de générer des animations lumineuses synchronisées avec la musique.

---

## Philosophie du projet

Le projet a été conçu autour de plusieurs principes :

- utilisation de technologies open source ;
- réparabilité des différents modules ;
- limitation des composants propriétaires ;
- documentation publique ;
- facilité de reproduction du prototype ;
- modularité permettant le remplacement ou l'amélioration des composants.

Cette approche permet à d'autres utilisateurs de reconstruire, modifier ou adapter le système selon leurs besoins.

---

## État actuel

Le prototype est entièrement fonctionnel et valide les principaux objectifs du projet.

Les différentes fonctions audio, lumineuses et de contrôle peuvent fonctionner simultanément sur un seul ESP32 tout en conservant un comportement stable dans des conditions normales d'utilisation.

L'ensemble du code source, de la documentation et des informations de maintenance est disponible dans ce dépôt.