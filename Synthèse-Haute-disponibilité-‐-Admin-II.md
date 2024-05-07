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