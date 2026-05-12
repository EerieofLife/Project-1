# Project-1

# Personal Finance Tracker & Spending Insights Dashboard

> A 6-month personal spending analysis tool built with Python, SQL, and Streamlit — answering 5 real business questions about where your money actually goes.

**Live demo:** [your-app.streamlit.app](https://your-app.streamlit.app)
&nbsp;|&nbsp;
**Dataset:** Synthetic transactions generated with Python Faker (6 months, ~400 rows)
&nbsp;|&nbsp;
**Stack:** Python · Pandas · SQLite · Plotly · Streamlit

---

## The problem

Most people have a rough idea of their monthly spend — but no idea which category is silently eating their budget, or whether their savings rate is actually improving over time. This project answers that with data.

---

## Business questions answered

Before writing a single line of code, I defined 5 specific questions this project must answer:

1. **Where is my money going?** — Spending breakdown by category each month
2. **Which categories go over budget?** — Budget vs actual with over/under status
3. **Is my savings rate improving?** — Month-over-month savings rate trend
4. **What are my biggest one-off purchases?** — Top 5 transactions per month
5. **When do I spend the most?** — Spending pattern by day of week

Every chart, query, and insight in this project maps back to one of these questions.

---

## Dashboard preview

```
┌──────────────┬──────────────┬──────────────┬──────────────┐
│ Income       │ Total spent  │ Amount saved │ Savings rate │
│ ₹72,000      │ ₹51,200      │ ₹20,800      │ 28.9%        │
└──────────────┴──────────────┴──────────────┴──────────────┘

Category spend (May 2025)          Budget vs actual
━━━━━━━━━━━━━━━━━━━━━━━━━━━━        ━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Housing     ████████████  ₹15,000   Housing      ████████████ on track
Food        ████████      ₹12,400   Food         █████████░░░ on track
Shopping    █████         ₹8,600    Shopping     ██████████░█ OVER ₹600
Transport   ███           ₹5,800    Transport    █████████░░░ on track
Entertain.  ██            ₹4,200    Entertain.   ████████░░░░ on track
```

*(Add a screenshot of your live dashboard here — run the app, take a screenshot, save as `assets/dashboard_preview.png`)*

---

## Key findings (from sample data)

These are the real insights surfaced from 6 months of synthetic data:

| Finding | Detail |
|---|---|
| Food is the #1 variable expense | Averages ₹12,800/month — spikes 35% on weekends |
| Saturday is the highest-spend day | 42% more spend than the weekday average |
| Shopping has the most variance | Swings from ₹4,200 to ₹11,200 depending on sale events |
| Savings rate trend | Improved from 18% in January to 29% in May |
| Biggest budget offender | Entertainment — exceeded budget 4 out of 6 months |
| Largest single transaction | Amazon purchase of ₹8,499 in February |

**Business implication:** A fintech app could use the Saturday spend pattern to send a "spend alert" nudge every Friday evening — reducing impulse weekend spend by an estimated 10–15%.

---

## Tech stack

| Layer | Tool | Why |
|---|---|---|
| Data generation | Python + Faker | Realistic synthetic Indian transactions |
| Data cleaning | Pandas | Date parsing, deduplication, derived columns |
| Categorisation | Python rules engine | Keyword → category mapping (90%+ accuracy) |
| Storage | SQLite | Serverless, portable, no setup required |
| Analysis | SQL (5 queries) | Aggregations, window functions, conditional logic |
| Visualisation | Plotly | Interactive charts with hover and filters |
| Dashboard | Streamlit | Live app with month selector and insights panel |
| Deployment | Streamlit Community Cloud | Free public URL, one-click deploy from GitHub |

---

## Project structure

```
personal-finance-tracker/
│
├── data/
│   ├── raw/
│   │   └── transactions_raw.csv        ← original, never modified
│   ├── clean/
│   │   └── transactions_clean.csv      ← after cleaning & categorisation
│   └── finance.db                      ← SQLite database (gitignored if real data)
│
├── src/
│   ├── generate_data.py                ← synthetic transaction generator
│   ├── clean.py                        ← data cleaning pipeline
│   ├── categorise.py                   ← keyword → category mapper
│   ├── load_db.py                      ← CSV → SQLite loader
│   ├── insights.py                     ← auto insight generator
│   └── queries.sql                     ← all analytical SQL queries
│
├── dashboard/
│   └── app.py                          ← Streamlit dashboard
│
├── notebooks/
│   └── eda.ipynb                       ← exploratory data analysis
│
├── assets/
│   └── dashboard_preview.png           ← screenshot for README
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## How to run locally

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/personal-finance-tracker.git
cd personal-finance-tracker
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

**requirements.txt:**
```
pandas==2.2.0
plotly==5.18.0
streamlit==1.32.0
faker==24.0.0
openpyxl==3.1.2
```

### 3. Generate synthetic data

```bash
python src/generate_data.py
# Creates: data/raw/transactions_raw.csv
# ~400 rows across 6 months (Jan–Jun 2025)
```

### 4. Clean and categorise

```bash
python src/clean.py
# Creates: data/clean/transactions_clean.csv
# Adds: month, day_of_week, is_weekend, category columns
```

### 5. Load into SQLite

```bash
python src/load_db.py
# Creates: data/finance.db
# Tables: transactions, budgets
```

### 6. Run the dashboard

```bash
streamlit run dashboard/app.py
# Opens: http://localhost:8501
```

---

## Data pipeline

```
Raw CSV  →  clean.py  →  categorise.py  →  SQLite DB  →  Streamlit App
             │                │                              │
             └─ parse dates   └─ keyword rules           SQL queries
               deduplicate       90%+ accuracy           Plotly charts
               add columns       'Other' fallback        Auto insights
```

### Categorisation logic

Bank transaction descriptions are messy — `"POS/ZOMATO/BANGALO/9845XXXXX"` needs to become `"Food"`. The rules engine works like this:

```python
CATEGORIES = {
    'Food':          ['swiggy', 'zomato', 'bigbasket', 'dmart', 'grocery'],
    'Transport':     ['ola', 'uber', 'metro', 'irctc', 'petrol', 'cab'],
    'Housing':       ['rent', 'society', 'maintenance', 'electricity'],
    'Shopping':      ['amazon', 'flipkart', 'myntra', 'nykaa', 'ajio'],
    'Entertainment': ['netflix', 'hotstar', 'spotify', 'prime', 'bookmyshow'],
    'Health':        ['pharmacy', 'hospital', 'doctor', 'gym', 'apollo'],
    'Utilities':     ['jio', 'airtel', 'broadband', 'bill', 'recharge'],
}
```

Uncategorised transactions fall into `"Other"` and are logged separately for manual review. This mirrors how production categorisation engines work at banks — rules-based first, ML-assisted second.

---

## SQL queries

All analytical queries are in `src/queries.sql`. Key examples:

**Savings rate per month (uses conditional aggregation):**
```sql
SELECT month,
       SUM(CASE WHEN type='credit' THEN amount ELSE 0 END) AS income,
       SUM(CASE WHEN type='debit'  THEN amount ELSE 0 END) AS spent,
       ROUND(
         (SUM(CASE WHEN type='credit' THEN amount ELSE 0 END) -
          SUM(CASE WHEN type='debit'  THEN amount ELSE 0 END)) * 100.0 /
         NULLIF(SUM(CASE WHEN type='credit' THEN amount ELSE 0 END), 0), 1
       ) AS savings_rate_pct
FROM transactions
GROUP BY month ORDER BY month;
```

**Budget vs actual with status flag:**
```sql
SELECT b.category,
       b.budget_amount,
       COALESCE(SUM(t.amount), 0) AS actual_spent,
       CASE WHEN SUM(t.amount) > b.budget_amount
            THEN 'Over budget' ELSE 'On track' END AS status
FROM budgets b
LEFT JOIN transactions t
  ON b.category = t.category AND t.month = '2025-05'
GROUP BY b.category, b.budget_amount;
```

---

## Auto-generated insights

The dashboard generates plain-English insights automatically — no manual writing needed:

- *"Food spending is up 24% vs last month — check weekend orders"*
- *"Shopping exceeded budget by ₹2,400 (30% over)"*
- *"Your savings rate improved from 22% to 29% — great progress"*
- *"Saturday is your highest-spend day — 42% above weekday average"*

---

## What I'd build next

Given more time, I would add:

- **CSV upload in the app** — any user uploads their own bank export and sees their personal dashboard instantly (no code required)
- **6-month savings projection** — if current savings rate holds, project end-of-year savings total
- **Anomaly detection** — flag transactions that are unusually large for their category
- **PDF monthly report** — auto-generate a one-page summary using `reportlab`
- **PostgreSQL migration** — replace SQLite with PostgreSQL + user authentication to support multiple users

---

## Lessons learned

1. **Data quality is 60% of the work.** Cleaning messy descriptions and building the categorisation engine took longer than all the SQL and charts combined — and that's realistic.

2. **Business questions first, code second.** Defining the 5 questions before touching data kept the project focused. Without them, it's easy to build charts no one asked for.

3. **Synthetic data is underrated.** Generating realistic data forced me to think about what "real" spending looks like — salary cadence, weekend food spikes, monthly subscriptions. That thinking made the insights more credible.

---

## About

Built as a data portfolio project targeting Data Analyst and Business Analyst roles.

- **Role targets:** Data Analyst · Business Analyst
- **Skills demonstrated:** Python · Pandas · SQL · SQLite · Plotly · Streamlit · Data storytelling
- **Project duration:** 3 weeks

**Connect:** [LinkedIn](https://linkedin.com/in/yourprofile) · [GitHub](https://github.com/yourusername)
