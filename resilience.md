# Tolérances aux pannes

## Présentation générale

De manière globale, en plus des différents outils utilisés pour la résilience telle que zookeeper ou haproxy, cette stack dispose d'un serveur globale pour la gestion des pannes. Ce serveur va avoir pour rôle de lancer de manière période des vérifications de status des différents service. Selon les résultats obtenue, le service pourra être redémarré ou même installé sur une nouvelle machine.
De plus pour permettre un suivie facile des erreurs de fonctionnement des status, un mail est envoyé dés lors qu'une erreur est détecté. Dans le message du mail est indiqué si l'erreur à put être solutionné de maniére automatique.

## Infrastructure mise en place

![](https://github.com/Ataww/SDTD-Mazerunner/blob/master/docs/img/resilience-infra.png)

## Interface suivie de status

En s'appuyant sur cette outils de gestion de status, une interface web a été implémentée. Elle permet de démarrer ou arrêter un service au travers d'un bouton, déplus il affiche le status des différentes services qui sont actuellement installés.

![](https://github.com/Ataww/SDTD-Mazerunner/blob/master/docs/img/webapp_resilience.png)
