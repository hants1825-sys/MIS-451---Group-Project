# MIS-451---Group-Project
House Sales in King County, USA Dataset
🏡 King County House Price Prediction (Automated Valuation Model)
> **Course:** MIS 451 – Data Mining / Predictive Analytics | **Task:** Supervised Regression  
> **Best Model:** Random Forest Regressor ($R^2 = 0.8508$ | $\text{MAE} = \$73,489$ | $\text{RMSE} = \$150,270$)
---
🚀 End-to-End Pipeline at a Glance
```text
[1. Business Framing] ──▶ [2. Leak-Free 80/20 Split] ──▶ [3. EDA & Feature Eng.] ──▶ [4. 5-Fold CV Benchmark] ──▶ [5. Hold-Out Test & Insights]
   AVM Value Goals           17,290 Train / 4,323 Test       Age & Renovation Feats        4 Models Compared            RF Selected (R² = 0.8508)
```
Stage	Core Action	Key Highlight / Outcome
1. Framing	Defined real estate valuation risks & goals	Targeted overpricing/underpricing gaps for King County listings
2. Partitioning	Isolated 20% hold-out test set upfront	Prevented data leakage prior to EDA, scaling, and modeling
3. Exploration	Analyzed skew, drivers & engineered features	Created `house_age`, `was_renovated`, `years_since_renovation`; found `sqft_living` ($r=0.702$) & `grade` ($r=0.665$) as top drivers
4. Benchmarking	Trained & compared 4 regression models (5-Fold CV)	Random Forest ($\text{RMSE} \approx $126.5\text{k}$) beat MLP ($\approx $160.4\text{k}$), Decision Tree ($\approx $165.0\text{k}$), and Linear Regression ($\approx $199.2\text{k}$)
5. Evaluation	Scored best model once on unseen test data	Achieved $R^2 \approx 0.8508$ and $\text{MAE} \approx $73,489$; framed practical appraisal guardrails
---
📊 Dataset Overview
Source: King County House Sales Dataset (`kc_house_data.csv`, Kaggle)
Time Window: May 2014 – May 2015
Scale & Quality: 21,613 residential transactions across 21 initial columns (0 missing values, 0 duplicate rows)
Target Variable (`price`): Continuous sale price in USD ranging from $75,000 to $7,700,000 (median $450,000, right-skewed distribution with legitimate luxury properties retained)
Feature Categories:
Size & Layout: `sqft_living`, `sqft_lot`, `sqft_above`, `sqft_basement`, `bedrooms`, `bathrooms`, `floors`
Quality & Condition: `grade` (construction/design quality), `condition`
Amenities & History: `waterfront`, `view`, `yr_built`, `yr_renovated`
Location & Neighborhood: `lat`, `long`, `zipcode`, `sqft_living15`, `sqft_lot15`
---
👥 Team Members & Contributions
Member Name	Student ID	Role / Key Contributions
[Member 1 Name]	`[Student ID]`	Business Context, Problem Statement, Business Questions & Objectives (Sections 1–2)
[Member 2 Name]	`[Student ID]`	Data Description, Data Hygiene, Train/Test Partitioning & EDA (Sections 3–4)
[Member 3 Name]	`[Student ID]`	Feature Engineering, Preprocessing Pipeline & Model Training / 5-Fold CV (Section 5)
[Member 4 Name]	`[Student ID]`	Hold-Out Test Evaluation, Business Recommendations, Limitations & Report Integration (Sections 6–7)
(Replace the placeholders above with your group's actual names, student IDs, and exact responsibilities.)
---
📁 Repository Structure
```text
├── data/
│   └── kc_house_data.csv           # Raw King County housing dataset (21,613 rows × 21 cols)
├── notebooks/
│   └── MIS451_KingCounty_AVM.ipynb # End-to-end preprocessing, EDA, modeling & evaluation code
├── report/
│   └── MIS451_Group_Report.pdf     # Final project report
└── README.md                       # Project summary & documentation
```
