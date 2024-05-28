# Dépendance fonctionnelle

## Principe

La dépendance fonctionnelle en base de données décrit une relation entre deux ensembles d'attributs. Un attribut A est dit dépendant fonctionnellement d'un attribut B si, pour chaque valeur de B, il existe au plus une valeur de A. Cette relation est notée B → A.

Le déterminant de la dépendance fonctionnelle doit être un identifiant. Dans le cas ou il ne l'est pas, la dépendance fonctionnelle est dite anormale et elle provoque donc de la redondance interne.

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

# Notion d'index

Un index est une structure de données qui améliore la vitesse des opérations de recherche sur une table. Un index peut être créé sur une ou plusieurs colonnes d’une table et permet d’accéder plus rapidement aux lignes de la table sans avoir à parcourir toute la table. Cela marche un peu comme l'index d'un livre qui permet de trouver rapidement les pages où certains termes apparaissent.

Un index est souvent définit sur les colonnes qui constituent un identifiant, une clé étrangère ou une condition de sélection souvent utilisée.

# Notion d'espace de stockage

## Principe

Un espace de stockage est une allocation spécifique de l'espace disque où les données d'une table sont physiquement stockées. Il s'agit d'un fichier qui réside sur un disque ou plusieurs disques et qui contient les lignes des tables de la base de données.

Un espace de stockage est caractérisé par:
* son adresse
* son volume initial
* la manière dont sa taille s'ajuste en fonction du besoin
* les tables pour lesquelles il accueille des lignes
* la technique de rangement des lignes

## Avantages d'utilisation

* Permet de mieux gérer et optimiser l'utilisation de l'espace disque
* Permet de s'adapter facilement aux changements de besoin de stockage
* Améliore la gestion des accès en isolant les données des différentes tables
* Améliore les performances en réduisant les temps d'accès aux données

# FULL OUTER JOIN vs UNION

Table T1:

| NOM |
|-----|
| GILLET |
| AVRON |
| MERCIER |
| PONCELET |
| NEUMAN |

Table T2:

| NOM |
|-----|
| MONTI |
| NEUMAN |
| JACOB |
| MERCIER |
| AVRON |

## FULL OUTER JOIN

Le FULL OUTER JOIN inclut toutes les lignes de chaque table, avec des valeurs NULL pour les colonnes de l'une ou l'autre table lorsqu'il n'y a pas de correspondance.

Requête: 

```
SELECT T1.NOM AS NOM_T1, T2.NOM AS NOM_T2
FROM T1
FULL OUTER JOIN T2 ON T1.NOM = T2.NOM
```

Résultat:

| NOM_T1 | NOM_T2 |
|--------|--------|
| GILLET | NULL |
| AVRON | AVRON |
| MERCIER | MERCIER |
| PONCELET | NULL |
| NEUMAN | NEUMAN |
| NULL | MONTI |
| NULL | JACOB | 

## UNION 

L'UNION combine les résultats des deux tables en supprimant les doublons.
L'UNION ALL combine les résultats des deux tables en gardant les doublons.

Requête:

```
SELECT NOM FROM T1
UNION
SELECT NOM FROM T2
```

Résultat:

| NOM |
|-----|
| GILLET |
| AVRON |
| MERCIER |
| PONCELET |
| NEUMAN |
| MONTI |
| JACOB |

# Structure cyclique

Code DDL de la structure:

```
CREATE TABLE EMPLOYE (
    EMPLOYEID INT NOT NULL,
    NOM VARCHAR(100) NOT NULL,
    SUPERVISORID INT,
    PRIMARY KEY (EMPLOYEID),
    FOREIGN KEY (SUPERVISORID) REFERENCES EMPLOYE(EMPLOYEID)
);
```

## Structure cyclique indirecte 

Les structures cycliques indirectes dans les bases de données impliquent des relations entre les entités qui forment des cycles à travers plusieurs niveaux de connexions intermédiaires.

![Capture d'écran 2024-05-28 170441](https://github.com/hugotnbx/EPHEC_HE202245/assets/145661967/8811cf5e-b75b-4d16-95a0-8e8998592420)

Code DDL de la structure:

```
CREATE TABLE PRODUIT (
    NUMPROD INT NOT NULL,
    LIBELLE VARCHAR(255) NOT NULL,
    PRIMARY KEY (NUMPROD)
);

CREATE TABLE COMPOSITION (
    NUMCOMPOSITE INT NOT NULL,
    NUMCOMPOSANT INT NOT NULL,
    QTTCOMPOSANT INT NOT NULL,
    PRIMARY KEY (NUMCOMPOSITE, NUMCOMPOSANT),
    FOREIGN KEY (NUMCOMPOSITE) REFERENCES PRODUIT(NUMPROD),
    FOREIGN KEY (NUMCOMPOSANT) REFERENCES PRODUIT(NUMPROD)
);
```