# HDFS - Hadoop Distributed File System

Version utilisée : **2.7.3** en Standalone (sans YARN, ni MapReduce)

## Présentation générale

HDFS est un système de fichiers distribué. Il est constitué essentiellement de :

* Un **NameNode**. Il stocke les méta-données du système de fichiers et reçoit les requêtes client.
* Des **DataNodes**. Ils stockent les données. 

Les fichiers sont divisés en blocs de taille élémentaire. Ces blocs sont dupliqués sur les différents DataNodes. Chauque DataNode envoit régulièrement au NameNode des *HeartBeats* et des *BlockReports* (liste des blocs stockés sur le DataNode). Le NameNode fait la translation entre un fichier et les blocs qui le constituent, et les DataNodes possédant ces blocs.

Les **pannes** possibles :

* Crash d'un DataNode
* Crash d'un NameNode. Pour contrer, on utilise HDFS High Availability + automatic failover. 
* Network partition !!

La partition du réseau, même avec HDFS High Availability, peut rendre des blocs indisponibles ou encore rendre le cluster complétement indisponible, par une séparation des NameNodes du reste du cluster. La *meilleure* solution, augmenter la réplication des éléments.


## Fonctionnalités

* **Scalabilité verticale et horizontale** : sur des configurations hétérogènes

* **Fiable et tolérant à la panne** : des DataNodes par défaut, des NameNodes avec de la configuration supplémentaire

* **Intégrité des données** : les checksums sont périodiquement vérifiées pour détecter des blocs corrompus, et le cas échéant, dupliquer les originaux.

* **Localité des données** : possible avec YARN et MapReduce

## Architecture fonctionnelle dans Mazerunner

![hdfs_functional_view.png](https://github.com/Ataww/SDTD-Mazerunner/blob/master/docs/img/hdfs_functional_view.png)

### Haute disponibilité

Dans un cluster HDFS standard (sans HA), l'unique NameNode est un *single point of failure*. En cas de maintenance du serveur ou de crash du NameNode, le cluster entier devient inaccessible. 
HDFS High Availability, disponible depuis HDFS 2, permet de gérer simultanément 2 NameNodes : l'un en mode Active, l'autre en mode StandBy. En cas de crash de l'Active NameNode, le StandBy NameNode passe automatiquement en mode Active.

Pour maintenir la consistence du cluster :

* les métadonnées des deux NameNodes sont synchronisées. Pour ce faire, les 2 NameNodes communiquent en permanence avec des démons JournalNodes (dupliqués pour la redondance), qui storent l'EditLog (log des modifications). L'Active NameNode publit ses modifications aux JournalNodes. Le StandBy NameNode lit les modifications et les applique à son propre namespace. Avant de passer en mode Active, il s'assure d'avoir récupérer toutes les modifications.

* un seul NameNode doit être en mode Active à un instant donné. Dans le cas contraire, les métadonnées des deux NameNodes vont divergées (Split-brain scenario). Pour ce faire, un seul NameNode est autorisé à écrire par les JournalNodes (lock). Un Quorum ZooKeeper permet l'élection de l'Active NameNode.

* Les ZKFailoverControllers sont des démons surveillant les NameNodes. Ils sont présents sur les machines des NameNodes et se chargent de les représenter auprés du Quorum ZooKeeper et de passer le Standby NameNode en Active.

### Monitoring

Chaque instance de processus est surveillée à l'aide de Monit, qui assure le rétablissement des processus en cas de crash.

Pour voir le status des processus, par l'interface web de monit (server-address:2812, admin:admin) ou se connecter via cli  :
```
$ sudo monit status
```

Le Quorum ZooKeeper est surveillé par l'intermédiaire de script/global_server.


## Infrastructure
Les différents services liés à l'outil HDFS sont déployés de la sorte sur nos machines
![HDFS_Infrastructure](https://github.com/Ataww/SDTD-Mazerunner/blob/master/docs/img/HDFS_infrastructure.png)

Rq: Le nombre de machines que nous utilisons nous a contraint à placer des services différents sur les mêmes machines, ce qui n'est pas à reproduire dans une réelle application en production dans un soucis de tolérance aux pannes.

## Déploiement
Le déploiement des machines HDFS est automatisé dans des scripts Python et suit la logique suivante:
![HDFS_deployment](https://github.com/Ataww/SDTD-Mazerunner/blob/master/docs/img/HDFS_deployment.png)

## Rôle applicatif

HDFS permet la circulation des données tout au long du processus. Il stocke temporairement les données à traiter pour le calcul des recommendations d'un utilisateur ainsi que le résultat du calcul. 

![HDFS_role](https://github.com/Ataww/SDTD-Mazerunner/blob/master/docs/img/HDFS_role.png)