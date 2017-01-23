# HDFS - Hadoop Distributed File System

## Présentation

HDFS est un système de fichiers distribué, redondant et fiable. Il est tolérant aux fautes, par conception.
HDFS fait partie du framework Hadoop (HDFS, YARN, MR). Dans le cadre de la stack Mazerunner, YARN ne sera pas utilisé et Spark sera directement sur HDFS (Standalone Mode).
Version utilisée : 2.7.3

## Architecture fonctionnelle

![hdfs_functional_view.png](https://github.com/Ataww/SDTD-Mazerunner/blob/master/docs/img/hdfs_functional_view.png)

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