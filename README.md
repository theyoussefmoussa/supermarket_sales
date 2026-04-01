# Supermarket Sales — Exploratory Data Analysis

A structured Exploratory Data Analysis (EDA) on a 1,000-row supermarket sales dataset sourced from Kaggle. The goal is to uncover sales patterns, customer behavior, and product performance across three branches — and translate raw transactional data into clear, actionable business insights using Python.

---

## Project Structure

```
supermarket_sales/
│
├── graphs/                        # Exported visualizations
├── supermarket_sales_eda.ipynb    # Main analysis notebook
├── supermarket_sales.csv          # Raw dataset
├── .gitignore                     # Git ignore rules
└── README.md                      # Project documentation
```

---

## Dataset Overview

| Property | Details |
|---|---|
| **Rows** | 1,000 transactions |
| **Original Columns** | 17 |
| **Cleaned Columns** | 10 |
| **Time Period** | January 2019 – March 2019 |
| **Branches** | 3 cities — Yangon, Naypyitaw, Mandalay |

### Key Columns (after cleaning)

| Column | Type | Description |
|---|---|---|
| `City` | Categorical | Branch location (3 cities) |
| `Customer type` | Categorical | Member or Normal customer |
| `Gender` | Categorical | Customer gender |
| `Product line` | Categorical | Product category — 6 types |
| `Unit price` | Numeric | Price per unit (USD) |
| `Quantity` | Numeric | Number of units purchased |
| `Total` | Numeric | Final transaction value including tax |
| `Cost of Goods Sold` | Numeric | Direct production/purchase cost |
| `Payment` | Categorical | Cash, Credit card, or E-wallet |
| `Rating` | Numeric | Customer satisfaction score (1–10) |
| `Hour` | Numeric | Transaction hour — extracted from Time |

---

## 🔬 EDA Stages

### ✅ Stage 1 — Data Loading & Inspection

Performed an initial structural assessment of the dataset before any modifications:

- Inspected shape, dtypes, and missing values using `info()` and `describe()`
- Profiled all categorical columns with `value_counts()` to understand class distributions
- Identified data type mismatches (`Date`, `Time` stored as `object`)
- Flagged zero-variance and potentially redundant columns for further investigation

### ✅ Stage 2 — Data Cleaning

Applied systematic cleaning decisions, each backed by a logical or mathematical verification:

- **Renamed columns** for clarity — `cogs` → `Cost of Goods Sold`, standardized casing
- **No duplicates found** — verified with `df.duplicated()`
- **Fixed data types** — `Date` parsed to `datetime` and decomposed into `Year`, `Month`, `Day`; `Time` parsed once with `format='%H:%M'` and `Hour` extracted; all categorical columns cast to `category` dtype for memory efficiency
- **Dropped `Date` and `Time`** after feature extraction — no longer needed
- **Outlier detection** via IQR — flagged high-value rows in `Total`, `COGS`, and `Gross income`; confirmed as legitimate bulk transactions, retained intentionally
- **Removed 5 redundant columns** with documented justification:

| Dropped Column | Reason |
|---|---|
| `Tax 5%` | Byte-for-byte identical to `Gross income` |
| `Branch` | One-to-one mapping with `City` — fully redundant |
| `Gross income` | Mathematically derived: `Total − COGS` (verified with float tolerance `1e-10`) |
| `Invoice ID` | Unique row identifier — no analytical signal |
| `gross margin percentage` | Constant 4.76% across all rows — zero variance |

### 🔜 Stage 3 — Univariate Analysis *(upcoming)*

Planned: distribution analysis for numeric columns, frequency plots for categorical columns, and skewness/kurtosis assessment.

### 🔜 Stage 4 — Bivariate & Multivariate Analysis *(upcoming)*

Planned: correlation heatmap, sales breakdown by city/gender/product line, and time-of-day purchasing patterns.

### 🔜 Stage 5 — Business Insights & Recommendations *(upcoming)*

Planned: translate findings into concrete recommendations for branch managers and marketing teams.

---

## 💡 Key Findings So Far

| Finding | Detail |
|---|---|
| ✅ No missing data | All 1,000 rows are complete across all original columns |
| 🗑️ 5 columns removed | Eliminated through mathematical checks and logical deduction |
| 📈 Right-skewed transactions | A small number of high-value sales pull the mean above the median |
| 🏙️ 3 distinct markets | Each city operates independently — enables branch-level comparison |
| ⏰ Hour-level granularity | Hour extracted from Time for peak-hour analysis in upcoming stages |

---

## 🛠️ Tech Stack

| Library | Version | Purpose |
|---|---|---|
| `pandas` | 2.x | Data loading, cleaning, and manipulation |
| `numpy` | 1.x | Numerical operations and float tolerance checks |
| `matplotlib` | 3.x | Base plotting layer |
| `seaborn` | 0.13 | Statistical visualizations and boxplots |

---

## ▶️ How to Run

1. **Clone the repository**
```bash
git clone https://github.com/theyoussefmoussa/supermarket_sales.git
cd supermarket_sales
```

2. **Install dependencies**
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. **Launch the notebook**
```bash
jupyter notebook supermarket_sales_eda.ipynb
```

> ⚠️ Ensure `supermarket_sales.csv` is placed in the same directory as the notebook before running.

---

## 🗺️ Roadmap

- [x] Data Loading & Inspection
- [x] Data Cleaning
- [ ] Univariate Analysis
- [ ] Bivariate & Multivariate Analysis
- [ ] Business Insights & Recommendations

---

## 👤 Author

**Youssef Moussa**  
GitHub: [Youssef's Profile](https://github.com/theyoussefmoussa)  
LinkedIn: [Youssef's Profile](https://linkedin.com/in/theyoussefmoussa)