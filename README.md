# Sonar Data Classification

Exploration et classification binaire (Rocher `R` vs Mine `M`) sur les données sonar avec Python et scikit-learn.

## Contenu du notebook
- Vérification de la distribution des classes (`R` / `M`) et affichage d’une matrice de corrélation (`seaborn` / `matplotlib`).
- Préparation des pipelines (`StandardScaler`), validation croisée (`StratifiedKFold`), `PCA` et comparaison de classifieurs (`LogisticRegression`, `SVC`, `KNN`, `RandomForest`, `GradientBoosting`, `HistGradientBoosting`, `ExtraTrees`, `GaussianNB`, `DecisionTree`).

## Données
- Dataset : Sonar Mines vs Rocks (`sonar_data.csv`) — lien : `https://archive.ics.uci.edu/dataset/151/connectionist+bench+sonar+mines+vs+rocks`