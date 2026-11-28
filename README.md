![Analyse de la Production Agricole — ICRISAT (Groupe 21)](assets/banner_agri_icrisat.png)

# Analyse de la Production Agricole — Dataset ICRISAT (Groupe 21)

Projet de **Data Analytics** réalisé sous **Python** portant sur l'exploration, le nettoyage, l'analyse statistique et la visualisation des données agricoles au niveau district issues du jeu de données **ICRISAT** (*surfaces cultivées, rendements, régions dominantes et dynamique temporelle*).

---

## Vue d'Ensemble du Projet

| Axe d'Analyse | Périmètre & Apport |
| :--- | :--- |
| **Source de données** | `ICRISAT-District Level Data.csv` (données agricoles par district et par année) |
| **Dimensions étudiées** | Surfaces cultivées, rendements / productions, cultures majeures et disparités régionales |
| **Outils & Livrables** | Notebook `Agriculture_Projet.ipynb`, rapport `Agriculture_Projet.pdf`, `Compte-rendu.pdf` et `README.md` |

---

## Pipeline de Traitement des Données

Le traitement suit un flux structuré en quatre étapes depuis le fichier source jusqu'aux visualisations et livrables finaux :

![Pipeline de Traitement des Données](assets/pipeline_agri_flow.png)

1. **Chargement & Inspection (`Pandas` / `NumPy`)** : import de `ICRISAT-District Level Data.csv`, contrôle des colonnes, des régions/districts, des années et des types de variables.
2. **Nettoyage & Préparation** : traitement des valeurs manquantes ou aberrantes, uniformisation des formats numériques et vérification de la cohérence des libellés.
3. **Agrégation & Calculs d'Indicateurs** : regroupements par État, district et culture, calcul des ratios (rendements / surfaces) et suivi des évolutions.
4. **Restitution & Livrables** : génération des graphiques, de la carte indicative, du notebook `Agriculture_Projet.ipynb`, du rapport `Agriculture_Projet.pdf` et du compte rendu `Compte-rendu.pdf`.

---

## Principaux Résultats directement sur GitHub

### 1. Disparités Régionales : Surfaces Cultivées & Pôles Agricoles
Les données mettront en évidence des écarts marqués entre les grands bassins agricoles (notamment dans le nord, le centre et l'ouest de l'Inde) et les autres régions selon les cultures et l'étendue des surfaces exploitées :

![Principaux États Agricoles selon les Surfaces Cultivées](assets/regions_surfaces_agricoles.png)

### 2. Répartition Spatiale Indicative sur le Territoire Indien
La carte ci-dessous offre une lecture géographique indicative des principaux bassins agricoles couverts par le jeu de données ICRISAT :

![Répartition Spatiale Indicative des Bassins Agricoles en Inde](assets/carte_production_inde.png)

### 3. Comparaison des Cultures & Rendements
L'analyse croisée des filières permet de comparer l'intensité et le rendement des principales cultures (céréales, cultures de rente, oléagineux et millets) :

![Comparaison des Cultures Majeures — Rendements & Intensité](assets/rendements_cultures_icrisat.png)

---

## Structure du Dépôt

* `Agriculture_Projet.ipynb` : notebook Jupyter complet de nettoyage, d'analyse et de visualisation.
* `ICRISAT-District Level Data.csv` : jeu de données source au niveau district.
* `Agriculture_Projet.pdf` : rapport détaillé de l'analyse agricole.
* `Compte-rendu.pdf` : synthèse / compte rendu du projet (Groupe 21).
* `assets/` : bannière, schéma du pipeline, graphiques et carte intégrés dans ce `README.md`.

---

## Auteur & Groupe
**Marwa Bellouchi — Groupe 21** — Projet Data Analytics (Python / GitHub)
