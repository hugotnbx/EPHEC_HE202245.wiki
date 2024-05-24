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