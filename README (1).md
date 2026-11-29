# Projet 3 : diagnostic de défauts de roulements par analyse vibratoire (CWRU)

Module **Techniques avancées pour systèmes intelligents** – Mécatronique 3.1 – 2026/2027
Auteurs : Dorra Abboud, Koussay Abdelaoui

## Objectif

Classer l'état d'un roulement en 4 classes (**sain**, **bague intérieure**, **bille**, **bague extérieure**) à partir de ses vibrations, et mesurer si le modèle **généralise à des conditions jamais vues** (taille de défaut, charge, enregistrement).

## Méthode en bref

1. Lecture des fichiers de la base CWRU (accéléromètre côté moteur, 12 kHz) et vérification (numéros de fichiers, vitesses, doublons).
2. Fenêtrage : fenêtres de 2048 points, recouvrement de 50 %.
3. Extraction de 14 indicateurs par fenêtre (6 temporels, 8 énergies spectrales).
4. **Validation croisée par groupes** (aucune fenêtre d'un même groupe à la fois en apprentissage et en test) :
   - diamètre de défaut non vu (Leave-One-Group-Out, 4 plis) : protocole principal ;
   - charge non vue (Leave-One-Group-Out, 4 plis) ;
   - fichier non vu (GroupKFold, 4 plis).
5. Modèles : classe majoritaire, arbre sur le RMS, régression logistique, Random Forest, SVM, et un **réseau de neurones (MLP)** avec **early stopping** et courbes de loss et d'accuracy par époque.
6. Réglage des hyperparamètres par validation croisée imbriquée, test d'indicateurs moins dépendants de l'amplitude, mesure du temps d'inférence.

## Contenu du dépôt

```
projet3-roulements-cwru/
├── README.md
├── requirements.txt
├── notebooks/
│   └── projet3_roulements_cwru.ipynb   # notebook complet (13 parties)
├── figures/                            # figures produites par le notebook
└── resultats/                          # resultats_finaux.csv, temps_inference_ms.json, table_fichiers.csv
```

## Données

Base **CWRU Bearing Data Center**, copie Kaggle : `javadseraj/cwru-bearing-fault-data-set`
(dossiers `12DriveEndFault` et `NormalBaseline`). Les données ne sont pas incluses dans ce dépôt.

Remarque : dans cette copie, les signaux sains des charges 1750 et 1772 tr/min sont strictement identiques. Le doublon est exclu : il reste 3 enregistrements sains distincts.

## Exécution

### Sur Kaggle (méthode utilisée)

1. Créer un notebook Kaggle et importer `notebooks/projet3_roulements_cwru.ipynb` (File → Import notebook).
2. Ajouter le jeu de données `javadseraj/cwru-bearing-fault-data-set` (Add Input).
3. Exécuter **Run All**. Les fichiers sont écrits dans `/kaggle/working` (figures, CSV).

### En local

```
pip install -r requirements.txt
export CWRU_BASE="/chemin/vers/CWRU"      # dossier contenant 12DriveEndFault et NormalBaseline
jupyter notebook notebooks/projet3_roulements_cwru.ipynb
```

Les sorties sont écrites dans le dossier `sorties/`.

### Réglages du réseau de neurones

Variables d'environnement (valeurs par défaut) : `EPOCHS_MAX=150`, `PATIENCE=15`, `EPOCHS_SANS_ES=100`.

## Reproductibilité

Graine fixée (`SEED = 0`) pour NumPy, Python et Keras. Les résultats d'un réseau de neurones peuvent légèrement varier selon la machine.

## Résultats

Voir `resultats/resultats_finaux.csv` et le dossier `figures/`.

| Modèle | Accuracy (diamètre non vu) | Accuracy équilibrée | F1 macro |
| --- | --- | --- | --- |
| à compléter après exécution | | | |
