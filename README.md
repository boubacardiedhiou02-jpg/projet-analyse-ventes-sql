# 📊 Projet Data Analyst — Analyse des ventes avec SQL

## 1. Présentation du projet

Ce projet consiste à analyser les données commerciales d'une entreprise à l'aide de SQL et de Python.

L'objectif est d'exploiter une base de données SQLite afin d'obtenir des indicateurs commerciaux et d'aider à la prise de décision.

Ce projet s'inscrit dans mon parcours de formation Data Analyst.

## 2. Objectifs du projet

- Analyser le chiffre d'affaires par produit.
- Identifier les catégories les plus performantes.
- Étudier les performances commerciales par client.
- Analyser l'évolution mensuelle du chiffre d'affaires.
- Identifier les produits les plus vendus.
- Calculer le panier moyen.
- Identifier les clients fidèles.
- Classer les produits selon leur chiffre d'affaires.

## 3. Outils et technologies

- Python
- SQL
- SQLite
- Pandas
- Jupyter Notebook
- Visual Studio Code
- Git et GitHub

## 4. Structure de la base de données

La base de données contient quatre tables :

| Table | Description |
|---|---|
| clients | Informations sur les clients |
| produits | Informations sur les produits |
| commandes | Informations sur les commandes |
| lignes_commande | Détails des produits commandés |

## 5. Compétences SQL utilisées

- SELECT, WHERE et ORDER BY
- JOIN et relations entre tables
- GROUP BY et agrégations
- SUM() et COUNT()
- HAVING
- Sous-requêtes SQL
- COUNT(DISTINCT)
- Fonctions de fenêtrage : RANK()
- Création de vues : CREATE VIEW
- Fonctions de dates : STRFTIME()

## 6. Principaux résultats obtenus

### Chiffre d'affaires par produit

| Produit | Chiffre d'affaires |
|---|---:|
| Laptop | 2 400 € |
| Écran | 1 000 € |
| Souris | 240 € |
| **Total** | **3 640 €** |

### Chiffre d'affaires par catégorie

| Catégorie | Chiffre d'affaires |
|---|---:|
| Informatique | 3 400 € |
| Accessoires | 240 € |

### Indicateurs commerciaux

- Chiffre d'affaires total : 3 640 €
- Panier moyen : 455 €
- Produit le plus rentable : Laptop
- Produit le plus vendu : Souris (12 unités)
- Meilleur client en chiffre d'affaires : Alice (1 700 €)
- Meilleur mois : février 2026 (1 400 €)

## 7. Organisation du projet

- `06_sql_avance.ipynb` : notebook contenant les analyses SQL.
- `clients.csv` : données clients.
- `produits.csv` : données produits.
- `commandes.csv` : données commandes.
- `lignes_commande.csv` : détails des commandes.
- `ventes.db` : base de données SQLite locale (non publiée).

## 8. Conclusion

Ce projet m'a permis de développer mes compétences en SQL et en analyse de données.

J'ai appris à interroger plusieurs tables, calculer des indicateurs commerciaux, analyser les performances des produits et des clients et créer des vues SQL réutilisables.
