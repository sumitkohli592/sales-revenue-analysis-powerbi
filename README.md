# Sales & Revenue Analysis — Stakeholder Q&A Report + Power BI Blueprint

End-to-end business analytics project on 42,000+ order records: a full data quality audit, business findings framed as a real stakeholder Q&A, and a Power BI implementation blueprint (data model, DAX measures, dashboard pages).

## 📌 Project Overview

Most portfolio projects show clean, ready-to-analyze data. Real business data isn't clean. This project starts with three raw exports — orders, products, and a customer file — and walks through the actual analyst workflow: audit the data first, answer business questions with evidence, then translate every answer into something a Power BI dashboard can show live.

## 🗂️ Repository Structure

```
├── data/
│   ├── orders_raw.csv          # 42,617 order records (2022–2025)
│   ├── products_raw.csv        # 38 products across 3 categories
│   └── customers_raw.csv       # Raw customer export (see Data Quality Notes below)
├── charts/
│   ├── yoy.png                 # Revenue & profit by year
│   ├── category.png            # Revenue by product category
│   └── discount.png            # Profit margin by discount band
├── reports/
│   └── Sales_Revenue_Analysis_Report.docx   # Full stakeholder Q&A report + Power BI blueprint
└── README.md
```

## 🔍 Data Quality Audit

Before any analysis, the raw files were audited and the following issues found and corrected:

| Issue | Where | Fix |
|---|---|---|
| Mixed date formats (`YYYY-MM-DD` and `DD/MM/YYYY` in the same column) | `orders_raw.csv` | Dual-format date parser |
| 50 exact duplicate `order_id` rows | `orders_raw.csv` | Deduplicated on `order_id` |
| ~450 blank Ship Mode values | `orders_raw.csv` | Flagged / imputed as "Not Specified" |
| ~656 blank Discount values | `orders_raw.csv` | Verified against business rule before imputing |
| 220 rows with negative quantity | `orders_raw.csv` | Split out as returns, excluded from gross sales |
| Pre-aggregated pivot export with no customer master fields | `customers_raw.csv` | Customer-level analysis rebuilt from `customer_id` in orders instead |

Full details and rationale are in the report.

## 📊 Key Findings

- **Flat growth:** Revenue held in a tight ₹71.5–73.2 Cr band across all four years (2022–2025) — no meaningful growth or decline.
- **Category performance:** Office Supplies leads on margin (23.78%), ahead of Furniture (21.83%) and Technology (21.14%) — the reverse of what's usually assumed.
- **Margin risk:** 5 of 38 products run near-zero margins (Smartphone X1 at 2.54%) despite high sales volume.
- **Discount threshold:** Orders discounted 30–50% run a **net -2.0% margin** — actively loss-making.
- **Customer concentration:** Low risk — top 20% of customers drive only ~32% of revenue.
- **Logistics anomaly:** "Same Day" shipping averages ~4 days — statistically identical to every other shipping mode, flagged as a data/process issue for Operations.

## 🛠️ Power BI Implementation

The full report includes:
- A star-schema data model (Orders fact table, Products dimension, Date table)
- DAX measures for revenue, profit margin, YoY growth, discount banding, and delivery time
- A 5-page dashboard blueprint (Executive Overview, Category & Product, Discount & Pricing, Customer View, Logistics)
- Incremental refresh and data-quality monitoring recommendations

📄 **[Read the full report](reports/Sales_Revenue_Analysis_Report.docx)**

## 🧰 Tools Used

`SQL Server` · `Power BI (DAX, Power Query)` · `Python (Pandas, Matplotlib)` · `Excel`

## 👤 Author

**Sumit Kohli** — Junior Data Analyst / MIS Executive
LinkedIn: *add your profile link here* · [GitHub](https://github.com/sumitkohli592)
