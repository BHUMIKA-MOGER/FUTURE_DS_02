# 📊 Facebook Ad Campaign Performance Dashboard

This project provides a comprehensive analysis of advertising campaign performance data, identifying key metrics and combinations of features that drive conversions. The final output is an interactive, web-based dashboard created using **Google Looker Studio**.

***

## 1. Project Overview & Goal

The primary objective was to transform raw, corrupted Facebook ad performance data into actionable insights and a predictive model, ultimately visualizing the results to help optimize future ad spend.

### Key Deliverables:
* **Cleaned and Feature-Engineered Dataset:** A reliable dataset ready for analysis.
* **Key Performance Indicators (KPIs):** Calculation of essential metrics like **CTR (Click-Through Rate)** and **CPC (Cost Per Click)**.
* **Predictive Model:** A **Logistic Regression** model to predict the probability of a successful conversion.
* **Interactive Dashboard:** A Looker Studio dashboard visualizing campaign performance by age, gender, and campaign ID.

***

## 2. Data Preparation and Cleaning (Python/Excel)

The initial dataset (`data.csv`) contained significant corruption that required robust cleaning to ensure valid analysis.

### 2.1. Initial Data Issues
1.  **Missing Values:** $382$ missing values in the `total_conversion` and `approved_conversion` columns.
2.  **Data Corruption:** Values for `age`, `gender`, and `campaign_id` were misaligned (e.g., age ranges appearing in the campaign ID column).

### 2.2. Cleaning Strategy
1.  **Imputation:** Missing conversion values were imputed with **$0$** and converted to the integer type.
2.  **Filtering:** Rows containing invalid or corrupted data in the key categorical columns (`age`, `gender`, `campaign_id`) were dropped to retain only the **$761$** valid ad records.

### 2.3. Feature Engineering
Two critical performance metrics were calculated and added to the dataset:
* **Click-Through Rate (CTR):** $\text{CTR} = (\text{clicks} / \text{impressions}) \times 100$
* **Cost Per Click (CPC):** $\text{CPC} = \text{spent} / \text{clicks}$

***

## 3. Predictive Modeling (Logistic Regression)

A Logistic Regression model was trained to predict the probability of an ad record achieving **at least one approved conversion** (a binary outcome).

### Model Insights:

| Feature | Impact on Conversion Probability |
| :--- | :--- |
| **Spent** | **Strongest Positive Driver.** Higher spending is the most significant factor increasing the probability of a successful conversion. |
| **Age 45-49** | **Second Strongest Positive Driver.** This age group is statistically more likely to generate an approved conversion compared to the baseline group. |
| **Age 40-44** | High positive association with conversion. |

***

## 4. Dashboard Implementation (Looker Studio)

The final cleaned and engineered dataset was uploaded to **Google Sheets** and connected to **Looker Studio** to create the interactive dashboard.

### 4.1. Data Connection
* **Source:** Google Sheets (hosting the cleaned, feature-engineered data).
* **Calculated Fields:** Any metric definitions (like CTR or CPC) were verified or created directly within the Looker Studio data source.

### 4.2. Dashboard Components
The dashboard includes the following visualizations:

| Visualization Type | Dimension(s) | Metric(s) | Purpose |
| :--- | :--- | :--- | :--- |
| **Scorecards** | N/A | Total Spent, Overall CTR, Approved Conversions | Provides quick, high-level business performance summary. |
| **Bar Chart** | `campaign_id` | `approved_conversion` (Sum) | Compares the total conversion volume for campaigns 916, 936, and 1178. |
| **Time Series** | `reporting_start` (Date) | `spent`, `approved_conversion` | Tracks daily or weekly trends in spending and conversion success. |
| **Table/Pivot** | `age`, `gender` | `approved_conversion`, `spent` | Details performance segmentation to identify the most efficient demographics. |
| **Filter Controls** | `age`, `gender`, `campaign_id` | N/A | Enables interactive filtering of all charts by demographic and campaign. |

### Accessing the Dashboard
*(Please insert the actual link to your live Looker Studio report here)*
**Dashboard Link:** [Looker Studio Dashboard URL](Your_Dashboard_URL_Here)

***

## 5. Repository Structure
You want to add the `README.md` content again. Here it is in full markdown format.

# 📊 Facebook Ad Campaign Performance Dashboard

This project provides a comprehensive analysis of advertising campaign performance data, identifying key metrics and combinations of features that drive conversions. The final output is an interactive, web-based dashboard created using **Google Looker Studio**.

-----

## 1\. Project Overview & Goal

The primary objective was to transform raw, corrupted Facebook ad performance data into actionable insights and a predictive model, ultimately visualizing the results to help optimize future ad spend.

### Key Deliverables:

  * **Cleaned and Feature-Engineered Dataset:** A reliable dataset ready for analysis.
  * **Key Performance Indicators (KPIs):** Calculation of essential metrics like **CTR (Click-Through Rate)** and **CPC (Cost Per Click)**.
  * **Predictive Model:** A **Logistic Regression** model to predict the probability of a successful conversion.
  * **Interactive Dashboard:** A Looker Studio dashboard visualizing campaign performance by age, gender, and campaign ID.

-----

## 2\. Data Preparation and Cleaning (Python/Excel)

The initial dataset (`data.csv`) contained significant corruption that required robust cleaning to ensure valid analysis.

### 2.1. Initial Data Issues

1.  **Missing Values:** $382$ missing values in the `total_conversion` and `approved_conversion` columns.
2.  **Data Corruption:** Values for `age`, `gender`, and `campaign_id` were misaligned (e.g., age ranges appearing in the campaign ID column).

### 2.2. Cleaning Strategy

1.  **Imputation:** Missing conversion values were imputed with **$0$** and converted to the integer type.
2.  **Filtering:** Rows containing invalid or corrupted data in the key categorical columns (`age`, `gender`, `campaign_id`) were dropped to retain only the **$761$** valid ad records.

### 2.3. Feature Engineering

Two critical performance metrics were calculated and added to the dataset:

  * **Click-Through Rate (CTR):** $\text{CTR} = (\text{clicks} / \text{impressions}) \times 100$
  * **Cost Per Click (CPC):** $\text{CPC} = \text{spent} / \text{clicks}$

-----

## 3\. Predictive Modeling (Logistic Regression)

A Logistic Regression model was trained to predict the probability of an ad record achieving **at least one approved conversion** (a binary outcome).

### Model Insights:

| Feature | Impact on Conversion Probability |
| :--- | :--- |
| **Spent** | **Strongest Positive Driver.** Higher spending is the most significant factor increasing the probability of a successful conversion. |
| **Age 45-49** | **Second Strongest Positive Driver.** This age group is statistically more likely to generate an approved conversion compared to the baseline group. |
| **Age 40-44** | High positive association with conversion. |

-----

## 4\. Dashboard Implementation (Looker Studio)

The final cleaned and engineered dataset was uploaded to **Google Sheets** and connected to **Looker Studio** to create the interactive dashboard.

### 4.1. Data Connection

  * **Source:** Google Sheets (hosting the cleaned, feature-engineered data).
  * **Calculated Fields:** Any metric definitions (like CTR or CPC) were verified or created directly within the Looker Studio data source.

### 4.2. Dashboard Components

The dashboard includes the following visualizations:

| Visualization Type | Dimension(s) | Metric(s) | Purpose |
| :--- | :--- | :--- | :--- |
| **Scorecards** | N/A | Total Spent, Overall CTR, Approved Conversions | Provides quick, high-level business performance summary. |
| **Bar Chart** | `campaign_id` | `approved_conversion` (Sum) | Compares the total conversion volume for campaigns 916, 936, and 1178. |
| **Time Series** | `reporting_start` (Date) | `spent`, `approved_conversion` | Tracks daily or weekly trends in spending and conversion success. |
| **Table/Pivot** | `age`, `gender` | `approved_conversion`, `spent` | Details performance segmentation to identify the most efficient demographics. |
| **Filter Controls** | `age`, `gender`, `campaign_id` | N/A | Enables interactive filtering of all charts by demographic and campaign. |

### Accessing the Dashboard

*(Please insert the actual link to your live Looker Studio report here)*
**Dashboard Link:** [Looker Studio Dashboard URL](https://www.google.com/search?q=Your_Dashboard_URL_Here)

-----

## 5\. Repository Structure

```
.
├── data.csv                # Original, corrupted dataset
├── cleaned_data.csv        # Dataset after cleaning and imputation (e.g., 761 rows)
├── features_engineered_data.csv # Final dataset used for analysis (includes CTR/CPC)
├── analysis_script.py      # Python script containing the EDA and Logistic Regression model
└── README.md               # This documentation file
```
---
## ScreenShot
<img width="1188" height="865" alt="Looker studio" src="https://github.com/user-attachments/assets/a742c150-142a-461b-8e5d-a0470fb850bb" />
