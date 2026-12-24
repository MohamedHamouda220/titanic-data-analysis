# 🚢 Titanic Survival Prediction

An End-to-End Data Analysis and Machine Learning project that explores passenger survival patterns aboard the Titanic, builds predictive classification models, and presents interactive insights through a Power BI dashboard.

## 📌 Project Overview

The objective of this project is to analyze the Titanic dataset and predict passenger survival based on available passenger information.

The project combines Data Analysis, Exploratory Data Analysis, Feature Engineering, Machine Learning, and Data Visualization into one workflow.

## 🛠️ Tools & Technologies

- **Python** – Main programming language
- **Pandas & NumPy** – Data manipulation and preparation
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine Learning models and evaluation
- **Google Colab** – Development environment
- **Power BI** – Interactive dashboard development

## 📂 Project Structure

```text
Titanic-Survival-Prediction/
├── README.md
├── Titanic_Dataset_Project.ipynb
├── data/
│   └── train.csv
├── power-bi/
│   ├── Titanic_Dashboard.pbix
│   └── titanic_powerbi.csv
└── screenshots/
```

## 📊 1. Dataset Overview

The project uses the Titanic dataset from the Kaggle competition.

- **Total Records:** 891 passengers
- **Target Variable:** `Survived`
- **Features:** Passenger class, age, gender, family information, fare, and more.

![Dataset Overview](screenshots/01-dataset-overview.png)

## 🔍 2. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset, identify patterns, and investigate factors related to passenger survival.

The analysis includes:
- Survival distribution.
- Survival patterns by gender.
- Survival patterns by passenger class.
- Age and family-related analysis.
- Missing values and statistical summaries.

![Exploratory Data Analysis](screenshots/02-eda.png)

## ⚙️ 3. Data Cleaning & Feature Engineering

The dataset was prepared for analysis and modeling through missing value handling and feature engineering.

Additional features include:

- `AgeGroup`
- `FamilySize`
- `FamilyCategory`
- `IsAlone`
- `HasCabin`
- `FareGroup`

A separate dataset was also prepared for Power BI visualization.

## 📈 4. Power BI Dashboard

An interactive Power BI dashboard was developed to present the main insights from the Titanic dataset.

**Dashboard Highlights:**
- Total Passengers.
- Survived Passengers.
- Not Survived Passengers.
- Overall Survival Rate.
- Survival distribution by gender and passenger class.
- Survival analysis by age group, family category, and embarkation point.
- Interactive slicers for filtering the results.

![Power BI Dashboard](screenshots/03-power-bi-dashboard.png)

## 🤖 5. Machine Learning Models

Two classification models were implemented using Scikit-learn:

1. Logistic Regression
2. Random Forest

The Machine Learning workflow includes:

- Train/Test Split.
- Missing value imputation.
- Feature scaling.
- One-Hot Encoding.
- Model training and prediction using Scikit-learn Pipelines.

## 📊 6. Model Evaluation & Comparison

Both models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

### Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 80.4% | 75.8% | 72.5% | **74.1%** |
| Random Forest | 78.2% | 75.0% | 65.2% | 69.8% |

![Model Comparison](screenshots/04-model-comparison.png)

### Confusion Matrices

![Confusion Matrices](screenshots/05-confusion-matrix.png)

## 🏆 7. Feature Importance

Random Forest feature importance was used to understand which input features contributed most to the model's predictions.

The analysis highlighted:

- Fare
- Sex
- Age
- Passenger Class
- Family Size

![Feature Importance](screenshots/06-feature-importance.png)

## ✅ 8. Final Model Selection

**Logistic Regression** was selected as the final model because it achieved better performance across all four evaluation metrics, with an F1-Score of **74.1%**.

## 🚀 How to Run

1. Clone or download this repository.
2. Open `Titanic_Dataset_Project.ipynb` in Google Colab or Jupyter Notebook.
3. Upload the `train.csv` dataset.
4. Run the notebook cells in order.
5. Open the Power BI `.pbix` file to explore the dashboard.

## 📚 Dataset Source

[Kaggle – Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic)

---

**Project Focus:** Data Analysis | Machine Learning | Data Visualization
