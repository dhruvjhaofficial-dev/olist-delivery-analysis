# Olist E-commerce: How Late Deliveries Hurt Customer Satisfaction

An end-to-end analysis of ~100,000 orders from Olist, a Brazilian online marketplace, to answer one business question:

> **How much do late deliveries hurt Olist, and where should the operations team focus to reduce them?**

**Tools:** Python (pandas), SQL (DuckDB), Jupyter, Power BI (in progress)

---

## Key findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **Late orders average 2.3★ vs. 4.3★** for on-time orders, and satisfaction collapses once an order is more than 3 days late | 1–3 days late: 3.3★ · 4–7 days late: 2.1★ |
| 2 | **About 3% of sellers (97 of 2,970) account for half of all late orders** | Cumulative share of late orders by seller rank (SQL window functions) |
| 3 | **Northeast states are late 2–3× more often** than average; Rio de Janeiro has the largest *volume* of late orders | Alagoas 21.4% late vs. 6.8% overall · RJ: 12,350 orders, 12.1% late |
| 4 | **Product category barely affects lateness** (≈7–8% across the largest categories), so the problem is *where* orders go, not *what* is sold | Late rate by category vs. by state |
| 5 | **Lateness spiked in Nov 2017 and Feb–Mar 2018** | Nov 2017: 12.4% late on record volume (Black Friday) · Feb–Mar 2018: 14–19% late at normal volume, pointing to a logistics-side cause |
| 6 | **Office furniture has the lowest reviews (3.52★) despite normal lateness**; its complaints mention wrong or missing items almost twice as often (22% vs. 12%), describing partial shipments | Keyword theme analysis of review text |

**Recommendations**
1. Start a targeted programme with the ~100 sellers behind half of all late orders, judging them on **both** volume and late rate (several high-volume sellers are better than average).
2. Review carrier routes and delivery-date estimates for **Northeast states**, where late rates are highest.
3. Plan capacity ahead of **peak events** such as Black Friday.
4. For **office furniture**, fix fulfilment accuracy (multi-unit orders shipped incomplete), not delivery speed.

---

## Data

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle): 9 relational tables covering orders, items, customers, sellers, products, payments, reviews and geolocation, Sept 2016 – Oct 2018. Data files are not included in this repo; download them from Kaggle into `raw/`. Notebook outputs containing individual data records or review text are omitted; aggregate results remain visible.

```
                 customers
                     │ customer_id
                     ▼
reviews ──order_id──► ORDERS ◄──order_id── payments
                     ▲
                     │ order_id
               order_items ──product_id──► products ──category──► translation
                     │
                     └──seller_id──► sellers
```

---

## Project structure

```
olist-delivery-analysis/
├── raw/                          # 9 original CSVs from Kaggle (not committed)
├── clean/                        # outputs of the notebooks (not committed)
│   └── review_sample_for_ai.csv  # Generated validation sample (not committed)
├── notebooks/
│   ├── 01_exploration.ipynb      # first look at the data
│   ├── 02_cleaning.ipynb         # cleaning, delivery metrics, joins
│   ├── 03_sql_analysis.ipynb     # SQL analysis and key findings
│   ├── 04_review_themes.ipynb    # complaint themes from review text
│   └── 05_powerbi_export.ipynb   # data package for Power BI
├── images/
│   └── dashboard_mockup.png      # dashboard design mockup
├── requirements.txt
└── README.md
```

---

## Method

### 1. Data cleaning (`02_cleaning`)
- **Dates:** converted five text date columns to datetime.
- **Analysis window:** Sept–Dec 2016 and Sept–Oct 2018 are partial periods with only a handful of orders, so trends use **Jan 2017 – Aug 2018**.
- **Delivery metrics:** `days_late = delivered date − estimated date`. The delivery timestamp is normalized to midnight first, because the estimate has no time component; otherwise orders delivered *on* the promised day would count as late.
- **Data quality issues found and handled:**
  - 8 orders marked *delivered* with no delivery date were excluded from lateness metrics.
  - 551 orders had multiple reviews; only the most recent was kept, so no order counts twice.
  - `customer_id` is created per order; `customer_unique_id` identifies the real person and is used for customer-level analysis.
  - 623 products had no English category (610 uncategorized, 2 categories missing from the translation table), handled with a fallback: English → Portuguese → "unknown".
  - Column-name typos in the source (`lenght`) were corrected.
- **Join safety:** row counts were checked before and after every merge to rule out duplication.

### 2. SQL analysis (`03_sql_analysis`)
Standard SQL run with DuckDB directly on the cleaned files: aggregations with `CASE WHEN`, `GROUP BY` / `HAVING` (with minimum sample sizes to avoid small-group noise), joins across tables, CTEs, and window functions (`ROW_NUMBER`, running `SUM() OVER`) for the seller concentration analysis.

### 3. Review text analysis (`04_review_themes`)
41K Portuguese reviews were normalized (lower-cased, accents stripped) and tagged with five complaint themes using keyword rules: not received, late, wrong/missing item, damaged/quality, refund/support.
The rules' weaknesses were **measured, not assumed**:
- **No context:** 28% of 5★ reviews were flagged "late"; 89% of those were praise ("antes do prazo", *before the deadline*).
- **Low coverage:** 36% of negative reviews matched no theme.

---

## Dashboard (Power BI, in progress)

![Dashboard design mockup](images/dashboard_mockup.png)
*Design mockup of the planned dashboard, rendered with Python from the project data.*

The data is packaged for Power BI by `05_powerbi_export`: three tables (Orders, Items, Calendar) linked by `order_id` and date, plus a few simple measures:

```DAX
Delivered Orders = COUNTROWS(Orders)
Late Orders      = CALCULATE(COUNTROWS(Orders), Orders[is_late] = TRUE())
Late %           = DIVIDE([Late Orders], [Delivered Orders])
Avg Review       = AVERAGE(Orders[review_score])
```

---

## Limitations
- An order with items from several sellers counts as late for each of them (6,547 seller-orders vs. 6,534 late orders).
- Causes of the Feb–Mar 2018 spike can't be established from this data; holiday disruption is a hypothesis only.
- Keyword themes are an approximate baseline with measured weaknesses (see above).

## Future work
- Label the 200-review validation sample (manually or with an LLM) to measure keyword accuracy, and move to a context-aware classifier if accuracy is low.
- Add seller-to-customer distance (from the geolocation table) to test whether distance explains regional lateness.

---

## How to run
1. Download the dataset from Kaggle and place the 9 CSV files in `raw/` at the repository root. Create an empty `clean/` directory.
2. Install dependencies: `pip install -r requirements.txt`
3. Start Jupyter with `jupyter notebook` from the repository root and open the notebooks in `notebooks/`. Run them in order (`01` → `05`) with **Run → Run All Cells**. Each notebook reads from `raw/` or `clean/` and writes its outputs to `clean/`.
