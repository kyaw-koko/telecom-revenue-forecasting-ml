# Telecom Revenue Forecasting & Customer Segmentation

An end-to-end machine learning pipeline developed for the **GCI World 2026 Final Assignment** (Matsuo-Iwasawa Laboratory, The University of Tokyo). This project forecasts customer average monthly revenue (`avgrev`), segments a 100,000+ telecom customer base into actionable value tiers, and outlines data-driven retention and marketing strategies.

---

## Project Overview

In the telecommunications industry, customer acquisition costs significantly exceed retention costs. This project transforms historical customer usage and demographic data into three core business capabilities:

- **Revenue Forecasting:** Predicting individual customer average monthly revenue (`avgrev`) using gradient boosting.
- **Value-Based Customer Segmentation:** Tiering customers into **Platinum, Gold, Silver, and Bronze** segments to optimize marketing spend and VIP support.
- **Early Churn Risk Detection:** Identifying behavioral indicators of declining usage before customers churn.

---

## Dataset

- **Scale:** 100,000+ customer records.
- **Structure:** Merged from two primary tables (`Client.csv` and `Record.csv`) on `Customer_ID`.
- **Key Features:** Usage metrics (minutes of use, call frequency, roaming), account tenure, billing details, and service subscriptions.

> **Note:** `Client.csv` is included in this repository. `Record.csv` is omitted due to GitHub's file size limits; place `Record.csv` in the root directory before running the notebook locally.

---

## Methodology & Model Performance

1. **Data Preprocessing & Leakage Prevention:** Merged client and usage datasets, imputed missing values, and removed target-leaking features to ensure realistic generalization.
2. **Model Training:** Trained a `HistGradientBoostingRegressor` on an 80/20 train-test split.
3. **Validation Results:**
   - **Test $R^2$ Score:** `0.8275`
   - **Train-Test Overfitting Gap:** `0.0446` (demonstrating strong model stability and generalization)

---

## Customer Segmentation Strategy

| Tier | Customer Share | Revenue Contribution & Strategic Focus |
| :--- | :--- | :--- |
| **Platinum** | Top 5% | Generates **20% of total revenue**; prioritized for VIP support and proactive retention. |
| **Gold** | Next 15% | High-value contributors targeted with loyalty programs and plan upgrades. |
| **Silver** | Next 30% | Mid-tier users targeted with family plans and cross-sell bundles. |
| **Bronze** | Bottom 50% | Served efficiently through automated, low-cost digital channels. |

---

## Projected Business Impact

Full methodology, visualizations, and financial projections are documented in [`report.pdf`](./report.pdf).

- **+15%** projected lift in monthly revenue
- **+5%** reduction in churn rate via early risk detection
- **-20%** reduction in marketing spend by replacing mass campaigns with tier-based targeting
- **~3x** estimated first-year Return on Investment (ROI)

---

## Tech Stack

- **Language:** Python 3.x
- **Environment:** Google Colab / Jupyter Notebook
- **Data Manipulation:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`
- **Machine Learning:** `scikit-learn` (`HistGradientBoostingRegressor`), `xgboost`

---

## Repository Structure

```text
├── Client.csv          # Customer demographic & account dataset
├── KyawZinOo.ipynb     # End-to-end EDA, preprocessing, modeling & segmentation notebook
├── report.pdf          # Executive business proposal & slide deck
└── README.md           # Project documentation
```

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/kyaw-koko/GCI-bag.git
   cd GCI-bag
   ```

2. **Install dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
   ```

3. **Run the notebook:**
   Open `KyawZinOo.ipynb` in Jupyter Notebook or Google Colab and run all cells.
