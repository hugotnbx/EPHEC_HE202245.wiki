# Définition

Haute disponibilité : Capacité d'un système à assurer un service de manière efficace
- en cas d'incident
- en cas d'augmentation de la charge (scalability)

# En cas d'incident
 
- RPO (**R**ecovery **P**oint **O**bjective) : durée maximum de données que l'organisation accepte de perdre lors d'une panne
- RTO (**R**ecovery **T**ime **O**bjective) : durée maximum admissible d'indisponibilité d'un système informatique
- BCP (**B**usiness **C**ontinuity **P**lan) : procédure permettant de garder une entreprise fonctionnelle même en cas d’incident
- DRP (**D**isaster **R**ecovery **P**lan) : plan destiné à rétablir la disponibilité de l'ensemble des services IT en cas d’incident

# Scalability 

- Vertical scaling : ajout de ressources au serveur (CPU, RAM, DISK, etc)
- Horizontal scaling : ajout de serveurs

# Principe clés d'une architecture d'Haute disponibilité

- Elimination des SPOF (Single Point of Failure)
  - Redondance (services)
  - Réplication (données)
- Equilibrage de charge et gestion du traffic
- Optimiser l’utilisation des ressources pour maximiser les performances et la disponibilité
- Automatiser le basculement et la récupération
- Surveiller et alerter proactivement
- Planifier et tester des scénarios de panne

# Gestion du basculement

## Actif - Actif 

Le Load Balancer redirige les requêtes une fois vers le serveur 1 et une fois vers le serveur 2 (chacun à son tour).

![Actif-Actif](https://github.com/hugotnbx/EPHEC_HE202245/assets/145661967/b9b879e5-7ba7-4e24-a8c4-e20a57358119)

## Actif - Passif 

Le serveur 1 reçoit toutes les requêtes. Si il plante, le serveur 2 prend le relais.

![Actif-Passif](https://github.com/hugotnbx/EPHEC_HE202245/assets/145661967/b21ea002-430f-464b-8a73-e9329db15e1c)

# Replication

Les clients web envoie des requêtes au Load Balancer qui les redirigent soit vers le serveur 1 soit vers le serveur 2 (chacun à son tour). Le serveur qui a reçu la requête lit dans la DB Slave ou écrit dans la DB Master en fonction de la requête envoyé par le client. Si il écrit dans la DB Master, les nouvelles données sont répliqués dans la DB Slave pour que celle-ci soit à jour.

![Replication](https://github.com/hugotnbx/EPHEC_HE202245/assets/145661967/5980f388-d4cb-4735-9dec-07f922b600ed)

# Cache 

Même principe qu'avant, mais si la requête envoyé par le client est une lecture, le serveur va d'abord voir dans la cache si l'information qu'il cherche s'y trouve. Si l'information ne se trouve pas dans la cache, il va la lire dans la DB Slave.

![Cache](https://github.com/hugotnbx/EPHEC_HE202245/assets/145661967/4d0b71f1-14ed-428c-8d82-2418d7c8244d)

# Haut débit 

- Objectif : performances
- Load balancer : répartition du trafic sur les serveurs pour répartir la charge
- Optimisation possible en fonction de leur état
- Cache : Accélération du traitement des requêtes

# Load Balancing 

## DNS Round Robin

![DNS Round Robin](https://github.com/hugotnbx/EPHEC_HE202245/assets/145661967/a2cdf987-582f-4295-a153-447d9ca66451)

### Avantages

- Simple à mettre en place
- Fonctionne avec des serveurs éloignés géographiquement et/ou chez des fournisseurs différents

### Inconvénients

- Intervention des caches DNS
- Ne s’adapte pas aux indisponibilités des serveurs
- Ne s’adapte pas à la charge des serveurs

## Load Balancer

Objectif : répartition du trafic sur les serveurs pour répartir la charge

### Algorithme d'IP Hashing

Objectif : répartir le trafic de manière équitable entre les serveurs, de sorte qu’un client donné reste toujours sur le même serveur

Avantage : permet de garantir la persistance des sessions

Implémentation : calcul d’un hash sur base de l’IP source

### Algorithmes pondérés 

Les algorithmes pondérés sont utilisés si les serveurs n'ont pas les mêmes capacités hardware. Via l'algorithme on enverra plus de requêtes au serveur qui peut soutenir plus de charges que les autres.

### Load Balancers connus

- HAProxy : HA et Load Balancing pour les applications TCP et HTTP
- nginx : Serveur web pouvant être utilisé comme Reverse Proxy, proxy mail, Load Balancer, cache HTTP, etc
- Traefik : Load Balancer et Reverse Proxy HTTP adapté aux micro services, avec auto-découverte des services 

### Redondance

Le Load Balancer ne doit pas constituer de SPOF (Single Point Of Failure)

![LB](https://github.com/hugotnbx/EPHEC_HE202245/assets/145661967/ef3092de-afb9-4b89-b591-6cc07869b609)

### Load Balancer VS API Gateway

![LB VS API](https://github.com/hugotnbx/EPHEC_HE202245/assets/145661967/e3d1d67a-b140-4610-a40d-3657f8046425)

# Caching

Objectif : stocker temporairement une donnée dans une mémoire intermédiaire plus rapide que la mémoire principale afin d’accélérer les accès ultérieurs à cette donnée.

Optimisation : utiliser la mémoire rapide pour les données à accès fréquent.

Hiérarchie des mémoires : les mémoires les plus rapides sont les plus chères par unité de mémoire.

## Différents types de caches

- Caches DNS au niveau de l'OS
- Caches Web au niveau des navigateurs

## Caches HTTP

Dans les architectures web, on trouve des caches dans : 
- le navigateur 
- le Proxy
- le Reverse Proxy
- le CDN
- la base de données

## Caching strategies

### Lecture Cache Aside

L'application lit les données dans la cache. Si elle ne les trouvent pas (cache miss), elle les lit dans la base de données. Après avoir lu dans la base de données, l'application met à jour la cache en y mettant les données dedans.

![Cache aside](https://github.com/hugotnbx/EPHEC_HE202245/assets/145661967/fd85a364-2113-4625-af99-635f3945a228)

### Lecture Read Through

L'application lit les données dans la cache. Si les données ne se trouvent pas dans la cache (cache miss), la cache les lit dans la base de données. En lisant dans la base de données, la cache se met à jour et peut à son tour renvoyer les données à l'application. 

![Read through](https://github.com/hugotnbx/EPHEC_HE202245/assets/145661967/d49a4a0d-91bc-4163-aa31-6b9d53aac60a)

### Ecriture Write Around

L'application écrit des données dans la base de données. La cache n'est mise à jour (par l'application après avoir lu dans la base de données) que lors de la prochaine lecture de ces données.

![Write around](https://github.com/hugotnbx/EPHEC_HE202245/assets/145661967/c12d2feb-d653-4828-a496-519246f3a874)

### Ecriture Write Through

Lorsque l'application veut écrire des données, elle les envoie à la cache qui se charge ensuite de les écrire dans la base de données.

![Write through](https://github.com/hugotnbx/EPHEC_HE202245/assets/145661967/12bdcb8c-4d77-4f97-9b78-381938ab2b79)

### Ecriture Write Back

Lorsque l'application veut écrire des données, elle les envoie à la cache qui se charge ensuite de les écrire dans la base de données de manière asynchrone (lorsque la charge le permet). Ce qui veut dire que les données de la cache ne sont pas toujours à jour.

![Write back](https://github.com/hugotnbx/EPHEC_HE202245/assets/145661967/1f934382-04be-4cd1-8808-ad753af5472c)

## Cache Pre-fetching

Récupération des données avant qu’elles ne soient demandées pour améliorer les performances.

## Gestion de la mise en cache 

- En HTTP, la durée de mise mise en cache peut être controlée par :
  - le champ "Expires"
  - le champ "Cache-Control: max-age=<value>"
- Durée de mise en cache :
  - courte : données dynamiques
  - longue : données statiques

## Eviction de cache

La capacité mémoire d’une cache étant limitée, il faut parfois supprimer des données de la cache avant leur expiration.
- LRU : Least Recently Used
- LFU : Least Frequently Used
- Shortest TTL
- Random

# CDN (Content Delivery Network)

Ensemble de proxy caches appartenant à un fournisseur qui sont éparpillés géographiquement et dont les données peuvent être synchronisées depuis un serveur principal.

Objectif : permettent aux clients de récupérer les données auprès de serveurs caches qui leur sont proches et donc d'améliorer les performances.