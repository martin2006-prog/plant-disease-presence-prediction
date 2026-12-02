# Plant Disease Presence Prediction Using Environmental Data

A supervised machine-learning project that compares three classification algorithms for predicting **whether plant disease is present or absent** from environmental measurements.

> **Project type:** Academic / exploratory machine learning  
> **Task:** Binary classification  
> **Best test-set model:** Random Forest — 87.10% accuracy, 69.58% F1-score

This project is a reproducible learning exercise, not a field-ready agricultural diagnostic system.

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Workflow](#workflow)
- [Models](#models)
- [Results](#results)
- [Key Findings](#key-findings)
- [Repository Structure](#repository-structure)
- [Run the Project](#run-the-project)
- [Limitations](#limitations)
- [Possible Future Improvements](#possible-future-improvements)
- [Tools and Libraries](#tools-and-libraries)
- [Author](#author)

---

## Overview

The project explores whether four environmental variables contain useful information for distinguishing observations labelled as disease-present from those labelled as disease-absent.

The workflow covers data inspection, data cleaning, exploratory data analysis, model training, evaluation and interpretation. Three commonly used supervised-learning classifiers are compared using the same stratified train-test split.

## Problem Statement

Given an observation containing temperature, humidity, rainfall and soil pH, predict the binary target:

- `0` — disease absent
- `1` — disease present

The model does **not** identify a particular plant disease, pathogen, crop or disease severity. It does not use leaf images.

## Dataset

The notebook uses `plant_disease_dataset.csv`, which initially contains **10,000 rows and 5 columns**.

| Column | Role | Description |
|---|---|---|
| `temperature` | Feature | Temperature measurement |
| `humidity` | Feature | Humidity measurement |
| `rainfall` | Feature | Rainfall measurement |
| `soil_pH` | Feature | Soil pH measurement |
| `disease_present` | Target | Binary disease-presence label |

One record with a humidity value above 100 was removed during data cleaning, leaving **9,999 records**.

### Class distribution after cleaning

| Target value | Meaning | Records | Share |
|---:|---|---:|---:|
| 0 | Disease absent | 7,589 | 75.9% |
| 1 | Disease present | 2,410 | 24.1% |

The target is imbalanced. For that reason, accuracy is considered alongside precision, recall and F1-score.

**Dataset source:** The Kaggle page supplied for the project is [Plant Disease Classification](https://www.kaggle.com/datasets/turakut/plant-disease-classification). The analysis was performed on the CSV file used in this repository. Dataset collection details, original authorship and licence should be confirmed on the Kaggle page; they are not inferred here.

If the dataset licence does not permit redistribution, do not commit the CSV to this repository. Instead, obtain it from the source page and place it beside the notebook before running the analysis.

## Workflow

1. **Data loading and inspection** — load the CSV and inspect its structure, data types and summary statistics.
2. **Data quality checks** — check missing values, duplicate records and invalid humidity values.
3. **Cleaning** — remove the one record with humidity above 100.
4. **Exploratory data analysis** — examine the target distribution, feature distributions, outliers and feature relationships.
5. **Train-test split** — use a stratified 80/20 split with `random_state=42` (7,999 training records and 2,000 test records).
6. **Preprocessing** — standardise features for Logistic Regression; use the original feature values for the tree-based models.
7. **Model training** — train Logistic Regression, Decision Tree and Random Forest classifiers.
8. **Evaluation** — compare accuracy, precision, recall, F1-score, confusion matrices and ROC-AUC.
9. **Interpretation** — inspect Random Forest feature-importance scores and discuss model limitations.

## Models

- **Logistic Regression** — linear classification baseline; features are standardised before fitting.
- **Decision Tree Classifier** — non-linear, tree-based classifier.
- **Random Forest Classifier** — ensemble of decision trees.

The notebook uses the model configurations shown in the notebook; hyperparameter optimisation and cross-validation were not performed.

## Results

### Test-set performance

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 77.10% | 62.24% | 12.66% | 21.03% | 0.713 |
| Decision Tree | 78.45% | 55.30% | 55.19% | 55.24% | 0.705 |
| **Random Forest** | **87.10%** | **80.60%** | **61.20%** | **69.58%** | **0.828** |

Random Forest achieved the strongest overall test-set results among the three models. Its recall of 61.20% also means it missed a substantial share of disease-present observations, so the accuracy figure should not be interpreted on its own.

### Random Forest feature importance

| Feature | Importance |
|---|---:|
| `soil_pH` | 30.46% |
| `temperature` | 24.10% |
| `rainfall` | 22.83% |
| `humidity` | 22.61% |

These are model-specific feature-importance values. They describe how the fitted Random Forest used the features; they do not establish causal relationships.

## Key Findings

- The cleaned dataset contains 9,999 observations, of which 24.1% are labelled disease-present.
- Random Forest performed best overall on the held-out test set, with 87.10% accuracy and a 69.58% F1-score.
- Logistic Regression achieved only 12.66% recall for the disease-present class, missing many positive observations.
- Random Forest improved detection of the positive class but still missed about 39% of disease-present test observations.
- Because 75.9% of the records belong to the disease-absent class, a majority-class prediction already gives 75.9% accuracy. Accuracy alone is therefore insufficient.

## Repository Structure

```text
plant-disease-presence-prediction/
├── plant_disease_presence_prediction.ipynb
├── plant_disease_dataset.csv        # include only if licence permits
├── README.md
└── requirements.txt
```

If the CSV is not included, download it from the dataset source linked above and place it in the same directory as the notebook. The notebook expects the file name `plant_disease_dataset.csv`.

## Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/martin2006-prog/plant-disease-presence-prediction.git
cd plant-disease-presence-prediction
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS / Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Ensure `plant_disease_dataset.csv` is in the project directory. If it is not included in the repository, download it from the Kaggle source page.

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `plant_disease_presence_prediction.ipynb` and run the cells from top to bottom.

## Limitations

- Only four environmental features are available; crop type, region, season, leaf wetness, soil moisture and other potentially relevant variables are absent.
- The target is binary and does not identify disease types, pathogens or severity.
- The dataset file does not document all measurement units, collection procedures or provenance details.
- Results are based on one stratified 80/20 hold-out split from this dataset.
- Cross-validation, hyperparameter tuning and external validation were not performed.
- The tree-based models fit the training data very closely, indicating overfitting risk.
- Random Forest still misses about 39% of disease-present test records.
- Feature importance is not evidence of causation.

The models should not be used to make agricultural treatment decisions or presented as reliable disease diagnostics without independent data, expert review and field validation.

## Possible Future Improvements

These are proposed next steps, not features implemented in the current notebook:

- Evaluate the models with cross-validation and a separate external test dataset.
- Tune model hyperparameters and decision thresholds.
- Investigate class-imbalance strategies and report per-class metrics.
- Add better documented data from different crops, regions and seasons.
- Include additional variables such as leaf wetness and soil moisture.
- Compare with additional classifiers such as gradient boosting and support vector machines.
- Assess calibration and practical error costs before considering any decision-support use.

## Tools and Libraries

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn

## Author

**Martin George**  
B.Tech — Lovely Professional University  
Course project: Predictive Analytics (INT234)

---

If you find an issue or have a suggestion for improving the analysis, feel free to open an issue in this repository.
