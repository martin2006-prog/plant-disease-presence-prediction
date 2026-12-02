# Plant Disease Presence Prediction Using Environmental Data

## Project Overview
This academic project uses supervised machine learning to predict whether plant disease is present or absent from four environmental measurements. It was developed for the Predictive Analytics (INT234) course at Lovely Professional University.

This is a binary classification project. It does not analyse plant images, identify a specific disease, or estimate disease severity.

## Dataset
The CSV used in the notebook contains 10,000 records and five columns:

| Column | Role | Description |
|---|---|---|
| `temperature` | Input feature | Recorded temperature |
| `humidity` | Input feature | Relative humidity |
| `rainfall` | Input feature | Recorded rainfall |
| `soil_pH` | Input feature | Soil pH |
| `disease_present` | Target | `0` = disease absent; `1` = disease present |

The notebook removes one record with humidity above 100%, leaving 9,999 records.

Dataset page supplied for this project:
https://www.kaggle.com/datasets/turakut/plant-disease-classification

The dataset page and the CSV used in the notebook should be checked for licence and redistribution permissions before the CSV is uploaded to this repository. If redistribution is not permitted, download the CSV from the source and place it in the same folder as the notebook.

## Models
Three classification algorithms are implemented:
1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Test-set Results
The following results are reported by the project notebook:

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 77.10% | 62.24% | 12.66% | 21.03% |
| Decision Tree | 78.45% | 55.30% | 55.19% | 55.24% |
| Random Forest | 87.10% | 80.60% | 61.20% | 69.58% |

Random Forest achieved the highest test accuracy and F1-score among the three models. The dataset is imbalanced, so accuracy should not be considered on its own.

## Repository Contents
- `CA2project(7).ipynb` — Jupyter Notebook containing the analysis, model training and evaluation.
- `Martin_George_12411458_Plant_Disease_Prediction_Report.docx` — project report.
- `plant_disease_dataset.csv` — include this file only if its licence permits redistribution.
- `requirements.txt` — Python package dependencies.

## How to Run
1. Clone or download this repository.
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Make sure `plant_disease_dataset.csv` is in the same folder as the notebook.
4. Start Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `CA2project(7).ipynb` and run the cells from top to bottom.

## Limitations
- The model uses only four environmental input features.
- The target represents disease presence or absence only; it does not identify disease types.
- The results are based on a held-out test split from this dataset.
- External validation is needed before considering real-world agricultural use.
- The project is educational and exploratory, not a production diagnostic system.

## Tools and Libraries
Python, Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn and scikit-learn.

## Author
Martin George  
B.Tech — Predictive Analytics (INT234)  
Lovely Professional University
