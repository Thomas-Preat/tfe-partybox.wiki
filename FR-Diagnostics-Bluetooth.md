# Diagnostic : problème Bluetooth

Cette page décrit les vérifications à effectuer lorsque la party box n'apparaît pas dans la liste des appareils Bluetooth ou lorsqu'une connexion Bluetooth ne peut pas être établie.

## Symptômes

Les symptômes les plus fréquents sont :

- la party box est alimentée mais n'apparaît pas dans la liste des appareils Bluetooth ;
- la connexion échoue systématiquement ;
- la connexion est instable ;
- l'application mobile ne détecte pas l'ESP32 ;
- la diffusion audio ne fonctionne pas.

---

## Étape 1 : vérifier que le système est démarré

Avant toute chose, vérifier que :

- l'alimentation fonctionne correctement ;
- l'ESP32 est alimenté ;
- les LEDs ou autres indicateurs de fonctionnement sont actifs.

Si la party box ne démarre pas du tout, consulter la page :

- **Aucun démarrage**

---

## Étape 2 : vérifier la portée Bluetooth

Le Bluetooth possède une portée limitée.

Essayer :

- de rapprocher le smartphone de la party box ;
- d'éliminer les obstacles importants ;
- de limiter les sources d'interférences à proximité.

---

## Étape 3 : redémarrer les appareils

Redémarrer :

- la party box ;
- le smartphone ;
- l'application mobile si elle est utilisée.

De nombreux problèmes de connexion sont résolus par un simple redémarrage.

---

## Étape 4 : vérifier l'appairage existant

Si un appareil a déjà été associé :

1. Supprimer l'ancien appairage sur le smartphone.
2. Relancer une recherche Bluetooth.
3. Réessayer la connexion.

Une ancienne configuration peut parfois empêcher une reconnexion correcte.

---

## Étape 5 : vérifier le Bluetooth audio

Si la party box apparaît mais qu'aucune musique ne peut être diffusée :

- vérifier que le profil audio Bluetooth est bien sélectionné ;
- vérifier que la lecture est envoyée vers la party box ;
- tester avec une autre application audio.

---

## Étape 6 : vérifier le Bluetooth Low Energy (BLE)

L'application mobile utilise le Bluetooth Low Energy (BLE).

Si l'application ne détecte pas la party box :

- vérifier que le Bluetooth est activé ;
- vérifier que les autorisations Bluetooth sont accordées à l'application ;
- relancer une recherche de périphériques.

Selon le système d'exploitation, certaines autorisations de localisation peuvent également être nécessaires pour le scan BLE.

---

## Étape 7 : vérifier la charge du système

Dans certaines situations, l'ESP32 peut être fortement sollicité :

- lecture audio Bluetooth ;
- calcul de la STFT ;
- animations lumineuses complexes ;
- communication BLE simultanée.

Selon le smartphone utilisé et la quantité de données échangées, cela peut occasionnellement provoquer des ralentissements ou des difficultés de connexion.

Un redémarrage du système permet généralement de rétablir un fonctionnement normal.

---

## Causes les plus fréquentes

| Cause | Probabilité |
|---------|---------|
| Bluetooth désactivé sur le smartphone | Élevée |
| Ancien appairage corrompu | Élevée |
| Distance trop importante | Moyenne |
| Autorisations BLE manquantes | Moyenne |
| ESP32 non démarré | Moyenne |
| Charge système élevée | Faible |
| Problème matériel ESP32 | Faible |

---

## Vérification rapide

1. Vérifier que la party box est alimentée.
2. Vérifier que le Bluetooth est activé sur le smartphone.
3. Supprimer les anciens appairages.
4. Redémarrer la party box.
5. Relancer une recherche Bluetooth.
6. Vérifier les autorisations de l'application mobile.

Cette procédure permet de résoudre la majorité des problèmes de connexion Bluetooth rencontrés sur le prototype.