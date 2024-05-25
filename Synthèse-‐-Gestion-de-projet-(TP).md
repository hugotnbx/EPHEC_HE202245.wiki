# Bonnes pratiques pour l'utilisation de git dans une équipe

* Avoir une convention de nommage pour les branches

* Faire des commits petits et fréquents

* Ecrire des messages de commit qui sont clairs et significatifs

* Utiliser des pull requests (permet de discuter des modifications avant de les fusionner)

* Mettre en place de l'automatisation et de l'intégration continue (pour automatiser les tâches répétitives comme les tests et les déploiements)

# Bonnes pratiques pour écrire un commit git

* Limiter la longueur de la ligne de titre

* Utiliser une description détaillée 

* Chaque commit doit traiter d'un seul sujet ou changement

* Eviter les commits de merge sans description

# Bonnes pratiques pour faire une review

* Bien comprendre le contexte en lisant la description de la pull request

* Vérifier que le code est propre et clair et qu'il ajoute la fonctionnalité ou corrige le bug prévu

* Vérifier si les modifications introduisent des problèmes de performance et/ou de sécurité

* Vérifier que des tests ont été écrits pour la fonctionnalité et qu'ils passent avec succès

* Proposer des commentaires constructifs

# Bonnes pratiques pour se faire review

* Préparer une pull request avec une description claire et détaillée

* Respecter les conventions de codage standard de l'équipe

* Etre ouvert aux commentaires de retour

# Choisir un workflow git

## Workflow centralisé

### Utilisation

Tous les développeurs travaillent directement sur une seule branche : main/master. 

Les développeurs commits directement leurs changements sur cette branche.

### Avantages

* Idéal pour les petites équipes

* Simple car pas beaucoup de gestion de branche

### Inconvénients

* Pas adapté pour les grandes équipes ou les projets plus complexe

## Workflow de branche par fonctionnalité

### Utilisation

Chaque nouvelle fonctionnalité est développée dans une nouvelle branche issue de main/master

Les modifications sont intégrées dans la branche principale via des pull requests et/ou des review de code

### Avantages

* Adapté aux équipes plus grandes où plusieurs fonctionnalités sont développés simultanément

* Facilite les review de code et les tests avant l'intégration dans la branche principale

### Inconvénients

* Gestion de branches un peu plus complexe

## Workflow Gitflow

### Utilisation

Dispose de 2 branches principales: 
* main pour la version stable du projet
* develop pour l'intégration de nouvelles fonctionnalités 

Dispose d'autres branches pour les fonctionnalités (une branche par fonctionnalité)

### Avantages

* Idéal pour les projets complexes avec des cycles de développement définis

* Dispose d'un processus structuré pour le développement et le déploiement

### Inconvénients

* Complexité dans la gestion des branches

* Pas adapté au déploiement continu

* Pas adapté pour les plus petites équipes

## Workflow de duplication (fork)

### Utilisation

Les contributeurs forkent le dépôt principal et travaillent sur leurs forks. Ils soumettent des pull requests pour intégrer leurs modifications

### Avantages

* Permet d'éviter les conflits direct comme chacun travaille sur son dépôt 

* Idéal pour les projets open source où de nombreux contributeurs externes participent

* Facilite la gestion des contributions de multiples développeurs sans donner un accès direct au dépôt principal

### Inconvénients

* Plus complexe pour la synchronisation

* Complexité dans la gestion des contributions du au grand nombre de contributeurs externes

# Stratégies de déploiement

Les 5 stratégies de déploiement les plus utilisés sont: 
* Big Bang Deployment
* Rolling Deployment
* Blue-Green Deployment
* Canary Deployment
* Feature Toggle/Flag

## Blue-Green Deployment

### Utilisation 

1) Deux environnements identiques appelés Blue et Green

2) L'un des environnements est actif (Blue) et gère le trafic utilisateur, tandis que l'autre est inactif (Green) et peut être utilisé pour déployer et tester une nouvelle version de l'application

3) Lorsqu'une nouvelle version de l'application est prête à être déployée, elle est déployée sur l'environnement Green sans interrompre le trafic utilisateur

4) Des tests approfondis peuvent être effectués pour s'assurer que la version déployée sur l'environnement Green fonctionne correctement et qu'elle répond aux exigences de qualité

5) Une fois que la nouvelle version a été testée et validée, le trafic utilisateur est basculé de l'environnement Blue vers l'environnement Green, ce qui rend la nouvelle version active pour les utilisateurs

### Avantages

* Aucun temps d'arrêt pour les utilisateurs pendant le déploiement de la nouvelle version

* Facilité de revenir à l'environnement précédent en cas de problème avec la nouvelle version déployée

### Inconvénients 

* Nécessité d'avoir une automatisation efficace des processus de déploiement, de tests et de basculement de trafic

* Mise en place possiblement complexe dans certains cas

* Coût supplémentaires en terme d'infrastructures et de ressources

## Feature Toggle/Flag

### Utilisation

* Des bascules de fonctionnalités sont intégrées dans le code pour encadrer les fonctionnalités spécifiques ou les portions de code que l'on souhaite contrôler

* Les bascules sont configurées pour être activées ou désactivées à la volée, souvent à l'aide de configurations externes ou de paramètres de déploiement

* Les bascules peuvent être utilisées pour contrôler qui peut accéder à une fonctionnalité, quand la fonctionnalité est activée ou désactivée, ou même pour tester des fonctionnalités dans un environnement de production restreint

* Permet d'effectuer un déploiement progressif en activant progressivement une fonctionnalité pour un pourcentage croissant d'utilisateurs, ce qui permet de surveiller les performances

### Avantages

* Facilite le déploiement continu en permettant de déployer du code partiellement achevé ou expérimental sans impacter les utilisateurs finaux

* Permet aux équipes de développement de facilement gérer le déploiement et l'activation des fonctionnalités

* L'activation progressive des nouvelles fonctionnalités permet de détecter rapidement les problèmes

* Facilite l'expérimentation en permettant au équipes de développement de tester leurs fonctionnalités auprès de quelques utilisateurs

### Inconvénients

* Ajout de complexité supplémentaire dans le code

* Difficulté de gestion des bascules de fonctionnalités au plus le nombre de fonctionnalités et de bascules augmentent

# Merge VS Rebase

## Merge 

* Préserve l'historique de développement original

* Créé des commits de fusions supplémentaires 

* Plus adapté pour les branches partagées

## Rebase

* Réécrit l'historique de développement en plaçant les commits de la branche rebasée sur le dessus de la branche de destination

* Permet d'avoir un historique de commits propre et linéaire

* Plus adapté pour les branches locales 

# Pull request

* A utiliser lorsqu'un développeur travaille sur une fonctionnalité ou un correctif de bug

* Permet à d'autres membres de l'équipe de review le code avant qu'il ne soit fusionné dans la branche principale

* Permet d'identifier et de corriger les erreurs, ainsi que d'améliorer la qualité globale du code

* Améliore l'historique d'évolutions du projet