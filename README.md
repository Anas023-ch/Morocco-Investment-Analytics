# Investissement et emploi au Maroc

Comment les investissements, les créations d’emplois et le nombre de projets évoluent-ils dans les 12 régions du Maroc et dans 7 secteurs d’activité ? Ce projet combine une exploration interactive et une comparaison de trois modèles de régression.

**Les données sont entièrement synthétiques.** Les montants et les emplois simulés servent à tester la méthode. Ils ne mesurent pas l’activité économique réelle.

[Notebook Python](notebooks/01_projet_investissement.ipynb) · [Indicateurs annuels](data/cleaned/kpi_investissement.csv) · [Données pour Power BI](data/cleaned/powerbi_dataset.csv)

## Du fichier brut au tableau de bord

Le [jeu initial](data/raw/investissement_maroc_dataset_synthetique.csv) compte 924 lignes couvrant 12 régions et 7 secteurs de 2015 à 2025. Les 84 lignes de 2015 n’ont pas de valeur pour l’année précédente. Après harmonisation des libellés et retrait des lignes incomplètes, l’analyse porte sur **840 observations de 2016 à 2025**.

Dans le jeu simulé, le nombre de projets passe de 713 en 2019 à 612 en 2020 puis à 727 en 2021. Dans la dernière cellule du notebook, sélectionnez une région et un secteur pour comparer les trois indicateurs année par année.

## Comparaison des modèles

La variable cible est le montant investi en millions de dirhams (MDH). Les entrées sont l’année, la région, le secteur, le nombre de projets et les emplois créés. Les deux variables catégorielles sont encodées dans un pipeline scikit-learn.

| Modèle | R² | Erreur absolue moyenne (MDH) |
| --- | ---: | ---: |
| **Gradient Boosting** | **0,9916** | **32,31** |
| Régression linéaire | 0,9908 | 34,02 |
| Random Forest | 0,9872 | 37,84 |

Ces [résultats fournis](data/cleaned/comparaison_modeles.csv) utilisent 672 lignes pour l’apprentissage et 168 pour le test, avec une séparation aléatoire et une graine de 42. Le Gradient Boosting réduit l’erreur moyenne de 1,71 MDH par rapport à la régression linéaire. Une nouvelle exécution peut donner de légers écarts selon les versions des bibliothèques.

### Interpréter les scénarios

Les [scénarios d’origine](data/predictions/predictions_future.csv) utilisent Random Forest. Le notebook exporte aussi les [scénarios Gradient Boosting](data/predictions/scenarios_gradient_boosting.csv) séparément. Les valeurs de 2026 et 2027 dépendent des hypothèses sur les projets et l’emploi. Une validation chronologique serait nécessaire pour mesurer la performance sur des années futures.

## Reproduire l’analyse

Depuis la racine du projet, avec Python 3.12 dans un environnement virtuel actif, lancer les commandes suivantes.

```bash
python -m pip install -r requirements.txt jupyterlab ipywidgets
python -m jupyterlab notebooks/01_projet_investissement.ipynb
```

Exécuter les cellules dans l’ordre depuis le dossier `notebooks/`. Travailler sur une copie, car le notebook réécrit les exports locaux. Il calcule la croissance par couple région–secteur et recrée les modèles dans `models/`. Le dépôt exclut l’environnement virtuel et les modèles binaires.

## Power BI

Le fichier [layout.json](powerbi/layout.json) décrit les six pages du rapport, de la vue d’ensemble aux scénarios. Il documente les visuels et leurs champs. Il ne contient pas de modèle de données et ne s’ouvre pas directement dans Power BI Desktop.

Pour construire une vue de synthèse, importer `powerbi_dataset.csv` avec le séparateur virgule et le point décimal. Placer `annee` en abscisse et agréger par somme les montants, les emplois et les projets dans trois graphiques distincts. Ajouter deux segments sur `region` et `secteur`. Comparer les totaux sans filtre au fichier `kpi_investissement.csv`.
