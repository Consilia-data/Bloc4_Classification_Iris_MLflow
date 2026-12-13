# TP 4 – Machine Learning avec Databricks : Classification des Iris

## 1. Présentation du projet

Ce projet présente la mise en œuvre d'un pipeline Machine Learning de bout en bout
sur Databricks, depuis l'ingestion et la préparation des données jusqu'au
déploiement d'un modèle de classification via une API REST.

L'objectif est de prédire l'espèce d'une fleur Iris à partir de ses caractéristiques
physiques en utilisant l'algorithme Random Forest.

## 2. Objectifs pédagogiques

- Manipuler les données avec Pandas et PySpark.
- Mettre en place une architecture Bronze/Silver avec Delta Lake.
- Entraîner un modèle de classification Random Forest.
- Évaluer les performances du modèle.
- Assurer la traçabilité des expérimentations avec MLflow.
- Enregistrer et versionner un modèle dans Unity Catalog.
- Déployer le modèle avec Databricks Model Serving.
- Consommer le modèle à travers une API REST.

## 3. Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Databricks | Plateforme Data & IA |
| Python | Développement |
| Pandas | Manipulation des données |
| PySpark | Traitement des données |
| Delta Lake | Stockage des données |
| Scikit-learn | Entraînement du modèle |
| Random Forest | Algorithme de classification |
| MLflow | Suivi des expérimentations |
| Unity Catalog | Gouvernance et gestion des modèles |
| Model Serving | Déploiement du modèle |
| REST API | Consommation des prédictions |

## 4. Jeu de données

Le projet utilise le célèbre dataset Iris, disponible dans la bibliothèque
Scikit-learn.

Il contient 150 observations réparties en trois espèces :

- Iris Setosa
- Iris Versicolor
- Iris Virginica

Chaque observation possède quatre caractéristiques :

| Variable | Description |
|---|---|
| sepal_length | Longueur du sépale (cm) |
| sepal_width | Largeur du sépale (cm) |
| petal_length | Longueur du pétale (cm) |
| petal_width | Largeur du pétale (cm) |

## 5. Architecture du projet

```mermaid
flowchart TD
    A[Dataset Iris] --> B[Ingestion des données]
    B --> C[Delta Lake - Bronze]
    C --> D[Préparation des données]
    D --> E[Delta Lake - Silver]
    E --> F[Entraînement Random Forest]
    F --> G[Évaluation du modèle]
    G --> H[MLflow Tracking]
    H --> I[Unity Catalog - Model Registry]
    I --> J[Databricks Model Serving]
    K[Application cliente] -->|Requête REST| J
    J -->|Prédictions JSON| K
```

## 6. Étapes de réalisation

### Étape 1 – Initialisation de l'environnement

Création automatique d'un schéma personnel dans Unity Catalog à partir
d'un identifiant généré avec SHA-256 pour éviter les conflits entre apprenants.

### Étape 2 – Ingestion des données

Chargement du dataset Iris et stockage des données brutes dans la table
Delta `iris_bronze`.

### Étape 3 – Préparation des données

Transformation et préparation des données avant leur stockage dans la
table Delta `iris_silver`.

### Étape 4 – Entraînement du modèle

Séparation des données en ensembles d'entraînement et de test, puis
entraînement d'un modèle Random Forest.

### Étape 5 – Évaluation du modèle

Analyse des performances du modèle à l'aide de métriques de classification.

### Étape 6 – Suivi des expérimentations avec MLflow

Enregistrement des paramètres, des métriques et du modèle entraîné afin
d'assurer la traçabilité et la reproductibilité des expérimentations.

### Étape 7 – Enregistrement dans Unity Catalog

Enregistrement et versionnement du modèle sous le nom `iris_classifier`
dans Unity Catalog.

### Étape 8 – Déploiement du modèle

Création d'un endpoint dans Databricks Model Serving afin de rendre
le modèle accessible via une API REST.

### Étape 9 – Test de l'endpoint

Envoi de nouvelles observations au modèle déployé et vérification
des prédictions retournées au format JSON.

## 7. Organisation des objets Unity Catalog

```text
energy_catalog/
└── tp4_iris_<identifiant>/
    ├── iris_bronze       # Table Delta Bronze
    ├── iris_silver       # Table Delta Silver
    ├── fichiers_iris     # Volume Unity Catalog
    └── iris_classifier   # Modèle Machine Learning
```

## 8. Exemple de consommation de l'API REST

### Requête JSON

```json
{
  "dataframe_split": {
    "columns": [
      "sepal_length",
      "sepal_width",
      "petal_length",
      "petal_width"
    ],
    "data": [
      [4.6, 3.2, 1.4, 0.2],
      [6.7, 3.0, 5.2, 2.3],
      [5.9, 3.0, 4.2, 1.5]
    ]
  }
}
```

### Exemple de réponse attendue

```json
{
  "predictions": [
    "setosa",
    "virginica",
    "versicolor"
  ]
}
```

## 9. Prérequis

- Un workspace Databricks.
- Un environnement de calcul compatible avec les bibliothèques utilisées.
- Un accès à Unity Catalog.
- Les permissions nécessaires à la création des tables, volumes et modèles.
- Un accès à Databricks Model Serving.

## 10. Nettoyage des ressources

À la fin du TP, supprimez les endpoints de test devenus inutiles afin
d'éviter des coûts supplémentaires liés à leur déploiement.

## 11. Conclusion

Ce TP illustre le cycle de vie d'un projet Machine Learning sur Databricks,
depuis l'ingestion des données jusqu'à la mise en production du modèle.

Il permet de mettre en pratique les principes du Lakehouse, du Machine Learning,
du MLOps et de la gouvernance des données et des modèles.

---

**Formation :** Databricks – Data Science & Machine Learning  
**Organisme :** LYRA Academy  
**Formateur :** Dr. Rafik Boudiba
