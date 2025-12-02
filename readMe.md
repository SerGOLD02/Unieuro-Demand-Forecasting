# Strategic Demand Forecasting & Assortment Optimization | Unieuro

## Executive Summary
This project presents an end-to-end Machine Learning solution designed to forecast monthly sell-out volumes for **Unieuro**, a leading European consumer electronics retailer.

Developed by **Sergio Golino**, this analysis addresses the complex challenge of inventory optimization in a market characterized by short product lifecycles, high volatility, and aggressive promotional pressure. The solution leverages **XGBoost** with **Optuna** hyperparameter tuning, integrating internal sales data with external technical specifications (GFK/Icecat) to outperform traditional statistical baselines.

---

## Business Context & Objectives
In the low-margin consumer electronics sector, inventory mismanagement leads to significant revenue loss—either through **Stock-outs** (lost sales opportunities) or **Overstocking** (increased holding costs and depreciation).

The primary goals of this project were:
1.  **Demand Forecasting:** Predict sell-out volumes for the upcoming fiscal year (2024) with high granularity (SKU-level).
2.  **Assortment Strategy:** Identify key technical features driving sales to inform purchasing decisions.
3.  **Lifecycle Analysis:** Model the decay curves of tech products to optimize exit strategies for obsolete items.

### Scope of Analysis
The project focuses on three distinct product categories, each presenting unique modeling challenges:
* **Smartphones:** High turnover, rapid obsolescence, strong dependency on new flagship launches.
* **Washing Machines:** Replacement-driven market, stable seasonality, heavily influenced by technical specs (load capacity, energy class).
* **Vacuum Cleaners:** Trend-driven category with high sensitivity to specific brands and form factors (robot vs. stick).

---

## Technical Architecture

### 1. Data Ingestion & Integration
The model ingests data from four distinct sources, creating a unified analytical dataset (2017–2023):
* **Sell-Out History (Time Series):** Monthly sales data per SKU.
* **Product Registry (Master Data):** Taxonomy, brand, and launch dates.
* **External Technical Intelligence (GFK/Icecat):** Enriched datasets containing granular specs (e.g., *Battery mAh*, *Screen Hz*, *RPM*, *Connectivity*).
* **Business Levers:** Pricing evolution (ASP vs. List Price) and promotional intensity (Flyer presence).

### 2. Advanced Feature Engineering
To capture complex temporal dynamics without relying solely on autoregression (which fails for new products), the following engineering strategies were applied:
* **Temporal Lags:** Creation of 12, 18, and 24-month lag features to capture annual seasonality and long-term trend shifts.
* **Lifecycle Modeling:** Calculation of "Months Since Launch" to explicitly model the "Novelty Effect" and subsequent sales decay.
* **Price Elasticity Proxies:** Features representing the delta between current price and launch price.
* **Categorical Encoding:** High-cardinality features (Brand, Category) were processed to be digestible by the gradient boosting algorithm.

### 3. Model Selection: XGBoost
While SARIMA was initially evaluated for baseline comparison, **XGBoost (Extreme Gradient Boosting)** was selected as the production model due to:
* **Handling of Missing Data:** Native capability to handle null values in technical specifications without aggressive imputation.
* **Non-Linearity:** Ability to model complex interactions (e.g., *High Price* + *Apple Brand* = High Sales, whereas *High Price* + *Unknown Brand* = Low Sales).
* **Feature Importance:** Interpretability of which drivers impact the forecast most.

### 4. Hyperparameter Optimization (Optuna)
Instead of standard GridSearch, the model utilized **Optuna** for Bayesian optimization of hyperparameters. This automated process tuned:
* `learning_rate` & `n_estimators` (Convergence speed)
* `max_depth` (Model complexity)
* `reg_alpha` & `reg_lambda` (L1/L2 Regularization to prevent overfitting)

---

## Data Privacy & NDA Notice
**IMPORTANT:** This repository contains the source code, methodology, and documentation. However, **the raw datasets (CSV files) are excluded** to comply with Non-Disclosure Agreements (NDA) and protect commercial secrets.

The code is structured to expect data in the `data/` directory. A structure file (`DATASET_STRUCTURE.txt`) is provided to explain the expected input schema for reproduction purposes by authorized personnel.

---

## Repository Structure

```text
Unieuro-Forecasting-Project/
│
├── notebooks/
│   └── UNIEURO_OFFICIAL.ipynb   # Main pipeline: ETL, EDA, Modeling, and Evaluation
│
├── reports/
│   └── Technical_Report.pdf     # Detailed PDF documentation of the business case
│
├── data/
│   ├── DATASET_STRUCTURE.txt    # Schema description of the private datasets
│   └── (Data files excluded due to NDA)
│
├── requirements.txt             # Exact environment reproduction dependencies
└── README.md                    # Project documentation

````
## Installation & Requirements
To reproduce the environment used for this analysis, please ensure you have the following package versions installed.

* **Python Version:** 3.9+

```bash
pip install -r requirements.txt
````

**requirements.txt content:**

```text
pandas==2.2.3
numpy==2.0.2
optuna==4.3.0
scikit-learn==1.5.2
xgboost==3.0.0
statsmodels==0.14.4
matplotlib==3.9.2
seaborn==0.13.2
plotly==6.0.1
joblib==1.4.2
```

-----

## Results & Performance

The XGBoost model demonstrated significant improvements over the historical average benchmark across all categories.

  * **Smartphones:** The model successfully identified "Hero Products" based on pre-launch specs and brand strength, reducing forecast error during launch windows.
  * **Washing Machines:** Achieved high stability ($R^2 > 0.5$) by effectively leveraging seasonality lags and energy efficiency attributes.
  * **Strategic Insight:** The analysis revealed that for vacuum cleaners, the "Flyer Presence" (Promo) feature had a significantly higher importance weight compared to technical specs, suggesting a marketing-driven rather than spec-driven demand.

-----

## Author

**Sergio Golino** - *Data Scientist & Project Lead*

Solely responsible for the design, development, and implementation of the forecasting pipeline, including data ingestion, feature engineering, model optimization, and business validation.

