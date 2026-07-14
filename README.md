# 📊 Commercial Budget Intelligence — Marketing Mix Modeling & Budget Optimization

> **End-to-end Marketing Mix Model for a synthetic FMCG company operating across 4 zones in India.**  
> Quantifies channel ROI, models adstock & saturation effects, and optimizes ₹8.47Bn media budget allocation using Python and Power BI.

---

## 🗂️ Project Structure

```
├── data/
│   ├── fact_commercial_performance.csv   # 36,400 rows — weekly sales by product & region
│   ├── fact_marketing_spend.csv          # 7,280 rows — weekly spend by channel & region
│   ├── dim_products.csv                  # 50 products across 5 categories
│   ├── dim_regions.csv                   # 4 zones: North, South, East, West
│   └── dim_marketing_channels_meta.csv   # 10 channels with adstock half-life metadata
│
├── notebooks/
│   ├── 01_data_cleaning.py               # DQ fixes, master analytical table
│   ├── 02_eda.py                         # 10 EDA charts
│   ├── 03_mmm.py                         # Adstock + Hill saturation + OLS regression
│   └── 04_optimization.py               # ROI/mROI + SciPy budget optimizer + What-If
│
├── outputs/
│   ├── master_analytical_table.csv
│   ├── master_with_adstock.csv
│   ├── channel_contributions.csv
│   ├── channel_roi_summary.csv
│   ├── budget_optimization_results.csv
│   ├── whatif_simulation.csv
│   └── business_recommendations.csv
│
├── dashboard/
│   └── Commercial_Budget_Intelligence.pbix
│
└── README.md
```

---

## 🎯 Business Problem

A consumer FMCG company selling across **North, South, East, and West India** needed answers to three questions:

1. **Which channels are actually driving revenue?** — not just correlated, but causally attributed
2. **Are we overspending anywhere?** — identifying saturated channels with low marginal returns
3. **How should we split next quarter's budget?** — optimization under a fixed spend constraint

---

## 📦 Dataset Overview

| Table | Rows | Granularity |
|---|---|---|
| `fact_commercial_performance` | 36,400 | Week × Product × Region |
| `fact_marketing_spend` | 7,280 | Week × Channel × Region |
| `dim_products` | 50 | Product master |
| `dim_regions` | 4 | Zone master |
| `dim_marketing_channels` | 10 | Channel master |
| **Total** | **~43,744** | |

**Coverage:** January 2023 – June 2026 (182 weeks)  
**Channels:** Meta Ads, Google Search, YouTube, Blinkit, Instamart, TV National, TV Regional, Print, OOH, In-store BTL

**Intentional Data Quality Issues injected for realism:**
- 3% NULL clicks/impressions in digital channels (tracking script bugs)
- ~1.5% mixed-format spend values (`'INR 1,23,456'` strings)
- ~2% TV booking date lag (invoice booked in wrong month)
- IPL & Cricket World Cup CPM spikes as outliers

---

## 🔧 Tools & Technologies

| Layer | Tool |
|---|---|
| Data Generation | Python (Pandas, NumPy) |
| Data Cleaning | Python (Pandas) |
| EDA | Python (Matplotlib, Seaborn) |
| MMM Modeling | Python (Statsmodels, SciPy) |
| Budget Optimization | Python (SciPy — SLSQP) |
| Dashboard | Microsoft Power BI |

---

## 🧪 Methodology

### 1. Data Cleaning
- Fixed mixed-format `media_spend_inr` column
- Imputed NULL impressions/clicks (digital channels only) with channel median
- Flagged TV booking date lag rows
- Built master analytical table: 728 rows (182 weeks × 4 regions)

### 2. Adstock Transformation
Modeled the **carryover effect** of media spend using geometric decay:

```
Adstock_t = Spend_t + λ × Adstock_{t-1}
λ = 0.5 ^ (1 / halflife_weeks)
```

| Channel Type | Half-life |
|---|---|
| Digital (Meta, Google, Blinkit) | 1–2 weeks |
| YouTube | 2 weeks |
| TV National | 4 weeks |
| TV Regional | 3.5 weeks |
| Print | 3 weeks |
| OOH | 2.5 weeks |
| BTL | 2 weeks |

### 3. Hill Saturation Function
Modeled **diminishing returns** on media spend:

```
Saturation(x) = x^α / (x^α + K^α)
```

Fitted per channel using `scipy.optimize.curve_fit`.

### 4. MMM Regression (OLS)
```
log(Revenue) = β₀ + Σ βc × Saturated_Adstock_c + β_price × log(Price)
             + β_festive × IsFestive + β_ipl × IsIPL + β_trend × t + ε
```
- Model fit via `statsmodels.OLS`
- VIF checked for multicollinearity
- Channel contribution % extracted from coefficients

### 5. Budget Optimization
```
Maximize:    Σ αc × ln(1 + Spend_c / βc)
Subject to:  Σ Spend_c ≤ Budget_max
             Spend_c ≥ 0
```
Solved via `scipy.optimize.minimize` (SLSQP method).

---

## 📈 Key Results

| Metric | Value |
|---|---|
| Total Net Revenue (3.5 yrs) | ₹10.8Bn |
| Total Media Spend | ₹8.47Bn |
| Festive Revenue Share | 18.1% |
| YoY Revenue Growth | 42.3% |
| Simulated Revenue Uplift (optimizer) | +12–15% |

**Top findings:**
- TV National consumes ~35% of total spend but shows the **lowest marginal ROI** — saturated
- Google Search & Meta deliver **2–3x higher mROI** than traditional channels
- Festive weeks (Oct–Nov) drive **30–40% revenue uplift** vs non-festive weeks
- North zone contributes highest revenue; East zone is underpenetrated

---

## 📊 Power BI Dashboard

Three-page interactive dashboard:

| Page | Content |
|---|---|
| Revenue Intelligence | Weekly trend, zone performance, festive lift, seasonality index |
| Channel ROI Command Center | ROI/ROAS/mROI by channel, scatter plot, donut chart |
| Business Insights | Optimizer output, what-if simulation, strategic recommendations |

---

## 💡 Business Recommendations

1. **Reduce TV National spend by 15–20%** — channel is saturated; marginal returns near zero
2. **Increase Meta & Google budgets** — highest mROI; set ROAS floor of 2.5x
3. **Front-load 25% of annual budget in Sep–Nov** — festive season drives disproportionate returns; prioritize North & West zones for Diwali campaigns

---

## ▶️ How to Run

```bash
pip install pandas numpy matplotlib seaborn statsmodels scipy

python notebooks/01_data_cleaning.py
python notebooks/02_eda.py
python notebooks/03_mmm.py
python notebooks/04_optimization.py
```

All CSVs in `/outputs/` are then ready to load into Power BI.

---

## 📁 Output Files for Power BI

| File | Use |
|---|---|
| `master_analytical_table.csv` | Primary fact table for all revenue visuals |
| `channel_roi_summary.csv` | ROI, ROAS, mROI per channel |
| `channel_contributions.csv` | Revenue contribution % per channel |
| `budget_optimization_results.csv` | Current vs optimal spend per channel |
| `whatif_simulation.csv` | What-if scenario: TV → Digital shift |
| `business_recommendations.csv` | Strategic recommendations table |
