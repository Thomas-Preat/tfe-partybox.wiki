# Diagnostic : aucun son

Cette page décrit les vérifications à effectuer lorsque la party box s'allume correctement mais qu'aucun son n'est émis par les haut-parleurs.

## Symptômes

Les symptômes les plus fréquents sont :

- la party box démarre normalement ;
- les LEDs fonctionnent ;
- l'application mobile se connecte correctement ;
- la musique semble être lue sur le smartphone ;
- aucun son ne sort des haut-parleurs.

---

## Étape 1 : vérifier la connexion Bluetooth audio

S'assurer que le smartphone est connecté au périphérique Bluetooth audio.

Vérifier :

- que la connexion A2DP est active ;
- que la musique est effectivement en cours de lecture ;
- que le périphérique de sortie sélectionné est la party box.

Tester avec une autre application audio si nécessaire.

---

## Étape 2 : vérifier le volume

Contrôler :

- le volume du smartphone ;
- le volume configuré dans l'application mobile ;
- les réglages DSP éventuellement appliqués.

Un volume réglé à zéro ou un gain très faible peut donner l'impression que le système ne fonctionne pas.

---

## Étape 3 : vérifier la réception audio sur l'ESP32

Si les LEDs réactives à la musique fonctionnent :

- le flux audio est probablement bien reçu par l'ESP32 ;
- la connexion Bluetooth A2DP fonctionne normalement.

Si les LEDs musicales restent totalement inactives malgré la lecture audio, le problème peut se situer au niveau de la réception Bluetooth.

---

## Étape 4 : vérifier la liaison I2S

L'audio est transmis numériquement entre l'ESP32 et le module WONDOM JAB5 via une liaison I2S.

Vérifier :

- les connexions I2S ;
- les soudures ;
- les connecteurs ;
- l'absence de fils débranchés.

Une interruption de cette liaison empêche totalement la transmission du son.

---

## Étape 5 : vérifier l'amplificateur

Contrôler :

- que le module WONDOM JAB5 est correctement alimenté ;
- qu'aucun composant n'est visiblement endommagé ;
- qu'aucune odeur de brûlé n'est présente.

Si l'amplificateur ne reçoit pas correctement son alimentation, aucune sortie audio ne sera produite.

---

## Étape 6 : vérifier les haut-parleurs

Inspecter :

- les connecteurs des haut-parleurs ;
- les câbles ;
- les soudures.

Vérifier également :

- qu'aucun fil n'est débranché ;
- qu'aucun haut-parleur n'est endommagé.

Un test avec un autre haut-parleur compatible peut permettre d'isoler la panne.

---

## Étape 7 : vérifier le DSP

Si l'amplificateur est alimenté et que le flux audio arrive correctement :

- vérifier les réglages DSP ;
- vérifier que les gains ne sont pas réglés à zéro ;
- vérifier qu'aucun filtre ne coupe totalement la sortie.

Une mauvaise configuration DSP peut bloquer complètement le signal audio.

---

## Causes les plus fréquentes

| Cause | Probabilité |
|---------|---------|
| Volume réglé à zéro | Élevée |
| Mauvaise connexion Bluetooth audio | Élevée |
| Câble haut-parleur débranché | Élevée |
| Liaison I2S déconnectée | Moyenne |
| Amplificateur non alimenté | Moyenne |
| Mauvaise configuration DSP | Moyenne |
| Haut-parleur défectueux | Faible |

---

## Vérification rapide

Pour localiser rapidement le problème :

1. Vérifier que la musique est bien lue sur le smartphone.
2. Vérifier le volume.
3. Vérifier si les LEDs réagissent à la musique.
4. Vérifier les connexions I2S.
5. Vérifier les connexions des haut-parleurs.
6. Vérifier l'alimentation du module WONDOM JAB5.

Cette procédure permet généralement d'identifier la majorité des problèmes audio rencontrés sur le prototype.