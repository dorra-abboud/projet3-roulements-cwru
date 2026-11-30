# Bearing Fault Diagnosis Using Machine Learning and Deep Learning

## 1. Project Overview

This project investigates bearing fault diagnosis using vibration signals from the Case Western Reserve University (CWRU) dataset.

Four bearing conditions are classified:
- Healthy
- Inner race fault
- Ball fault
- Outer race fault

The objective is to evaluate model generalization under unseen operating conditions, particularly unseen defect diameters.

## 2. Methodology

- Vibration signal preprocessing and segmentation.
- Extraction of 14 statistical and spectral indicators.
- Group-based cross-validation.
- Comparison of classical machine learning models and an MLP.
- Evaluation of early stopping and hyperparameter tuning.

## 3. Main Results: Unseen Defect Diameter

| Model | Balanced Accuracy |
|---|---:|
| Majority class | 0.250 |
| Decision Tree (RMS) | 0.506 |
| Logistic Regression | 0.544 |
| Random Forest | 0.494 |
| SVM | 0.480 |
| Tuned Random Forest | 0.576 |
| Tuned SVM | 0.451 |
| MLP with early stopping | 0.554 |
| MLP without early stopping | 0.511 |

No model demonstrates statistically established superiority because of the large variability across the four test folds.

## 4. Main Findings

- Generalization to unseen loads and files is strong.
- Generalization to unseen defect diameters remains difficult.
- Amplitude-related indicators provide useful information.
- Early stopping limits MLP overfitting.
- Outer-race fault recognition remains a major limitation.

## 5. Repository Structure

- `projet3_roulements_cwru.ipynb`: Complete experimental notebook.
- `figures/`: Experimental figures and diagrams.
- `resultats/`: CSV files containing experimental results.
- `Article_Roulements_CWRU_Draft.docx`: Scientific paper draft.

## 6. Authors

Dorra Abboud  
Koussay Abdelaoui

## 7. Dataset

Case Western Reserve University Bearing Data Center:

https://engineering.case.edu/bearingdatacenter/download-data-file
