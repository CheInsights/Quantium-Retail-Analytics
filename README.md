# Quantium Retail Analytics — Chip Category Analysis
### Forage Virtual Internship | Task 1: Data Preparation & Customer Analytics

![Python](https://img.shields.io/badge/Python-3.11-blue)
![pandas](https://img.shields.io/badge/pandas-2.0-green)
![seaborn](https://img.shields.io/badge/seaborn-0.12-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## Project Overview

This project forms part of the **Quantium Virtual Internship** 
hosted on Forage. As a data analyst on Quantium's retail 
analytics team, I was tasked with analysing chip purchasing 
behaviour for a supermarket client to inform their category 
strategy for the next 6 months.

The client — Julia, Category Manager for Chips — needed to 
understand who is buying chips, how much they are spending, 
and what drives those purchases across different customer segments.

---

## Key Business Questions

- Which customer segments spend the most on chips?
- What drives spending — number of customers or spend per person?
- Which brands and pack sizes are most popular?
- Are there statistically significant differences between segments?
- What strategic recommendations can we make to Julia?

---

## Key Findings

| Insight | Finding |
|---------|---------|
| Top segment by total sales | Older Families — Budget ($168,363) |
| Top segment by avg spend per customer | Older Families — Mainstream ($36.54) |
| Impulse buyers | Mainstream Young Singles pay $4.07/packet vs $3.83 average |
| Statistical significance | T-test confirms p < 0.001 |
| Top brand | Kettle ($390,240 — nearly 2x second place) |
| Top pack size | 175g ($485,437 in sales) |
| Seasonal insight | Christmas Eve = peak day, Christmas Day = zero sales |
| Data quality | 18,094 salsa rows removed from chips category |

---

## Strategic Recommendations

1. **Target Older Families** — highest value customers regardless 
   of budget tier. Run family-focused promotions and multipack deals.

2. **Capitalise on Mainstream Young Singles impulse buying** — 
   statistically proven to pay more per packet. Place Tyrrells, 
   Twisties and Kettle in high visibility locations.

3. **Maximise Kettle shelf space** — dominates category with 
   nearly double the sales of second-placed Doritos.

4. **Prioritise 175g packs** — clear category winner. Reduce 
   space for underperforming 70g and 90g sizes.

5. **Christmas strategy** — stock heavily leading up to Christmas 
   Eve. Plan for zero sales on Christmas Day.

---

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python 3.11 | Core programming language |
| pandas | Data cleaning and manipulation |
| matplotlib | Data visualisation |
| seaborn | Statistical charts |
| scipy | T-test statistical analysis |
| Jupyter Lab | Development environment |

---

## Project Structure

```
chips_project/
│
├── chips_analysis.ipynb      ← Main analysis notebook
│
├── data/
│   └── cleaned/              ← Cleaned datasets
│       ├── QVI_transaction_cleaned.csv
│       ├── QVI_merged.csv
│       └── QVI_final.csv
│
└── outputs/
    ├── charts/               ← All visualisations
    │   ├── sales_by_segment.png
    │   ├── segment_analysis.png
    │   ├── brand_sales.png
    │   ├── pack_size_sales.png
    │   ├── price_per_unit.png
    │   ├── daily_transactions.png
    │   └── monthly_trend.png
    │
    └── reports/
        └── chip_analysis_report.md
```

---

## How To Run

**1. Clone the repository:**
```bash
git clone https://github.com/CheInsights/Quantium-Retail-Analytics.git
cd Quantium-Retail-Analytics
```

**2. Install dependencies:**
```bash
pip install pandas numpy matplotlib seaborn scipy jupyterlab openpyxl
```

**3. Add raw data files to** `data/raw/`:
```
QVI_transaction_data.xlsx
QVI_purchase_behaviour.csv
```
Raw data not included in repo. Available via Quantium Forage simulation.

**4. Launch Jupyter:**
```bash
jupyter lab
```

**5. Run** `chips_analysis.ipynb` from top to bottom.

---

## Data Cleaning Summary

| Issue | Action |
|-------|--------|
| DATE stored as Excel serial number | Converted to datetime |
| Customer 226000 bought 200 packets twice | Removed as outlier |
| 18,094 salsa rows in chips category | Removed |
| 29 inconsistent brand names | Standardised to 21 clean brands |
| BRAND and PACK_SIZE not in dataset | Engineered from PROD_NAME |

---

## About

Built as part of the Quantium Data Analytics Virtual Internship 
on Forage. Analysis completed in Python.

**Connect:** [GitHub](https://github.com/CheInsights)
