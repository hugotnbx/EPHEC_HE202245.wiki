# Dépendance fonctionnelle

## Principe

La dépendance fonctionnelle en base de données décrit une relation entre deux ensembles d'attributs. Un attribut A est dit dépendant fonctionnellement d'un attribut B si, pour chaque valeur de B, il existe au plus une valeur de A. Cette relation est notée B → A.

## Exemple

Considérons une table de livres avec les colonnes suivantes : ISBN, TITRE, et AUTEUR. Chaque ISBN est unique et identifie donc un livre de manière unique. L'ISBN détermine à la fois le TITRE et l'AUTEUR. En termes de dépendance fonctionnelle, on écrit :

ISBN → TITRE, AUTEUR

Pour chaque valeur de ISBN, il y a une seule combinaison de TITRE et AUTEUR. Par exemple :

| ISBN | TITRE | AUTEUR |
|-----------|-----------|-----------|
| 978-3-16-148410-0 | "Concepts des Bases de Données" | "Jean Dupont" |
| 978-1-4028-9462-6 | "Introduction aux BD" | "Marie Curie" |

## Conséquences

* Permet de réduire les redondances
* Assurer l'intégrité des données
* Faciliter la maintenance des données

# Contrainte d'intégrité référentielle 

Une clé étrangère définit une contrainte d'intégrité référentielle. 

Une clé étrangère référence en principe l'identifiant primaire de la table cible. Elle peut référencer un identifiant secondaire mais ce n'est pas recommandé.

Une clé étrangère et l'identifiant qu'elle référence ont la même composition : 
* même nombre de colonnes
* colonnes de mêmes types