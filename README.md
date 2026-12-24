# Titanic Data Analysis 🚢

End-to-end analysis of the Kaggle Titanic dataset — cleaning and exploratory analysis in pandas, a leak-free preprocessing pipeline, two classification models compared on the same held-out split, and an interactive Power BI dashboard.

**Result:** Logistic Regression reached **80.4% accuracy** and **0.741 F1** on the held-out test set, outperforming Random Forest on all four metrics.

<img src="Dashboard_photo.png" width="900" alt="Titanic Power BI dashboard">

<p align="center"><i>The Power BI dashboard built on the cleaned dataset — full detail <a href="#power-bi-dashboard">below</a>.</i></p>

---

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Repository structure](#repository-structure)
- [Workflow](#workflow)
  - [1. Data cleaning & EDA](#1-data-cleaning--eda)
  - [2. Feature engineering](#2-feature-engineering)
  - [3. Preprocessing (no leakage)](#3-preprocessing-no-leakage)
  - [4. Model 1 — Logistic Regression](#4-model-1--logistic-regression)
  - [5. Model 2 — Random Forest](#5-model-2--random-forest)
  - [6. Evaluation](#6-evaluation)
  - [7. Feature importance](#7-feature-importance)
- [Results](#results)
- [Key findings](#key-findings)
- [Power BI dashboard](#power-bi-dashboard)
- [How to run](#how-to-run)
- [Tech stack](#tech-stack)

---

## Overview

The goal is to predict passenger survival on the Titanic and, just as importantly, to show the reasoning behind every step: what was cleaned and why, which features were engineered, how leakage was avoided, and how the two models compare on data they never saw.

Everything lives in `Titanic_Dataset_Project.ipynb`. The same cleaned dataset is exported to CSV and visualised in `TitanicPowerBI.pbix`.

---

## Dataset

| | |
|---|---|
| **Source** | [Kaggle — Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic) |
| **Rows** | 891 |
| **Columns** | 12 |
| **Target** | `Survived` (0 = did not survive, 1 = survived) |
| **Class balance** | 549 died / 342 survived → **38.38% survival rate** |

**Missing values:** `Age` 177 · `Cabin` 687 · `Embarked` 2 · **no duplicate rows**

---

## Repository structure

```
titanic-data-analysis/
├── Titanic_Dataset_Project.ipynb   # full analysis: cleaning → EDA → models → evaluation
├── TitanicPowerBI.pbix             # interactive Power BI dashboard
├── raw_data.png                    # the raw dataset as loaded
├── Confusion_Matrix.png            # confusion matrices for both models
├── Feature_importance.png          # which features drove the Random Forest
├── Final_Model_result.png          # final side-by-side scores
├── Dashboard_photo.png             # Power BI dashboard preview
└── README.md
```

---

## Workflow

### 1. Data cleaning & EDA

![Raw data](raw_data.png)

The raw dataset as loaded, before any transformation. The first pass checked shape, dtypes, missing values, duplicates and class balance, then looked at how survival varied across the main features.

Survival was broken down by `Sex`, `Pclass`, `Embarked`, age group, family size and fare group. The patterns were strong enough to shape the feature engineering that follows.

### 2. Feature engineering

New columns were derived from the raw ones:

| Feature | How it was built |
|---|---|
| `FamilySize` | `SibSp + Parch + 1` |
| `IsAlone` | `FamilySize == 1` |
| `FamilyCategory` | Alone / Small Family / Large Family |
| `AgeGroup` | Children (0–12) / Young (12–35) / Adults (35+) |
| `FareGroup` | Quartile bins of `Fare` |
| `HasCabin` | Whether a cabin number was recorded |

`AgeGroup`, `FareGroup`, `FamilyCategory` and the label columns were used for the analysis and the dashboard; the modelling step uses the numeric and binary versions instead.

### 3. Preprocessing (no leakage)

The train/test split happens **before** anything that learns from the data:

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
```

→ **712 training rows / 179 test rows**, with the same survival ratio in both.

Every transformation lives inside a scikit-learn `Pipeline` / `ColumnTransformer`, so `fit` is only ever called on the training data and the test set is only ever `transform`-ed:

- **Dropped:** `PassengerId`, `Name`, `Ticket`, `Cabin` — an ID, free text, a high-cardinality string with no stable pattern, and a column that is 77% empty
- **Numeric features** (`Pclass`, `Age`, `SibSp`, `Parch`, `Fare`, `FamilySize`): median imputation → `StandardScaler`
- **Categorical features** (`Sex`, `Embarked`, `IsAlone`, `HasCabin`): most-frequent imputation → `OneHotEncoder(handle_unknown="ignore")`

That is the leakage guard: no imputer, encoder or scaler ever sees a test-set statistic.

### 4. Model 1 — Logistic Regression

```python
LogisticRegression(max_iter=2000)
```

Chosen as the baseline because it is fast, interpretable, and well suited to a small dataset with mostly linear relationships. It also gives a clean reference point to judge whether a more complex model is actually earning its complexity.

### 5. Model 2 — Random Forest

```python
RandomForestClassifier(n_estimators=300, min_samples_leaf=2, random_state=42)
```

Chosen to capture non-linear interactions (for example between `Sex`, `Pclass` and `FamilySize`) that a linear model cannot represent, and to provide feature importances.

### 6. Evaluation

Both models are scored on the **same 179 held-out rows**.

![Confusion matrix](Confusion_Matrix.png)

![Final model result](Final_Model_result.png)

Accuracy alone is misleading on a dataset where only 38% of passengers survived, so precision, recall and F1 are reported alongside it. Full per-class `classification_report` output is in the notebook.

### 7. Feature importance

![Feature importance](Feature_importance.png)

From the Random Forest: `Fare` (0.185), `Sex` (0.182 female / 0.164 male), `Age` (0.161), `Pclass` (0.078), `FamilySize` (0.043), `HasCabin` (0.042).

These are associations the model learned, not causal claims — the model says "this group was more likely to survive", not "this caused survival".

---

## Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| **Logistic Regression** | **0.804** | **0.758** | **0.725** | **0.741** |
| Random Forest | 0.782 | 0.750 | 0.652 | 0.698 |

**Chosen model: Logistic Regression.** It had the highest F1 and beat Random Forest on all four metrics. On a dataset this small (891 rows, 10 features) the extra flexibility of a forest mostly bought variance, not signal.

Per-class breakdown (Logistic Regression):

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| Not Survived | 0.83 | 0.85 | 0.84 | 110 |
| Survived | 0.76 | 0.72 | 0.74 | 69 |

---

## Key findings

- **Sex** was the single strongest driver: 74.2% of women survived vs 18.9% of men.
- **Class** mattered almost as much: 63.0% survival in 1st class, 47.3% in 2nd, 24.2% in 3rd.
- **Family size** had a sweet spot: passengers travelling with 2–4 people survived at 55–72%, while solo travellers sat at 30% and large families (5+) below 20%.
- **Age** mattered mainly at the extremes: children survived at 58.0%, against ~38–39% for older groups.
- **Port of embarkation** tracked class closely: Cherbourg 55.4%, Queenstown 39.0%, Southampton 33.7%.

---

## Power BI dashboard

![Dashboard preview](Dashboard_photo.png)

The cleaned dataset (891 rows × 24 columns, exported as `titanic_powerbi.csv`) is loaded into Power BI for an interactive view of the same findings: survival rate overall and by class, sex and age group, passenger counts, and fare distribution.

Open `TitanicPowerBI.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) to explore it.

---

## How to run

1. Clone the repository
   ```bash
   git clone https://github.com/MohamedHamouda220/titanic-data-analysis.git
   cd titanic-data-analysis
   ```
2. Open `Titanic_Dataset_Project.ipynb` in Jupyter or [Google Colab](https://colab.research.google.com/)
3. Download `train.csv` from the [Kaggle competition page](https://www.kaggle.com/competitions/titanic/data) and place it next to the notebook
4. Run all cells — the notebook exports `titanic_powerbi.csv` at the end of the data-preparation section

---

## Tech stack

| Layer | Tools |
|---|---|
| Analysis | Python, pandas, NumPy |
| Modelling | scikit-learn (`Pipeline`, `ColumnTransformer`, `LogisticRegression`, `RandomForestClassifier`) |
| Evaluation | accuracy, precision, recall, F1, confusion matrix, classification report |
| Visualisation | Matplotlib, Seaborn, Power BI |
| Environment | Google Colab / Jupyter |

---

## Author

**Mohamed Hamouda**
[GitHub](https://github.com/MohamedHamouda220) · [LinkedIn](https://www.linkedin.com/in/mohammed-hamouda-394b6b416)
