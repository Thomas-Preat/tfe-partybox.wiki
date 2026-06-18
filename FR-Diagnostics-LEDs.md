# Diagnostic : problème de LEDs

Cette page décrit les vérifications à effectuer lorsque les LEDs ne s'allument pas, restent bloquées sur une couleur ou ne réagissent plus correctement aux commandes.

## Symptômes

Les symptômes les plus fréquents sont :

- aucune LED ne s'allume ;
- les LEDs restent éteintes après le démarrage ;
- les LEDs restent bloquées sur une seule couleur ;
- les animations ne fonctionnent pas ;
- les LEDs ne réagissent pas à la musique ;
- certaines LEDs fonctionnent alors que d'autres restent éteintes.

---

## Étape 1 : vérifier l'alimentation des LEDs

Les LEDs WS2812B nécessitent :

- une alimentation correcte ;
- une masse commune avec l'ESP32 ;
- une connexion DATA fonctionnelle.

Vérifier :

- la présence de la tension d'alimentation ;
- les connexions VCC ;
- les connexions GND.

Une absence d'alimentation empêche totalement le fonctionnement des LEDs.

---

## Étape 2 : vérifier la connexion DATA

Le bandeau LED utilise uniquement trois connexions :

- VCC ;
- GND ;
- DATA.

Contrôler :

- que le fil DATA est correctement connecté ;
- qu'il est branché sur la bonne broche de l'ESP32 ;
- qu'aucune soudure n'est cassée.

Une rupture de la ligne DATA empêche toute communication avec les LEDs.

---

## Étape 3 : vérifier le sens du bandeau

Les LEDs WS2812B possèdent un sens de circulation des données.

Vérifier que :

- l'entrée DATA IN est connectée à l'ESP32 ;
- la sortie DATA OUT est orientée vers la suite du bandeau.

Un branchement inversé empêche complètement le fonctionnement.

---

## Étape 4 : vérifier l'application mobile

Tester plusieurs commandes :

- changement de couleur ;
- modification de luminosité ;
- changement d'animation.

Si certaines commandes fonctionnent mais pas d'autres, le problème peut provenir du logiciel plutôt que du matériel.

---

## Étape 5 : vérifier les modes réactifs à la musique

Les animations musicales reposent sur l'analyse du flux audio reçu par l'ESP32.

Si :

- les couleurs fixes fonctionnent ;
- les animations classiques fonctionnent ;
- mais les modes musicaux restent inactifs ;

alors le problème peut être lié à :

- l'analyse STFT ;
- les seuils de détection ;
- l'absence de lecture audio.

Tester avec une musique plus forte ou plus dynamique.

---

## Étape 6 : vérifier la luminosité

Une luminosité réglée trop faible peut donner l'impression que les LEDs sont éteintes.

Vérifier :

- le niveau de luminosité configuré ;
- les paramètres de l'animation active.

---

## Étape 7 : vérifier les LEDs individuellement

Si seules certaines LEDs fonctionnent :

- inspecter le bandeau ;
- rechercher une LED endommagée ;
- vérifier les soudures intermédiaires.

Sur les WS2812B, une LED défectueuse peut parfois interrompre la transmission des données vers les LEDs suivantes.

---

## Causes les plus fréquentes

| Cause | Probabilité |
|---------|---------|
| Alimentation absente | Élevée |
| Fil DATA débranché | Élevée |
| Bandeau branché à l'envers | Élevée |
| Luminosité réglée trop faible | Moyenne |
| Paramètres d'animation incorrects | Moyenne |
| LED défectueuse sur le bandeau | Moyenne |
| Problème logiciel | Faible |

---

## Vérification rapide

1. Vérifier l'alimentation des LEDs.
2. Vérifier les connexions VCC, GND et DATA.
3. Vérifier le sens du bandeau.
4. Tester une couleur fixe depuis l'application.
5. Tester une animation simple.
6. Tester un mode réactif à la musique.
7. Vérifier l'état physique du bandeau LED.

Cette procédure permet de diagnostiquer la majorité des problèmes rencontrés avec le système d'éclairage du prototype.