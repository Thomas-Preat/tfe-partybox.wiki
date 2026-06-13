# Gestion de l’alimentation

L’alimentation du système repose sur l’utilisation de l’USB-C Power Delivery (USB-C PD).

Cette approche permet d’utiliser des alimentations modernes et facilement disponibles tout en conservant une bonne modularité.

## Architecture retenue

Le prototype utilise un module USB-C PD Trigger permettant de négocier automatiquement une tension de 15 V avec une alimentation compatible.

Cette tension est ensuite directement utilisée pour alimenter l’amplificateur WONDOM JAB5.

L’ESP32 est alimenté à partir de la sortie 5 V disponible sur le module amplificateur.

## Sources d’alimentation compatibles

Le système peut être alimenté par :

- un chargeur USB-C Power Delivery ;
- une batterie externe (power bank) compatible USB-C Power Delivery ;
- toute autre source USB-C capable de fournir la tension négociée.

Aucune batterie n'est intégrée dans le prototype.

Ce choix permet de réduire :
- le coût du système ;
- la complexité électronique ;
- les contraintes liées à la gestion et à la sécurité des batteries lithium-ion.

## Avantages de cette approche

- utilisation d’un standard largement répandu ;
- remplacement facile de la source d’alimentation ;
- réduction du nombre de composants ;
- maintenance simplifiée ;
- compatibilité avec une alimentation secteur ou une batterie externe.

## Limites

- nécessite une alimentation USB-C Power Delivery compatible ;
- autonomie dépendante d’une batterie externe lorsqu’une utilisation nomade est souhaitée ;
- puissance maximale limitée par la source d’alimentation utilisée.

## Composants principaux

| Composant | Rôle |
|------------|------------|
| Module USB-C PD Trigger | Négociation de la tension USB-C |
| Chargeur USB-C PD ou batterie externe | Source d'alimentation |
| WONDOM JAB5 | Amplification audio et distribution de l'alimentation |
| ESP32 | Contrôle du système |

## Réparation et remplacement

L’un des objectifs du projet étant la réparabilité, les éléments liés à l’alimentation peuvent être remplacés indépendamment :

- module USB-C PD Trigger ;
- câble USB-C ;
- alimentation secteur ;
- batterie externe USB-C Power Delivery.

Aucune modification logicielle n’est nécessaire lors du remplacement de ces composants.