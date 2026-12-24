# IDS multi-classes par Machine Learning sur CIC-IDS2017

Projet du module AASR : concevoir, entraîner et évaluer un système de détection d'intrusions (IDS) multi-classes sur le dataset public CIC-IDS2017, puis analyser de façon critique ses performances et sa capacité à être déployé dans un réseau réel.

## Résultats principaux

| | Valeur |
|---|---|
| Modèle final | Random Forest, 9 variables (sans `Destination Port`) |
| F1 macro (jeu de test) | 0,948 |
| Détection des attaques connues | 99,9 % |
| Taux de faux positifs | 0,54 % |
| Débit (traitement par lots) | ≈ 123 000 flux/s |
| Attaques **jamais vues** (leave-one-day-out) | < 1,5 % détectées pour 5 familles sur 6 |

Les scores proches de 100 % ont été vérifiés : ils mesurent la reconnaissance d'attaques déjà vues, pas la détection d'attaques nouvelles (voir l'étape 8 du notebook et la section 8 du rapport, envoyé séparément).

## Contenu du dépôt

```
.
├── README.md
├── notebooks/
│   └── 01_IDS_CICIDS2017.ipynb   # tout le projet, étapes 0 à 9
└── figures/                      # figures (.png) et tableaux de résultats (.csv)
```

Le dataset et les fichiers intermédiaires (`.pkl`, `.joblib`) ne sont pas inclus, à cause de leur taille.

## Étapes du notebook

| Étape | Contenu |
|---|---|
| 0 | Environnement (Anaconda, bibliothèques) |
| 1 | Chargement économe en mémoire : 20 % du trafic normal, 100 % des attaques |
| 2 | Exploration et visualisations |
| 3 | Nettoyage : NaN, infinis, valeurs négatives, colonnes constantes, doublons |
| 4 | Familles d'attaques, split stratifié 80/20, sous-échantillonnage |
| 5 | Sélection de variables : corrélation, importance, courbe du F1 |
| 6 | Comparaison de 4 algorithmes, validation croisée stratifiée à 5 plis, SMOTE dans un pipeline |
| 7 | Évaluation sécurité : précision, rappel, F1, PR-AUC, FPR, temps d'inférence |
| 8 | Analyse critique : rôle de `Destination Port`, test sur un jour jamais vu, Isolation Forest |
| 9 | Modèle final et mesure de la vitesse de déploiement |

## Reproduire le projet

1. Télécharger CIC-IDS2017 (version `MachineLearningCVE`, 8 fichiers CSV) depuis le site du Canadian Institute for Cybersecurity : https://www.unb.ca/cic/datasets/ids-2017.html
2. Placer les 8 fichiers CSV dans `C:\ProjetAASR\data\` (ou adapter les chemins dans le notebook).
3. Créer l'environnement :
   ```bash
   conda create -n assr python=3.11 -y
   conda activate assr
   conda install -c conda-forge pandas numpy scikit-learn matplotlib seaborn imbalanced-learn xgboost notebook ipykernel -y
   ```
4. Lancer `jupyter notebook` et exécuter `notebooks/01_IDS_CICIDS2017.ipynb` dans l'ordre. Avec 8 Go de RAM, redémarrer le kernel avant les étapes 7 et 9 (des cellules de reprise rechargent les fichiers sauvegardés).

Versions utilisées : Python 3.11, pandas 3.1.1, NumPy 2.4.6, scikit-learn 1.9.1, imbalanced-learn 0.14.2, XGBoost 3.2.0, matplotlib 3.11.2, seaborn 0.13.2. Graine aléatoire : 42.

Matériel : ordinateur portable Windows, 8 Go de RAM.

## Références

- I. Sharafaldin, A. H. Lashkari, A. A. Ghorbani, « Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization », ICISSP, 2018.
- Bibliothèques : scikit-learn, imbalanced-learn, XGBoost, pandas, NumPy, matplotlib, seaborn.


## Auteure

- ZAIDI Ikram – Master 1 ASR (groupe G2), Université Abderrahmane Mira – Béjaïa
- Encadrante : D. CHERIFI Feriel
