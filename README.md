# Telco Customer Churn Analysis - EDA & Power BI Dashboard

A comprehensive exploratory data analysis and interactive Power BI dashboard for analyzing customer churn patterns in a telecommunications company.

## 📋 Project Overview

This project analyzes customer churn in a telecom company using a dataset containing information about customers who left the service in the last month. The analysis includes exploratory data analysis (EDA) using Python and an interactive Power BI dashboard for visualization and insights.

**Key Metric:** Understanding why customers churn and identifying patterns to develop retention strategies.

## 📊 Dataset

**File:** `Telco-Customer-Churn.csv`

**Size:** 7,043 customer records with 21 attributes

### Features Included:
- **Customer Demographics:** Gender, Age (Senior Citizen status), Partner, Dependents
- **Tenure & Services:** Tenure (months), Contract type, Internet Service type
- **Service Details:** Phone Service, Multiple Lines, Online Security, Online Backup, Device Protection, Tech Support, Streaming TV, Streaming Movies
- **Billing Information:** Monthly Charges, Total Charges, Paperless Billing, Payment Method
- **Target Variable:** Churn (Yes/No) - Customer left the service

### Data Characteristics:
- **Class Imbalance:** 73% customers retained, 27% customers churned
- **No Missing Values:** Clean dataset with minimal preprocessing needed
- **Tenure Range:** 1-72 months

## 🔍 Project Structure

```
ChurnAnalysisProject-PowerBI/
├── Churn Analysis - EDA.ipynb          # Main EDA notebook with Python analysis
├── Telco-Customer-Churn.csv            # Raw dataset
├── Telecom-Churn-Analysis-Dashboard.pbix # Interactive Power BI dashboard
├── README.md                           # This file
└── .git/                               # Version control
```

## 📈 Analysis Includes

### Exploratory Data Analysis (Python Notebook)

The Jupyter notebook performs comprehensive analysis covering:

1. **Data Loading & Overview**
   - Data shape and structure
   - Data types validation
   - Descriptive statistics

2. **Missing Data Analysis**
   - Identification of null values
   - Treatment strategy for missing records
   - Final dataset cleanup

3. **Data Cleaning & Preparation**
   - Type conversion (TotalCharges to numeric)
   - Removal of records with missing values (11 records, 0.15%)
   - Tenure grouping into 12-month bins (1-12, 13-24, 25-36, etc.)

4. **Target Variable Analysis**
   - Churn distribution (73% No, 27% Yes)
   - Class imbalance considerations

5. **Univariate Analysis**
   - Distribution of demographic features
   - Service adoption rates
   - Billing patterns

6. **Bivariate Analysis**
   - Churn rate by tenure groups
   - Churn rate by service type
   - Churn rate by contract type
   - Correlation between services and churn
   - Monthly charges vs. total charges analysis

7. **Key Insights**
   - Customers with shorter tenure have higher churn rates
   - Month-to-month contracts show higher churn
   - Lack of protective services correlates with higher churn
   - Senior citizens and customers without partners show different patterns

### Power BI Dashboard

**File:** `Telecom-Churn-Analysis-Dashboard.pbix`

Interactive dashboard featuring:
- KPI cards for overall churn metrics
- Churn distribution visualizations
- Demographic breakdowns
- Service adoption patterns
- Tenure and contract analysis
- Billing analysis
- Interactive filters for deep-dive analysis

## 🛠️ Technologies Used

### Data Analysis & Processing:
- **Python 3.x**
- **pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib** - Static visualizations
- **Seaborn** - Statistical data visualization
- **Jupyter Notebook** - Interactive analysis environment

### Business Intelligence:
- **Microsoft Power BI** - Interactive dashboards and reporting

## 📊 Key Findings

Based on the EDA analysis:

1. **Tenure Impact:** Customers with tenure < 12 months have significantly higher churn rates (~50%)
2. **Contract Type:** Month-to-month contracts correlate with 42% churn rate vs. 2% for long-term contracts
3. **Service Adoption:** Customers without protective services (security, backup, tech support) have higher churn
4. **Demographics:** Senior citizens show 25.5% churn vs. 25.9% for younger customers
5. **Billing:** No strong correlation between monthly charges and churn; total charges show tenure dependency

## 🚀 How to Use

### Running the EDA Notebook:
1. Ensure Python and required libraries are installed
2. Open `Churn Analysis - EDA.ipynb` in Jupyter Notebook
3. Run cells sequentially to perform the analysis
4. Modify filters and parameters as needed for custom analysis

### Viewing the Dashboard:
1. Open `Telecom-Churn-Analysis-Dashboard.pbix` in Power BI Desktop
2. Use interactive slicers to filter data
3. Hover over visualizations for detailed insights
4. Export reports as needed for presentations

## 💡 Business Use Cases

- **Customer Retention:** Identify high-risk churn segments
- **Service Optimization:** Determine which services reduce churn
- **Contract Strategy:** Understand impact of contract types on retention
- **Targeted Campaigns:** Create retention programs for at-risk customers
- **Revenue Protection:** Estimate revenue impact of churn

## 📝 Data Preprocessing Notes

- **Missing TotalCharges:** 11 records with null values were removed (0.15% of data)
- **Type Conversion:** TotalCharges converted from string to numeric
- **Tenure Binning:** Tenure grouped into 12-month intervals for clearer pattern analysis
- **No Scaling Applied:** Categories and counts used as-is for interpretability

## 🔗 Related Files

- **EDA Notebook:** `Churn Analysis - EDA.ipynb` (312 lines)
  - 70 cells (mixture of markdown and Python code)
  - Multiple visualizations and statistical analyses

## 📧 Contact & Information

**Project Owner:** Vishakha Singh  
**Repository:** ChurnAnalysisProject-PowerBI  
**Last Updated:** December 2025

---

**Disclaimer:** This analysis is based on the provided Telco Customer Churn dataset and is intended for educational and business intelligence purposes. Results should be validated with domain experts before implementing business decisions.
