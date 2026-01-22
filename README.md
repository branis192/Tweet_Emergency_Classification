# 📊 Classification de Tweets de Crise (Graph Mining)

Ce projet de Master 2 porte sur la classification automatique de messages Twitter en situation de catastrophe. L'objectif est de prédire la priorité (`postPriority`) et la catégorie des tweets pour aider les secours.

## 🚀 Fonctionnalités
- **Nettoyage de données** : Suppression des spams, doublons et gestion de l'intégrité du graphe.
- **NLP (Content Mining)** : Prétraitement avec `NLTK` et vectorisation `TF-IDF`.
- **Analyse d'Usage** : Calcul de la popularité des hashtags (9 179 hashtags pertinents identifiés).
- **Graph Mining** : Utilisation de **Node2vec** pour générer des embeddings de structure sociale (User-Tweet-Hashtag).

## 🛠️ Installation

1. Cloner le projet :
   ```bash
   git clone [https://github.com/ton-pseudo/nom-du-projet.git](https://github.com/ton-pseudo/nom-du-projet.git)
   cd nom-du-projet