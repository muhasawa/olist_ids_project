# Olist E-Commerce End-to-End Analytics & BI (Microsoft Fabric)

End-to-end data engineering, statistical analysis, semantic modeling, and executive business intelligence solution built on the Brazilian Olist E-Commerce dataset in **Microsoft Fabric** (Core Track + Business/Data Analyst Specialization Track).

## Key Findings & Business Impact
* **Delivery Delays Drive Rating Collapse:** Across **112,650 order items**, **7.99%** of orders arrive past promised delivery dates, causing a statistically significant **~1.72-star drop** in customer review scores ($p < 0.0001$).
* **High Churn Sensitivity:** Cohort analysis across **99,441 unique customers** shows a **~3% repeat purchase rate**, making first-order On-Time In-Full (**OTIF: 92.01%**) delivery critical to preserving repeat GMV.
* **Interactive What-If SLA Simulator:** Modeling a **25% reduction in late deliveries** lowers the late rate from **7.99% to 5.99%**, lifting average review scores by **+0.03–0.04 stars** and improving **NPS Proxy**.
* **Enterprise Performance:** Direct Lake semantic model (`olist_gold_model`) tuned to a **48.97 MiB** VertiPaq footprint, **17 ms** DAX query latency (100% SE cache), and **52.2% reduction** in Tabular Editor BPA warnings (`90 → 43`).

## Repository Structure
```text
olist_ids_project/
├── notebooks/
│   ├── notebook_01_silver_cleaning_and_data_quality.ipynb   # PySpark & Great Expectations Silver layer
│   ├── notebook_02_gold_star_schema.ipynb                   # Gold star schema (1 fact + 4 dimensions)
│   └── notebook_03_statistical_analysis.ipynb               # Hypothesis testing (Mann-Whitney U & OLS)
├── powerbi/
│   ├── Olist_Ecommerce_Analytics_Report.pbix                # Live-connected 4-page Power BI report
│   ├── Olist_Ecommerce_Analytics_Report.pdf                 # Static PDF export of all 4 report pages
│   └── semantic_model_definition/                           # Exported TMDL schema, DAX measures & RLS
├── docs/
│   ├── Decision_Memo.pdf                                    # 1-page executive decision memo
│   ├── Technical_Appendix.pdf                               # 2-page architecture & optimization appendix
│   └── Olist_ECommerce_Analytics_Executive_Presentation     # 14-slide executive presentation
├── screenshots/                                             # BPA Before/After, DAX Studio, RLS & report pages
├── requirements.txt                                         # Reproducible Python package dependencies
└── README.md                                                # pip install -r requirements.txt
