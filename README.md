#  📊 Financial Statement Modelling & Ratio Analysis using Python

An end-to-end financial statement analysis project that transforms raw financial statements into actionable business insights using Python.

The project covers financial data collection, preprocessing, ratio analysis, visualisation, and business interpretation using Apple's publicly available financial statements.

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualisation-green)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)


---


## Project Overview

Financial statement analysis is one of the most important tools used by investors, analysts, and corporate managers to evaluate a company's financial performance.

This project demonstrates a complete financial statement analysis workflow using Python. Financial data is collected, cleaned, transformed into financial metrics, analysed using key financial ratios, visualised through professional charts, and interpreted to generate business insights and strategic recommendations.

The project is fully reproducible and organised into five structured Jupyter notebooks.

## Business Problem

Financial statements contain a large amount of accounting information that is often difficult to interpret directly.

The objective of this project is to convert raw accounting data into meaningful financial indicators that support informed business decision-making.

## Project Objectives

- Collect financial statements using Python
- Clean and organise accounting data
- Construct financial metrics
- Calculate key financial ratios
- Visualise financial performance
- Interpret business performance
- Generate strategic recommendations

## Project Workflow

```text
Financial Statements
        │
        ▼
Data Collection
        │
        ▼
Data Cleaning & Preparation
        │
        ▼
Financial Metrics Construction
        │
        ▼
Financial Ratio Analysis
        │
        ▼
Data Visualization
        │
        ▼
Business Insights
        │
        ▼
Strategic Recommendations
```

##  Table of Contents

- Project Structure
- Technology Stack
- Dataset Information
- Notebook Overview
- Financial Ratios Analysed
- Project Outputs
- Key Business Insights
- Strategic Recommendations
- Installation
- Usage
- Future Improvements
- Author

## Project Structure

```text
Financial-Statement-Modelling/
│
├── data/
│   ├── raw/
│   │   ├── balance_sheet.csv
│   │   ├── cash_flow_statement.csv
│   │   └── income_statement.csv
│   │
│   └── processed/
│       ├── balance_sheet_clean.csv
│       ├── cash_flow_statement_clean.csv
│       ├── income_statement_clean.csv
│       ├── financial_ratio_summary.csv
│       └── financial_ratios.csv
│
├── figures/
│   ├── profitability_ratio_trends.png
│   ├── liquidity_ratio_trends.png
│   ├── leverage_ratio_trends.png
│   ├── efficiency_ratio_trend.png
│   ├── cash_flow_ratio_trends.png
│   └── return_on_assets_trend.png
│
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_financial_ratio_analysis.ipynb
│   ├── 04_visualization.ipynb
│   └── 05_business_insights.ipynb
│
├── requirements.txt
├── README.md
├── .gitignore
```
## 🛠 Technology Stack

| Category | Tools |
|----------|-------|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Financial Analysis | Financial Ratio Analysis |
| Data Visualisation | Matplotlib |
| Development Environment | Jupyter Notebook, VS Code |
| Version Control | Git & GitHub |

##  Project Highlights

- End-to-end financial statement analysis workflow
- Automated financial ratio calculations using Python
- Professional financial data visualisations
- Business-oriented financial performance evaluation
- Strategic recommendations based on quantitative analysis
- Fully reproducible Jupyter Notebook project


##  Dataset Information

The analysis uses publicly available annual financial statements of Apple Inc.

### Financial Statements Used

- Income Statement
- Balance Sheet
- Cash Flow Statement

### Reporting Period

| Fiscal Year |
|-------------|
| 2022 |
| 2023 |
| 2024 |
| 2025 |

The raw statements are stored in the **data/raw** directory, while processed financial metrics and calculated ratios are stored in **data/processed**.

##  Notebook Overview

| Notebook | Description |
|----------|-------------|
| Notebook 01 | Financial data collection and storage |
| Notebook 02 | Data cleaning and preparation |
| Notebook 03 | Financial ratio calculations |
| Notebook 04 | Financial ratio visualisations |
| Notebook 05 | Business insights and strategic recommendations |

##  Financial Ratios Analysed

The project evaluates Apple's financial performance using five major categories of financial ratios.

### Profitability

- Gross Profit Margin
- Operating Margin
- Net Profit Margin
- Return on Assets (ROA)

### Liquidity

- Current Ratio
- Cash Ratio

### Leverage

- Debt-to-Assets Ratio
- Debt-to-Equity Ratio

### Efficiency

- Asset Turnover Ratio

### Cash Flow

- Operating Cash Flow Ratio
- Free Cash Flow Margin
- Capital Expenditure Ratio

##  Project Outputs

The project generates:

- Financial metrics dataset
- Financial ratios dataset
- Six professional financial ratio visualisations
- Business insights and recommendations

### Sample Visualisation

![Profitability Ratio Trends](figures/profitability_ratio_trends.png)


##  Key Business Insights

The financial ratio analysis highlights several important observations regarding Apple's financial performance.

### Profitability

- Gross profit margin improved steadily over the reporting period.
- Operating margin remained consistently above 30%.
- Net profit margin recovered strongly during the latest fiscal year.

---

### Liquidity

- Current ratio remained below 1, reflecting Apple's efficient working capital strategy.
- Cash ratio remained stable despite continued investments.

---

### Leverage

- Debt-to-assets ratio gradually declined.
- Debt-to-equity ratio decreased significantly, indicating strengthening financial stability.

---

### Efficiency

- Asset turnover remained consistently above 1, demonstrating efficient utilisation of assets.

---

### Cash Flow

- Operating cash flow remained strong throughout the analysis period.
- Free cash flow generation remained healthy.
- Capital expenditure represented only a small portion of operating cash flow.

##  Strategic Recommendations

Based on the financial analysis, several strategic recommendations can be made.

- Continue maintaining high operating efficiency.
- Preserve strong free cash flow generation.
- Continue reducing financial leverage where appropriate.
- Maintain disciplined capital expenditure.
- Continue investing in innovation while preserving profitability.
- Sustain shareholder value through efficient capital allocation.

## ⚙ Installation

Clone the repository.

```bash
git clone https://github.com/Himanshu245-code/Financial-Statement-Modelling.git
```

Navigate to the project folder.

```bash
cd Financial-Statement-Modelling
```

Install the required packages.

```bash
pip install -r requirements.txt
```

## ▶ Usage

Run the notebooks sequentially.

1. Notebook 01 – Data Collection
2. Notebook 02 – Data Cleaning
3. Notebook 03 – Financial Ratio Analysis
4. Notebook 04 – Data Visualisation
5. Notebook 05 – Business Insights

Each notebook is independent but should be executed in sequence for complete reproducibility.

##  Future Improvements

Potential enhancements include:

- Interactive Power BI dashboard
- Streamlit web application
- Multi-company comparison
- Quarterly financial analysis
- Automated financial statement extraction
- Predictive financial modelling

## 👤 Author

**Himanshu Prakash**

Master's in Applied Quantitative Finance

Python | Financial Analysis | Data Analytics | Financial Modelling