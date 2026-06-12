# Bank Marketing Data Analysis

## Overview

This project performs an Exploratory Data Analysis (EDA) on a Bank Marketing dataset to understand customer characteristics and identify patterns related to term deposit subscriptions.

The analysis includes:

- Dataset inspection
- Missing value analysis
- Data type verification
- Statistical summaries
- Target variable distribution analysis
- Correlation analysis of numerical features
- Data visualization

---

## Dataset

The dataset contains information about bank customers and marketing campaigns.

### Features Include

- Customer demographics
- Contact information
- Campaign-related attributes
- Previous marketing outcomes
- Subscription status (target variable)

### Target Variable

`y`

- Yes → Customer subscribed to a term deposit
- No → Customer did not subscribe

---

## Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Structure

```text
bank-marketing-data-analysis/
│
├── bankmarketing.csv
├── Bank_Marketing_Inspection_test.ipynb
├── README.md
└── requirements.txt
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/bank-marketing-data-analysis.git
```

Move into the project folder:

```bash
cd bank-marketing-data-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Notebook

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
Bank_Marketing_Inspection_test.ipynb
```

Run all cells to reproduce the analysis.

---

## Analysis Performed

### 1. Data Inspection

- Dataset shape
- Missing values
- Data types
- General information

### 2. Descriptive Statistics

- Numerical summaries
- Categorical summaries

### 3. Target Variable Analysis

- Subscription distribution
- Class imbalance inspection

### 4. Correlation Analysis

- Correlation matrix
- Heatmap visualization

---

## Key Findings

- Most customers do not subscribe to term deposits.
- The dataset is imbalanced.
- Customer demographics and campaign-related features may influence subscription behavior.
- Additional feature engineering and predictive modeling can further improve insights.

---

## Future Improvements

- Data preprocessing
- Feature engineering
- Machine Learning models
- Model evaluation
- Customer segmentation
- Interactive dashboard development

---

## Author

Sai Varshith

B.Tech Computer Science and Engineering

GitHub: https://github.com/yourusername