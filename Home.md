# KUBERNETES

SOMMAIRE
I - PRÉSENTATION
  * Notion de conteneurs
  * Principe
  * Kubernete
* Composants de Kubernetes
II - AVANTAGES
III - INCONVENIENTS

I - PRÉSENTATION
Kubernetes est un orchestrateur pour la gestion des conteneurs. Communément appelé « K8s » c’est un système open source permettant d'automatiser le déploiement, la montée en charge et la gestion des applications conteneurisées, conçu à l'origine par Google et offert à la Cloud Native Computing Foundation. Il vise à fournir une « plate-forme permettant d'automatiser le déploiement, la montée en charge et la mise en œuvre de conteneurs d'applications sur des clusters de serveurs ». 

1. Notion de Conteneurs
La virtualisation par conteneur est une méthode de cloisonnement au niveau du système d’exploitation et basé sur la technologie de virtualisation Linux LXC (Linux container).

   a.Principe
Un conteneur est une enveloppe permettant de packager une application avec juste ce dont elle a besoin pour fonctionner. Faire tourner des environnements isolés les uns des autres dans des conteneurs tout en se partageant le même noyau (Le kernel).

D:\My DOCUMENTS\TAF DE RECHERCHE - DEV WEB AVANCE

Le conteneur virtualise seulement l’environnement d’exécution (comme le processeur, la mémoire vive ou le système de fichiers) et ne virtualise pas toute la machine notamment un nouvel OS comme pour une machine virtuelle. Il est plus léger comme la machine virtuelle ce qui permet de créer beaucoup plus de conteneurs que de machines virtuelles sur un serveur.

2. Kubernetes
Kubernetes apporte l’orchestration et la gestion de conteneurs sur des clusters de serveurs. Il prend en charge plusieurs kernel et de pouvoir gérer les conteneurs sur les serveurs hôtes qu’ils soient physiques ou virtuelles ou alors situés dans des clubs publiques, privés ou hybrides.

Fonctionnalités de l’orchestration : 
     * Créer des services applicatifs sur plusieurs conteneurs.
     * Planifier leurs exécutions.
     * Garantir leur intégrité.
     * Assurer le monitoring.

Avec Kubernetes, le développeur ne s’occupe plus de la gestion des machines virtuelles. Il a directement à sa disposition son environnement d’exécution qui est le conteneur pour pouvoir y déployer son code. Kubernetes va donc s’occuper des couches infrastructures sous-jacentes ; le développeur n’a donc plus besoin de savoir où sont les applications, l’infrastructure sous-jacente étant géré par Kubernetes.
  
  a.Composants de Kubernetes
****Master : Le système qui commande et contrôle toutes les autres machines du cluster. Un cluster Kubernetes hautement disponible réplique les fonctions du master sur les différentes machines, mais seul un master à la fois exécute le controller-manager et le scheduler.

****Noeuds : Il peut s’agir de machines physiques ou virtuelles. Les noeuds quant à eux exécutent des pods.

****Pods : les objets Kubernetes les plus basiques pouvant être créés ou gérés. Chaque pod représente une seule instance d’une application ou d’un processus en cours d’exécution sur Kubernetes, et se constitue d’un ou plusieurs containers. Tous les containers sont lancés et répliqués en groupe dans le pod. Ainsi, l’utilisateur peut se concentrer sur l’application plutôt que sur les containers.

****Le Controller : Il peut s’agir de machines physiques ou virtuelles. Les nœuds quant à eux exécutent des pods : les objets Kubernetes les plus basiques pouvant être créés ou gérés. Chaque pod représente une seule instance d’une application ou d’un processus en cours d’exécution sur Kubernetes, et se constitue d’un ou plusieurs containers. Tous les containers sont lancés et répliqués en groupe dans le pod. Ainsi, l’utilisateur peut se concentrer sur l’application plutôt que sur les containers.

****Le Scheduler : répartit les workloads entre les nœuds pour assurer l’équilibre entre les ressources, et garantir que les déploiements correspondent aux besoins des applications. 

****Le controller manager quant à lui assure que l’état du système (applications, workloads…) correspond à l’état désiré défini dans les paramètres de configuration Etcd.

II - PRÉSENTATION

* Création et déploiement d'applications agiles : facilité et efficacité accrues de la création d'images de conteneur par rapport à l'utilisation d'images de machines virtuelles.

* Développement, intégration et déploiement continus: permet la création et le déploiement fiables et fréquents d'images de conteneur avec des restaurations rapides et faciles (en raison de l'immuabilité de l'image).

* Séparation des préoccupations des développeurs et des opérateurs: créez des images de conteneur d’applications au moment de la création / publication plutôt qu’au moment du déploiement, dissociant ainsi les applications de l’infrastructure.

* Observabilité Non seulement les surfaces et les informations au niveau du système d'exploitation, mais aussi la santé des applications et d'autres signaux.

* Utilisation des ressources: efficacité et densité élevées.

* Isolation des ressources: performances applicatives prévisibles.

* Micro-services faiblement couplés, distribués, élastiques et libérés: les applications sont divisées en éléments plus petits, indépendants et peuvent être déployées et gérées de manière dynamique - pas une pile monolithique épaisse s'exécutant sur une seule grosse machine à usage unique.

III - INCONVÉNIENTS

* Incompatibilité avec certaines tâches
Les conteneurs sont la solution idéale pour le développement d'applications de type micro service. Cette approche permet de configurer des applications plus complexes à partir de composants élémentaires, chacun de ces composants étant déployé dans un conteneur et les conteneurs constitutifs étant reliés entre eux pour former l'application complète. Pour faire évoluer les fonctionnalités de l'application, il suffit alors de déployer de nouveaux conteneurs renfermant les composants appropriés au lieu de créer entièrement de nouvelles itérations de l'application. Cependant, certaines applications ne peuvent fonctionner que de façon monolithique. Ainsi conçues, elles sont difficilement compatibles avec des avantages tels que l'évolutivité ou le déploiement rapide. Dans ces cas-là, les conteneurs ne font que rigidifier encore la charge de travail.

* Problème des dépendances
Les machines virtuelles classiques sont extrêmement autonomes, chacune comprenant un système d'exploitation (OS) unique, des pilotes et des composants d'application. Elles peuvent également migrer vers n'importe quel autre système du moment qu'un hyperviseur approprié est disponible.De leur côté, les conteneurs s'exécutent sur un OS et partagent la majeure partie du noyau sous-jacent ainsi qu'un grand nombre de fichiers binaires et de bibliothèques. D'après Bittman, les dépendances imposées aux conteneurs peuvent limiter la portabilité entre serveurs. Par exemple, les conteneurs Linux sous Docker ne peuvent pas être exécutés sur les versions actuelles de Windows Server.

* Faiblesse relative de l'isolement
Les machines virtuelles reposant sur un hyperviseur offrent un degré élevé d'isolement les unes des autres, car les ressources matérielles du système sont toutes virtualisées et présentées aux VM par le biais de l'hyperviseur. Autrement dit, une bogue, un virus ou une intrusion peut porter atteinte à une VM sans se propager aux autres
