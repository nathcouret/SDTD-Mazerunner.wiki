# HDFS - Hadoop Distributed File System

## Présentation

HDFS est un système de fichiers distribué, redondant et fiable. Il est tolérant aux fautes, par conception.
HDFS fait partie du framework Hadoop (HDFS, YARN, MR). Dans le cadre de la stack Mazerunner, YARN ne sera pas utilisé et Spark sera directement sur HDFS (Standalone Mode).
Version utilisée : 2.7.3

## Architecture fonctionnelle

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

Le Quorum ZooKeeper est surveillé par l'intermédiaire de script/global_server.



Un cluster HDFS est composé d'un **NameNode** et de **DataNodes**.
Les fichiers sont divisés en blocs, qui sont répliqués sur les DataNodes.

### Le NameNode :
* centralisé, gère les métadonnées et le namespace.
* reçoit les requêtes client.
* est un *single point of failure*. Il peut être dédoublé (cf **Secondary NameNode** et **HA**)

### Les DataNodes :
* stockent les blocs.
* n'ont aucune connaissance des fichiers d'origine.
* envoient régulièrement des **HeartBeats** au NameNode.
* envoient la liste des blocs stockés: **BlockReport**

## failures

### 3 types de pannes:
1 NameNode failure :

2 DataNode failure :
	DataNode déclaré mort après 10min (par défaut) sans HeartBeat

3 Network partition :

### Pour tester les pannes:
1 Trouver le pid du daemon concerné :

    $ jps

2 Terminer brutalement :

    $ sudo kill -9 <pid>

(à wrap dans un script à lancer dps la machine "manager")

## Intégration
Installation du client :
* Installation classique d'Hadoop
* Copie des fichiers de configuration du cluster /etc/hadoop/
* accés via CLI : 

    $ hdfs dfs <commande>

* accés via API python avec l'URI du cluster `hdfs://...`

## Infrastructure

![HDFS_Infrastructure](https://github.com/Ataww/SDTD-Mazerunner/blob/master/docs/img/HDFS_infrastructure.png)

## Déploiement

![HDFS_deployment](https://github.com/Ataww/SDTD-Mazerunner/blob/master/docs/img/HDFS_deployment.png)