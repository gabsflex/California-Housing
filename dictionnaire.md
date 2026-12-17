# Dictionnaire de données — California Housing

[Retour au QUID](README.md)

Les bornes ci-dessous sont les minimums et maximums observés dans `train.csv`, arrondis si nécessaire. Elles ne constituent pas des limites de validité.

| Colonne | Rôle | Type observé | Définition et unité | Min. | Max. |
|---|---|---|---|---:|---:|
| `id` | Identifiant | Entier | Clé de la ligne pour la soumission, sans unité | 0 | 37 136 |
| `MedInc` | Explicative | Décimal | Revenu médian des ménages de la zone, sur l’échelle du jeu source | 0,4999 | 15,0001 |
| `HouseAge` | Explicative | Décimal à valeurs entières | Âge médian des logements, en années | 2 | 52 |
| `AveRooms` | Explicative | Décimal | Nombre moyen de pièces par ménage | 0,851 | 28,838 |
| `AveBedrms` | Explicative | Décimal | Nombre moyen de chambres par ménage | 0,5 | 5,873 |
| `Population` | Explicative | Décimal à valeurs entières | Nombre d’habitants de la zone | 3 | 35 682 |
| `AveOccup` | Explicative | Décimal | Nombre moyen de personnes par ménage | 0,95 | 502,991 |
| `Latitude` | Explicative | Décimal | Position nord-sud, en degrés | 32,55 | 41,95 |
| `Longitude` | Explicative | Décimal | Position est-ouest, en degrés, négative à l’ouest | −124,35 | −114,55 |
| `MedHouseVal` | Cible | Décimal | Valeur médiane des logements de la zone, en centaines de milliers de dollars sur l’échelle d’origine | 0,14999 | 5,00001 |

## Comment lire les fichiers

| Fichier | Lignes | Colonnes | Utilisation |
|---|---:|---:|---|
| `train.csv` | 37 137 | 10 | Apprentissage et validation locale |
| `test.csv` | 24 759 | 9 | Prédiction sans cible connue |
| `sample_submission.csv` | 24 759 | 2 | Modèle de fichier à rendre avec `id` et `MedHouseVal`. Les valeurs proposées sont des exemples. |

Dans les deux fichiers de données, les identifiants sont uniques et aucune cellule vide n’a été relevée. Les valeurs extrêmes méritent un examen avant toute correction. Par exemple, `AveRooms` atteint 56,269 dans le test, contre 28,838 dans l’entraînement.

Les définitions suivent la [documentation du jeu California Housing de scikit-learn](https://scikit-learn.org/1.3/datasets/real_world.html#california-housing-dataset). Les données Kaggle sont synthétiques. Une cible de 0,98 correspond à 98 000 $ sur l’échelle d’origine. La documentation citée ne précise pas le facteur de conversion de `MedInc`, donc nous conservons sa valeur brute.
