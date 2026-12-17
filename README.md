# California Housing · Projet Kaggle

[Compétition Kaggle S3E1](https://www.kaggle.com/competitions/playground-series-s3e1/overview) · [Dictionnaire des données](dictionnaire.md)

**C1 à C4 réalisés.** La forêt aléatoire obtient une RMSE locale de **0,693270**. Kaggle a évalué le CSV final après la clôture.

## Q — Que veut-on prédire et pour quel usage ?

**Les caractéristiques d’une zone permettent-elles d’estimer la valeur médiane de ses logements plus précisément qu’une moyenne commune à toutes les zones ?**

Une équipe d’études territoriales pourrait utiliser cette estimation pour compléter une carte dès que les caractéristiques de la zone sont disponibles. Il s’agit d’une régression supervisée qui produit une valeur numérique (`MedHouseVal`) par zone. Elle ne permet ni d’évaluer une maison particulière ni de prévoir les prix futurs.

## U — Quelles données et quelle validation ?

Chaque ligne décrit une zone synthétique inspirée des groupes d’îlots du [recensement américain de 1990](https://scikit-learn.org/1.3/datasets/real_world.html#california-housing-dataset). Les huit variables disponibles à la prédiction décrivent le revenu, les logements, la population et la localisation. L’identifiant `id` sert uniquement à rattacher chaque prédiction à sa ligne.

| Fichier | Lignes | Rôle |
|---|---:|---|
| `train.csv` | 37 137 | Apprentissage et validation avec cible connue |
| `test.csv` | 24 759 | Prédiction avec cible masquée |
| `sample_submission.csv` | 24 759 | Format attendu, colonnes `id` et `MedHouseVal` dans l’ordre du test |

Nous proposons une **séparation aléatoire fixe de 80 % / 20 %** de `train.csv` (graine 42), soit 29 709 lignes d’apprentissage et 7 428 de validation. Les transformations seront ajustées uniquement sur l’apprentissage.

**Pourquoi ce choix ?** Nous visons de nouvelles observations issues de la même distribution. Aucune date ne permet une séparation chronologique et 79,7 % des lignes du test partagent leurs coordonnées avec au moins une ligne de `train.csv`. Le score global pourrait donc surestimer la performance sur des territoires inédits. Nous examinerons aussi les erreurs selon que les coordonnées sont déjà présentes ou non dans la partie apprentissage.

## I — Comment mesurer le progrès ?

Nous proposons de **minimiser la RMSE** (*Root Mean Squared Error* racine carrée de l'erreur quadratique moyenne) sur les mêmes lignes de validation pour tous les candidats.

$$
\mathrm{RMSE} = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2}
$$

La RMSE pénalise davantage les grandes erreurs. À titre d’exemple, une RMSE de 0,50 correspond à 50 000 $ sur l’échelle du jeu d’origine.

**Pourquoi la moyenne si la cible est une médiane ?** La médiane décrit les logements d’une zone. Notre référence prédit la moyenne de ces médianes sur les zones d’apprentissage. C’est la prédiction constante qui minimise l’erreur quadratique sur cet échantillon.

## D — Comment choisir le modèle ?

Le budget est fixé à **trois essais**, avec un seul entraînement par candidat pour la comparaison locale.

| Candidat | Question expérimentale |
|---|---|
| Moyenne · `DummyRegressor` | Quelle erreur obtient-on sans utiliser les caractéristiques des zones ? |
| Régression Ridge · `alpha=10` | Une combinaison linéaire des huit variables améliore-t-elle la référence ? |
| Forêt aléatoire · 80 arbres, profondeur maximale 6, 3 observations minimum par feuille | Les interactions entre variables, par exemple revenu et localisation, apportent-elles un gain supplémentaire ? |

Nous retiendrons la **RMSE locale la plus faible** avant arrondi. À égalité, nous privilégierons le modèle le plus simple. Si aucun candidat ne bat la moyenne, nous la conserverons.

Pour chaque essai, nous noterons les paramètres, la durée, la RMSE et le gain relatif à la référence. Un faible écart sur une seule séparation restera à interpréter avec prudence. Après sélection, nous réentraînerons le modèle retenu sur tout `train.csv`. Le score Kaggle servira de contrôle externe.

## C2 — Première référence

Le [notebook de l’atelier](notebooks/AML_06_atelier.ipynb) a appris une moyenne de **2,077812** sur les 29 709 lignes d’apprentissage. Sur les 7 428 lignes de validation, la RMSE atteint **1,166009** en 0,034 s pour l’ajustement et la prédiction.

| Coordonnées en validation | Lignes | RMSE |
|---|---:|---:|
| Déjà présentes dans l’apprentissage | 5 692 | 1,147896 |
| Inédites | 1 736 | 1,223518 |

La référence prédit la même valeur partout. Cet écart décrit donc les deux groupes et ne démontre pas un effet de la localisation.

Après réentraînement sur toutes les lignes étiquetées, la moyenne passe à **2,079751**. Le CSV contient 24 759 prédictions identiques aux valeurs d’exemple de Kaggle à la précision numérique près. Colonnes, ordre des identifiants et valeurs ont été vérifiés après relecture. Le CSV de référence a été contrôlé localement. Le dépôt Kaggle porte sur le CSV final de la forêt.

Pour reproduire C2, placer les trois CSV dans `data/playground-series-s3e1/` et exécuter le notebook dans l’ordre avec Python, pandas, NumPy, scikit-learn, Matplotlib et IPython. Le dossier `runs/C2/` contient le [journal](runs/C2/reference.json), les [scores](runs/C2/experiences.csv), les indices et `submission_reference.csv`. Les données, les indices et le CSV de soumission restent locaux.

## C3 — Comparaison sur la validation locale

| Modèle | RMSE |
|---|---:|
| Moyenne de référence | 1,166009 |
| Ridge | 0,748152 |
| Forêt aléatoire | **0,693270** |

Les deux candidats utilisent les huit variables. La forêt réduit la RMSE de 7,3 % par rapport à Ridge. Elle obtient également le meilleur résultat sur les paires de coordonnées déjà connues et sur les paires inédites. Voir le [détail des scores](runs/C3/comparaison.csv).

**Hypothèse à tester.** La latitude et la longitude améliorent les prédictions de la forêt. Pour mesurer leur apport, comparer la même forêt avec et sans ces deux variables sur les mêmes lignes, avec les mêmes réglages.

## C4 — Réentraînement et soumission

La forêt a été réentraînée sur les 37 137 lignes du train. Le notebook génère `runs/C4/submission_final.csv` avec 24 759 prédictions et vérifie les colonnes, l’ordre des identifiants et les valeurs après relecture. Le CSV est généré localement.

Kaggle a évalué le dépôt après la clôture. La **RMSE publique est de 0,67078** et la **RMSE privée de 0,67246**. La [présentation de soutenance](presentation/California-Housing-Soutenance-QUID.pptx) contient la capture du dépôt.
