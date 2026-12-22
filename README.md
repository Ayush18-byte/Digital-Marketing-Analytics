# 📊 Data Acquisition & Marketing Funnel Optimization

**End-to-End Marketing Attribution, Funnel Analysis & Budget Reallocation Model**

Data Acquisition is a marketing analytics pipeline that processes 362,500 user interaction records across Meta Ads, Google Ads, and Influencer campaigns using Python and SQLite. It evaluates multi-stage funnel conversion efficiency, calculates Customer Acquisition Cost (CAC) and Return on Ad Spend (ROAS), models a budget-neutral spend reallocation strategy, and feeds an interactive Power BI dashboard.

---

## Architecture

```
Raw CSV Datasets (Q4 2025: Oct–Dec)
  ├─ user_interactions.csv  (362,500 rows, 14 cols)
  ├─ campaigns.csv          (campaign metadata)
  ├─ daily_ad_spend.csv     (daily spend logs)
  └─ funnel_stages_summary.csv
        │
        ▼
Python Ingestion & Validation (acqusistion.ipynb)
        │  pandas / numpy preprocessing, null & duplicate checks, datetime casting
        ▼
In-Memory SQLite Database (:memory:)
        │  Tables: user_interactions, marketing_budget
        │
        ├─ Funnel Conversion Queries (Click → Install → Trial → Paid)
        ├─ Channel & Sub-Channel Revenue Attribution
        ├─ Targeting Type Efficiency Analysis
        ├─ Monthly Trend, Device & City Breakdowns
        └─ Budget Optimization Model (25% Spend Shift Scenario)
                │
                ▼
        Power BI Dashboard (Data_acq.pbix)
                │
                ├─ Executive KPI Cards (Interactions, Paid Users, CAC, ROAS)
                ├─ Channel & Campaign Performance Charts
                └─ Pre-Shift vs. Post-Shift Budget Impact Comparison
```

---

## Project Structure

```
Digital-Marketing-Analytics/
├── README.md                        # Project documentation
├── acqusistion.ipynb                # Main Jupyter Notebook: ETL, SQL analytics & optimization
├── Data_acq.pbix                    # Power BI interactive dashboard report
├── campaigns.csv                    # Campaign metadata and reference details
├── daily_ad_spend.csv               # Daily marketing ad spend logs
├── funnel_stages_summary.csv        # Aggregated funnel stage summary
└── user_interactions.zip            # Compressed core dataset (362,500 rows, 14 columns)
```

---

## Analytics Pipeline

The pipeline runs inside `acqusistion.ipynb` using `pandas`, `numpy`, and an in-memory `sqlite3` database:

| Step | Component | Input → Output |
|---|---|---|
| 1 | `pandas.read_csv()` | `user_interactions.csv` → DataFrame (362,500 rows × 14 cols) |
| 2 | Data Validation | Null check (0 nulls), duplicate check (0 duplicates), `timestamp` → `datetime64[ns]` |
| 3 | `sqlite3` Ingestion | `user_interactions` & `marketing_budget` loaded into `:memory:` DB |
| 4 | SQL Funnel & KPI Queries | Aggregations by channel, sub-channel, campaign, targeting type, month, device, city |
| 5 | Budget Optimization Model | 25% (₹4,25,000) budget-neutral shift from Broad-Target → High-Intent Creator/Influencer |

**Why SQLite inside the notebook:** Loading the cleaned DataFrame into an in-memory SQLite database allows fast, readable SQL `GROUP BY` and funnel conversion queries without requiring an external database server.

---

## Key Findings & Results

### 1. Overall Funnel Performance (Q4 2025)

| Funnel Stage | Volume | Conversion Rate |
|---|---|---|
| **Ad Clicks (Interactions)** | 362,500 | 100.00% |
| **App Installs** | 54,375 | 15.00% *(Click → Install)* |
| **Trials Started** | 21,750 | 40.00% *(Install → Trial)* |
| **Paid Users** | 11,745 | 54.00% *(Trial → Paid)* |
| **Overall Funnel** | **11,745** | **3.24%** *(Click → Paid)* |

- **Total Revenue (`user_interactions`):** ₹1,23,36,126.00 *(ARPU: ₹1,050.33 per paid customer)*
- **Total Marketing Budget:** ₹41,20,000
- **Blended CAC:** ₹350.79
- **Baseline ROAS:** 2.99x *(2.80x on baseline attributed revenue of ₹1,15,36,000)*

### 2. Channel & Campaign Breakdown

| Campaign ID | Channel | Sub-Channel | Interactions | Installs | Trials | Paid Users | Revenue (INR) |
|---|---|---|---|---|---|---|---|
| `CMP_META_01` | Meta Ads | Instagram Feed/Reels | 145,000 | 18,850 | 7,778 | 4,200 | ₹29,35,800 |
| `CMP_META_02` | Meta Ads | Instagram Stories & Facebook | 72,500 | 12,325 | 7,027 | 3,795 | ₹24,85,725 |
| `CMP_GOOG_01` | Google Ads | Search (High-Intent Keywords) | 54,000 | 9,720 | 3,704 | 2,000 | ₹28,97,000 |
| `CMP_INFL_01` | Influencer | Tier-1 Tech & Creator Collabs | 47,500 | 8,260 | 1,945 | 1,050 | ₹31,50,000 |
| `CMP_GOOG_02` | Google Ads | Display & Discovery Network | 43,500 | 5,220 | 1,296 | 700 | ₹8,67,601 |

### 3. Targeting Type Efficiency

| Targeting Type | Interactions | Installs | Trials | Paid Users | Paid Conv. Rate | Revenue (INR) |
|---|---|---|---|---|---|---|
| **High-Intent Custom/LAL** | 72,500 | 12,325 | 7,027 | 3,795 | **5.23%** | ₹24,85,725 |
| **Intent-Based Search** | 54,000 | 9,720 | 3,704 | 2,000 | **3.70%** | ₹28,97,000 |
| **Broad-Target** | 188,500 | 24,070 | 9,074 | 4,900 | **2.60%** | ₹38,03,401 |
| **High-Intent Influencer** | 47,500 | 8,260 | 1,945 | 1,050 | **2.21%** | ₹31,50,000 |

### 4. Budget Optimization Impact (25% Shift Scenario)

Reallocating **₹4,25,000 (25%)** from underperforming **Broad-Target** spend into **High-Intent Creator / Influencer** spend keeps the total budget neutral at **₹41,20,000**:

| Portfolio Metric | Baseline (Pre-Shift) | Optimized (25% Shift) | Net Change / Impact |
|---|---|---|---|
| **Total Marketing Budget** | ₹41,20,000 | ₹41,20,000 | ₹0 *(Budget Neutral)* |
| **Broad-Target Spend** | ₹17,00,000 | ₹12,75,000 | -₹4,25,000 (-25.0%) |
| **High-Intent Creator / Influencer Spend** | ₹7,90,000 | ₹12,15,000 | +₹4,25,000 (+53.8%) |
| **Other Channels Spend** | ₹16,30,000 | ₹16,30,000 | ₹0 *(Unchanged)* |
| **Total Paid Customers Acquired** | 11,745 | 14,867 | **+3,122 (+26.6%)** |
| **Blended Portfolio CAC** | ₹350.79 | ₹277.12 | **-21.0% Reduction** |
| **Total Attributed Revenue** | ₹1,15,36,000 | ₹1,40,08,000 | **+₹24,72,000 Lift** |
| **Blended Portfolio ROAS** | 2.80x | 3.40x | **+0.60x Lift** |

---

## Prerequisites

- **Python 3.10+**
- **Jupyter Notebook** (or VS Code with Jupyter extension)
- **Power BI Desktop** (optional, required to open `Data_acq.pbix`)

---

## Setup & Run

### 1. Clone the repository
```bash
git clone https://github.com/Ayush18-byte/Digital-Marketing-Analytics.git
cd Digital-Marketing-Analytics
```

### 2. Extract the main dataset
Unzip `user_interactions.zip` in the same folder as `acqusistion.ipynb` so that `user_interactions.csv` is accessible to the notebook.

### 3. Install dependencies
```bash
pip install pandas numpy jupyter
```

### 4. Launch the notebook
```bash
jupyter notebook acqusistion.ipynb
```

Run all cells sequentially to load `user_interactions.csv`, populate the in-memory SQLite tables, execute all analytical queries, and print the final portfolio optimization summary.

---

## Dashboard

Open **`Data_acq.pbix`** in **Power BI Desktop** to explore:

- **KPI Summary:** Total interactions, paid customers, total revenue, blended CAC, and ROAS
- **Channel & Sub-Channel Breakdown:** Volume vs. conversion efficiency across Meta Ads, Google Ads, and Influencer campaigns
- **Device & City Performance:** Android (248,571 interactions) vs. iOS (113,929 interactions) and 8 major Indian cities (Delhi NCR, Bengaluru, Mumbai, Hyderabad, Pune, Chennai, Kolkata, Ahmedabad)
- **Monthly Trend:** Q4 2025 performance across October, November, and December 2025

---

## Troubleshooting

| Issue | Solution |
|---|---|
| `FileNotFoundError: 'user_interactions.csv'` | Unzip `user_interactions.zip` in the same directory as `acqusistion.ipynb` (or update the notebook to `pd.read_csv("user_interactions.zip")`) |
| `ModuleNotFoundError: No module named 'pandas'` | Run `pip install pandas numpy jupyter` inside your active Python environment |
| Power BI data source error on refresh | Update the CSV source paths in Power BI Desktop (*Transform data → Data source settings*) to match your local folder |

---

## Data Notes

- **Date Range:** October 1, 2025 – December 31, 2025 (Q4 2025)
- **Data Quality:** 362,500 records, 0 missing values, 0 duplicate `interaction_id` entries
- **Compression:** `user_interactions.csv` (~33 MB) is stored as `user_interactions.zip` in the repository to stay within GitHub's 25 MB web upload limit.
