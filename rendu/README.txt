EvoAutoML – Online Evolutionary AutoML for Data Streams
Description

Ce projet implémente EvoAutoML, un algorithme AutoML évolutif pour l’apprentissage en flux de données (streaming).
Il est compatible avec la bibliothèque River et fonctionne en mode test-then-train (préquentiel).

EvoAutoML maintient une population de modèles hétérogènes (pipelines River) qui apprennent en ligne et évoluent dynamiquement en fonction de leurs performances.

Le projet inclut :

Une implémentation complète de EvoAutoML

Des expériences comparatives avec des modèles classiques River

Une comparaison River vs CapyMOA

Des évaluations sur des datasets réels et synthétiques

Principe général

Une population de modèles est initialisée aléatoirement

Chaque modèle est un pipeline : prétraitement + classifieur

À chaque instance :

Tous les modèles prédisent

La prédiction finale est obtenue par vote majoritaire

Tous les modèles sont mis à jour (learn_one)

Périodiquement :

Le meilleur modèle est muté

Le pire modèle est remplacé

Modèles utilisés

Classifieurs possibles :

Logistic Regression

Gaussian Naive Bayes

KNN

Hoeffding Tree

Prétraitements :

Aucun

StandardScaler

MinMaxScaler

Fonctionnalités principales

Apprentissage en ligne (instance par instance)

Population évolutive de modèles

Vote majoritaire (hard vote)

Vote probabiliste (soft vote)

Compatible avec l’API River (predict_one / learn_one)

Évaluation préquentielle (progressive validation)

Dépendances

Python >= 3.9

Bibliothèques :

river

numpy

pandas

matplotlib

tqdm

capymoa

torch (CPU)

Exemple d’utilisation

from river import datasets, metrics, evaluate

model = EvoAutoMLClassifier(
population_size=10,
mutation_rate=1000,
seed=42
)

score = evaluate.progressive_val_score(
dataset=datasets.Phishing(),
model=model,
metric=metrics.Accuracy()
)

print(score.get())

Datasets utilisés

Datasets réels (River) :

Phishing

Elec2

HTTP

MaliciousURL

Datasets synthétiques :

SEA

RandomRBF

Expériences réalisées

Comparaison avec modèles classiques River

Courbes de précision cumulée

Mesure du temps d’exécution

Comparaison River vs CapyMOA

Benchmarks multi-datasets

Évaluation

Accuracy cumulée (test-then-train)

Temps d’exécution cumulé

Évaluation préquentielle

Conversion River vers CapyMOA

Le projet inclut une fonction de conversion permettant :

Un ordre stable des features

Un mapping des labels vers des entiers

La création de streams CapyMOA (NumpyStream)

Reproductibilité

Seed fixé (42)

Datasets recréés pour chaque expérience

Ordre des features déterministe

Limitations

Coût computationnel plus élevé qu’un modèle unique

Mutations aléatoires uniquement

Pas de détection explicite de concept drift

