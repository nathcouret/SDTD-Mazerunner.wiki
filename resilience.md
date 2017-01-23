# Tolérances aux pannes

## Présentation générale

De manière globale, en plus des différents outils utilisés pour la résilience telle que zookeeper ou haproxy, cette stack dispose d'un serveur globale pour la gestion des pannes. Ce serveur va avoir pour rôle de lancer de manière période des vérifications de status des différents service. Selon les résultats obtenue, le service pourra être redémarré ou même installé sur une nouvelle machine.

## Infrastructure mise en place

![](https://github.com/Ataww/SDTD-Mazerunner/blob/master/docs/img/resilience-infra.png)