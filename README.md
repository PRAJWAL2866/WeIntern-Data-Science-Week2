
# RetailPulse
### Intelligent Sales Analysis, Forecasting & Inventory Insights

**RetailPulse** is a Data Science project developed as part of the **WeIntern Pvt Ltd – Week 2 Internship Assignment**. It focuses on analysing retail transaction data, discovering business insights, and predicting daily sales using machine learning.

## Project Overview

The project follows three main stages:

1. **Data Cleaning and Preparation** – Handling missing values, duplicates, inconsistent records, and outliers.
2. **Exploratory Data Analysis (EDA)** – Analysing revenue trends, product performance, customer behaviour, and geographical sales.
3. **Sales Prediction** – Engineering time-based features, training regression models, and evaluating daily revenue predictions.

## Dataset

- **Source:** UCI Online Retail Dataset
- **Period:** December 2010 – December 2011
- **Original Records:** 541,909
- **Cleaned Records:** 536,641
- **Sales Analysis Records:** 524,878
- **Format:** Excel (.xlsx)

## Key Features

- Data quality assessment and preprocessing.
- Missing value and duplicate handling.
- Outlier detection using the IQR method.
- Revenue and customer analysis.
- Product, country, weekday, and hourly sales analysis.
- Statistical analysis and data visualizations.
- Daily revenue feature engineering.
- Regression modelling and hyperparameter tuning.
- Actual vs. predicted sales comparison.

## Machine Learning Models

The following regression models were developed and evaluated:

- Linear Regression
- Random Forest Regressor
- Tuned Random Forest Regressor using RandomizedSearchCV

### Model Performance

| Model | RMSE (£) | MAE (£) | R² |
|---|---:|---:|---:|
| Linear Regression | 25,210.31 | 15,968.70 | 0.3432 |
| Random Forest | 24,243.77 | 14,022.86 | 0.3926 |
| Tuned Random Forest | 25,094.48 | 14,909.55 | 0.3492 |

The original Random Forest achieved the best performance among the evaluated models.

## Key Business Insights

- November 2011 recorded the highest monthly revenue.
- The United Kingdom contributed approximately 84.6% of total revenue.
- Thursday recorded the highest weekday revenue.
- A small group of customers contributed significantly to overall revenue.
- Quantity showed a strong positive correlation with revenue.

## Technology Stack

- **Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Statistical Analysis:** SciPy
- **Environment:** Jupyter Notebook
- **Version Control:** Git and GitHub

## Project Structure

```text
RetailPulse/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── training & testing/
│
├── notebooks/
│
├── outputs/
│   ├── feature_importance/
│   ├── model_results/
│   └── visualizations/
│
├── reports/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation and Execution

**1. Clone the repository**

```bash
git clone <your-repository-url>
cd RetailPulse
```

**2. Create and activate a virtual environment**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open the notebook inside the `notebooks/` directory and execute the cells in order. Ensure the dataset path is correctly configured.

## Deliverables

- Data cleaning and preprocessing notebook.
- Cleaned and processed datasets.
- Data quality comparison and cleaning report.
- EDA visualizations and analysis.
- Training and testing datasets.
- Machine learning model evaluation.
- Feature importance and prediction results.
- Final project report in PDF format.

## Conclusion

RetailPulse demonstrates an end-to-end Data Science workflow, transforming raw retail transaction data into meaningful business insights and predictive outputs. It combines data preprocessing, statistical analysis, visualization, and machine learning to explore practical applications of retail analytics.

---

**Developed by:** Prajwal Phalke

**Project:** RetailPulse  
**Organization:** WeIntern Pvt Ltd  
**Assignment:** Week 2 – Data Science Internship  

