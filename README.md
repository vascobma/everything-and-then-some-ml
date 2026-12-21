# Everything & Then Some: Predicting 90-Day Repeat Purchases

**Machine Learning Project — Group 26 | 2026/2027**

A machine learning project focused on predicting whether a customer will make another purchase within 90 days of their current transaction, using historical purchasing behaviour and customer information.

## Project Overview

Everything & Then Some, Ltd. is a wholesale company seeking to improve its commercial decisions by anticipating customer purchasing behaviour.

The objective of this project is to develop a binary classification model capable of predicting whether a customer will make another purchase within 90 days of a given transaction (`repeat_purchase_90d`).

The project covers the complete machine learning workflow, from exploratory data analysis and preprocessing to model selection, optimization, evaluation and final predictions.

## Project Objectives

- **Data Exploration & Preprocessing:** Investigate the available datasets, identify inconsistencies, handle missing values and engineer relevant features.
- **Classification & Optimization:** Compare candidate classification algorithms, implement feature selection strategies and optimize model performance.
- **Model Evaluation:** Develop a time-based cross-validation strategy and assess the final model using a temporal holdout.
- **Additional Insights:** Investigate prediction probabilities, model errors, feature importance and alternative feature sets.
- **Deployment:** Generate predictions for the unseen test dataset and submit the final solution to Kaggle.

## Methodology

Given the chronological nature of the data, we adopted a time-based evaluation strategy rather than conventional random cross-validation.

Our approach includes:
- Four expanding time-based validation folds.
- A 90-day gap between training and validation periods to prevent target leakage.
- A separate temporal holdout, used only once to evaluate the final pipeline.
- Scikit-learn Pipelines to ensure that data-dependent preprocessing steps are fitted within each training fold.

We compared multiple preprocessing approaches, feature selection techniques and classification algorithms, ultimately selecting a soft-voting ensemble.

## Final Model & Results

Our final solution combines **Logistic Regression and Random Forest** through soft voting, using a classification threshold of 0.43.

| Evaluation | F1 Score |
|---|---:|
| Time-based cross-validation | 0.761 |
| Temporal holdout | 0.787 |
| Kaggle public leaderboard | **0.792** |

The final model achieved a ROC-AUC of 0.794 in cross-validation and 0.809 on the temporal holdout.

Our analysis also showed that purchasing frequency and recency are the most influential predictors of repeat purchasing behaviour.

## Repository Structure

```text
├── Group_26_notebook.ipynb
├── data/
│   ├── train.csv
│   ├── test.csv
│   ├── clientes.csv
│   └── sample_submission.csv
├── Project_Group26_submission.csv
└── README.md
```

## Technologies & Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Place the four required CSV files inside a folder named `data/`, located next to the notebook.
4. Open `Group_26_notebook.ipynb` in Jupyter Notebook or JupyterLab.
5. Run the notebook from beginning to end.

Install the main dependencies with:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

**Note:** The original datasets are not included in this repository. They must be obtained from the project materials provided for the course.

## Team Members

| Member | Student Number |
|---|---|
| Mariana Santos | 20260562 |
| Marisa Padeiro | 20260534 |
| Vasco Ascensão | 20260627 |

**Course:** Machine Learning  
**Academic Year:** 2026/2027

---

*This project was developed as part of the Machine Learning course at NOVA IMS.*
