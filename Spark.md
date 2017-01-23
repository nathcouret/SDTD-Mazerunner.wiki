# Spark

## Présentation générale

Spark est un framework open-source qui permet de traiter de larges volumes de données. C'est un framework qui est utilisé pour de grosse volumétries de données (supérieur en taille à 1 To de données). Pour des faibles volumétries de données, il existe différents outils plus simple et plus léger à mettre en place.

## Usages

Spark permet de répondre à différents cas d'utilisations :

- Faire de l'analyse de logs
- Traiter des fichiers de texte
- Faire de la recommandations pour des produits, des articles ...
- Faire de la détection de fraude et de la sécurité
- Recherche distribuée (Google, Facebook ...)

## Aspect fondamental

Spark tourne au sein d'un cluster  :
- Spark peut fonctionner de différentes façon au niveau de la gestion du cluster. Il pourra être en standalone ainsi se débrouiller de manières autonome ou alors être managé par les gestionnaires de cluster YARN ou Mesos. Dans un cluster qui contiendra on y trouvera un Master et plusieurs Workers. Dans cette configuration le master joue le role de distribuer les différentes traitement à effectuer aux différents Workers. Par ailleurs, si l'on souhaite être tolérant aux pannes le cluster doit disposer d'un master en standby pour prévenir en cas de perte du premier master. Au fur et à mesure du traitement le master principale fait des sauvegardes dans le second master pour qu'il le master en stand-by soit capable de prendre le relais.
- Spark permet de faire du traitement de manières distribué en répartissant le travaille sur différents noeuds.
- Il se base sur un concept de Hadoop qui est Map Reduce. C'est un modèle de programmation pour traiter de fortes volumétries. Map Reduce possède plusieurs propriétés (équilibrage de charge, tolérance aux pannes, traitements distribués, traitement parallèle). Cela permet de découper la demande en plusieurs problèmes.
 - Spark offre les possibilités de faire persister les données entre plusieurs machines (données stockées en mémoire et/ou sur disque).

## Resilient Distributed Dataset

Les RDD sont au centre du framework spark. Ils peuvent être vue comme des collections oû l'on y stocke des données. Ils possèdent plusieurs propriétés :
- Persistant : Il peuvent être soit sur le disque ou/et sur la mémoire. Le faite de stocker les objects RDD en mémoire permet à spark de réaliser des traitements plus rapide que peut proposer Hadoop (Hadoop réalise des accés disque qui coûte cher).
- Resilient : Cela permet à spark d'être tolérant aux pannes. Car dans un cluster les risques qu'un noeud tombe en panne et ne soit plus accessible est bien réaliste (problème de réseau, de disque ....). De ce faite spark est capable de détecter qu'un noeud est encore en vie ou pas. Ainsi, il va pouvoir être capable de relancer les traitements de l'objet RDD qui ont échoué sur un autre noeud.
- Partitionné : Au travers de spark on a la possibilité de découper les RDD en plusieurs partie. De ce fait, dans une RDD les données vont être partitionné. Soit spark le fait de manière arbitraire ou on a aussi la possibilité de le faire en spécifiant la taille des partitions.
- Distribué : Du faite que les RDD sont partitionnés on peut répartir le traitement sur plusieurs noeud. Ainsi, cela permet à chaque noeud de travailler sur des tailles de données réduites et ainsi d'être capables de répondre le plus rapidement possibles.

## Performances

Pour montrer son efficacité au niveau du traitement des données spark à battu le record précédemment détenue par Hadoop sur un trie distribué. Or comme spécifier avant les données sont en mémoires ce qui permet aux traitements d'être fait jusqu'à 100 fois plus vite qu'avec Hadoop.

Trie de 100 TB de données de maniéres distribué :
- Hadoop :
  * Temps de calcule : 72 minutes
  * Configuration : 2100 noeuds (50400 cores)
- Spark :
  * Temps de calcule : 23 minutes
  * Configuration : 206 noeuds (6592 cores)

## Utilisation dans le cadre du projet

- Un job Spark, qui sera démarré par un orchestrateur Spark, va réaliser une sélection des musiques qui seront recommandées à un utilisateur cible d'une requête. Ce job récupère d'un filesystem basé sur HDFS un fichier résultat d'une requête: celle-ci va chercher les musiques aimées par d'autres personnes et qui ont également aimées au moins une musique de l'utilisateur cible.
- On parse les différentes données du fichier récupéré
- On utilise la fonction map des collections Spark pour sauvegarder en mémoire les noeuds et les arêtes que l'on va utiliser pour la création d'un graphe (sur lequel on effectuera nos algorithmes, voir partie Graphx).
- Une fois les traitements réalisés, on crée un fichier résultat contenant les id des titres recommandés pour l'utilisateur cible, et on l'envoie sur notre filesystem HDFS.

## Infrastructure mise en place

![](https://github.com/Ataww/SDTD-Mazerunner/blob/master/docs/img/spark-infra.png)

### Haute disponibilité

Pour permettre à notre cluster spark d'être résilient on va s'appuyer sur l'outils zookeeper. Il va nous permettre d'élire un leader entre les deux spark. Ainsi dans le cas où un leader meurt zookeeper se chargeras de basculer sur le second master spark en étant à jour le second master selon l'état du premier master. Cette opération de basculement entre les deux master peut prendre 1 à 2 minutes (le temps de détecter que le master spart est meurt et de mettre à jour l'état du second). Au niveau des workers spark gère lui même l'aspect resilience. Car comme dit plus haut si un worker tombe l'opération qui était en Corus d'exécutions dessus seras lancé sur un nouveau worker par l'intermédiaire du master spark.
  