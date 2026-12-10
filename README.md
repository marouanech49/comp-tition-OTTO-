# OTTO Recommender System

Système de recommandation hybride qui propose 20 produits par session pour trois objectifs : **clicks**, **carts** et **orders**.

## 🎥 Vidéo explicative

La vidéo présente l'architecture du modèle et le pipeline complet :

**[▶ Voir la vidéo]
https://drive.google.com/file/d/1VoyUOfn9weAx3ZrRs9PzdeGK7AGUkKLz/view?usp=sharing**

## Architecture

| Composant | Rôle |
|---|---|
| Réseau de neurones (LSTM) | Encode les 40 derniers événements et prédit les trois objectifs |
| Co-visitation (CC, CT, CO) | Relie les produits associés dans les sessions |
| LightGBM LambdaRank | Combine les signaux et classe les candidats |

```mermaid
flowchart LR
    A[Événements] --> B[Embeddings + LSTM]
    A --> C[Co-visitation]
    B --> D[Candidats + Features]
    C --> D
    D --> E[LightGBM]
    E --> F[Top-20]
```

## Pipeline

1. Conversion de `train.jsonl` en Parquet par blocs
2. Prétraitement, séparation temporelle et popularité
3. Vocabulaire de 50 000 produits
4. Calcul des matrices de co-visitation
5. Entraînement du réseau de neurones
6. Génération des candidats (60 maximum par session)
7. Feature engineering
8. Entraînement de trois modèles LightGBM
9. Évaluation avec le Weighted Recall@20
10. Prédiction sur `test.jsonl` et création de `submission.csv`

## Évaluation

`Score = 0,10 × Recall@20 clicks + 0,30 × Recall@20 carts + 0,60 × Recall@20 orders`

## Utilisation

1. Placer `train.jsonl` et `test.jsonl` aux chemins attendus par le notebook.
2. Ouvrir le notebook et exécuter les cellules dans l'ordre.
3. Récupérer le fichier `submission.csv`.
