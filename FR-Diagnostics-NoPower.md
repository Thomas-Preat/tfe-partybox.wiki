# Diagnostic : aucun démarrage

Cette page décrit les vérifications à effectuer lorsque la party box ne démarre pas ou ne montre aucun signe d'activité.

## Symptômes

Les symptômes les plus courants sont :

- aucune LED ne s'allume ;
- aucun son n'est émis ;
- l'ESP32 n'apparaît pas sur Bluetooth ;
- l'amplificateur ne semble pas alimenté ;
- aucun signe de fonctionnement après branchement de l'alimentation.

---

## Étape 1 : vérifier l'alimentation USB-C

Vérifier que :

- le câble USB-C est correctement branché ;
- l'alimentation USB-C fonctionne ;
- l'alimentation est compatible USB-C Power Delivery ;
- le connecteur USB-C n'est pas endommagé.

Si possible, tester avec un autre câble ou une autre alimentation.

---

## Étape 2 : vérifier le module USB-C PD Trigger

Le module USB-C PD Trigger doit négocier automatiquement la tension avec l'alimentation.

Contrôler :

- l'absence de dommages visibles ;
- l'absence d'odeur de brûlé ;
- la présence de la tension attendue en sortie à l'aide d'un multimètre.

Si aucune tension n'est présente en sortie, le module peut être défectueux.

---

## Étape 3 : vérifier l'amplificateur

L'amplificateur WONDOM JAB5 reçoit directement l'alimentation principale.

Vérifier :

- les connecteurs d'alimentation ;
- les borniers ;
- les éventuels fusibles présents ;
- l'absence de composants endommagés.

Mesurer la tension d'entrée afin de confirmer que l'alimentation atteint correctement le module.

---

## Étape 4 : vérifier l'ESP32

Si l'amplificateur est alimenté mais que le système reste inactif :

- vérifier que l'ESP32 reçoit bien son alimentation ;
- contrôler les connexions entre l'ESP32 et l'amplificateur ;
- vérifier que le voyant d'alimentation de la carte s'allume.

Si nécessaire, connecter l'ESP32 à un ordinateur afin de vérifier qu'il est toujours détecté.

---

## Étape 5 : vérifier le câblage

Inspecter visuellement :

- les fils d'alimentation ;
- les connecteurs ;
- les soudures ;
- les borniers.

Rechercher :

- un câble débranché ;
- un fil sectionné ;
- une soudure cassée ;
- des traces de court-circuit.

---

## Causes les plus fréquentes

| Cause | Probabilité |
|---------|---------|
| Alimentation USB-C défectueuse | Élevée |
| Câble USB-C défectueux | Élevée |
| Module USB-C PD Trigger défectueux | Moyenne |
| Connecteur desserré | Moyenne |
| ESP32 non alimenté | Moyenne |
| Court-circuit ou erreur de câblage | Faible |

---

## Si le problème persiste

Si toutes les étapes précédentes ont été vérifiées :

1. Déconnecter tous les périphériques non essentiels.
2. Alimenter uniquement l'amplificateur et l'ESP32.
3. Vérifier les tensions à chaque étape de la chaîne d'alimentation.
4. Consulter les autres pages de diagnostic du wiki.

Dans la majorité des cas, la panne provient de l'alimentation, du câble USB-C ou d'une connexion desserrée.