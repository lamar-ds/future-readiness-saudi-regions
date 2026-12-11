# Future Readiness of Saudi Regions (2017–2025)

A data visualization project that compares the 13 regions of Saudi Arabia on three indicators related to Vision 2030: **internet access**, **education (student counts)** and **Saudi unemployment**. The project combines an exploratory data analysis in Python with interactive dashboards built in Tableau.

> **Course project** for DS3302 Data Visualization, Umm Al-Qura University. Group project; my part was the exploratory data analysis (EDA) and statistical verification of the numbers used in the report.

## Research questions
1. How did unemployment change across regions between 2017 and 2025?
2. Did the digital gap between regions narrow?
3. Is higher internet penetration associated with lower unemployment?
4. Which regions lag behind on the labor market?

## Data
- Source: [DataSaudi](https://datasaudi.sa) (official statistics from GASTAT and SAMA).
- Cleaned file: `data/Saudi_Future_Readiness_Tableau_Cleaned.xlsx` (sheet `Tableau_Master`).
- 13 regions × 9 years (2017–2025) = **117 records**, with no missing values or duplicates.
- Preparation: merged three tables by region and year, standardized region names, kept Saudi nationals only, excluded national totals, and averaged the four quarters of unemployment into a yearly value (unweighted mean).

| Field | Type |
|---|---|
| `Region_AR` | Categorical (geographic) |
| `Year` | Temporal |
| `Internet_Penetration_Pct` | Quantitative (%) |
| `Student_Count` | Quantitative (count) |
| `Saudi_Unemployment_Pct` | Quantitative (%) |

## Exploratory data analysis
Notebook: `notebooks/EDA_Saudi_Future_Readiness.ipynb` (Python, pandas, SciPy, matplotlib, seaborn). It covers data quality checks, descriptive statistics, outlier detection (IQR), correlations and trend checks, and verifies every number quoted in the report.

Key findings:
- Average internet penetration across regions rose from **92.1% to 99.6%**, and the gap between the highest and lowest region fell from **14.9 to 1.5 points**.
- Since 2020 no region has been below 95%, so internet access no longer separates regions.
- Unemployment fell in **12 of 13 regions**; Asir is the only region where it rose (8.7% to 11.1%).
- Internet and unemployment are negatively correlated overall (r ≈ −0.50), but only weakly within a single year (r ≈ −0.22). Both indicators improved over time, so this is a descriptive association, **not causation**.

## Dashboards (Tableau)
Workbook: `tableau_workbook.twbx`. Dashboards: labor market (map and bars), digital transformation (line chart and scatter plot), student distribution (treemap) and a multi-indicator heatmap, tied together in a Tableau story.

| Digital transformation | Labor market |
|---|---|
| ![Digital](images/digital_dashboard.png) | ![Labor](images/labor_dashboard.png) |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/EDA_Saudi_Future_Readiness.ipynb
```

## Limitations
- Only 13 regions, so statistical power is limited.
- "National" averages are unweighted means of the regions, not official population-weighted figures.
- Student count measures size, not quality of education; internet penetration measures access, not speed or quality.

## Tools
Python (pandas, SciPy, matplotlib, seaborn), Tableau, Excel.
