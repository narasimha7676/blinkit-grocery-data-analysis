# Blinkit Grocery Data Analysis

An exploratory data analysis of Blinkit grocery sales — examining product categories, outlet performance, fat-content mix, location tiers, and customer ratings across 8,500+ transactions.

## 📌 Project Overview

This project cleans, explores, and visualizes Blinkit grocery sales data to answer: **which products, outlet types, and locations drive the most sales — and where are the gaps?** It covers:

- Data cleaning (inconsistent categorical labels, missing values)
- KPI calculation (total sales, average sales, ratings)
- Sales breakdown by item type, fat content, outlet size, location tier, and outlet type
- Visualizations: donut charts, bar charts, clustered bar charts, line charts, and a funnel chart

## 🗂️ Repository Structure

```
Blinkit-Grocery-Analysis/
├── data/
│   └── BlinkIT_Grocery_Data.xlsx        # Source dataset (8,523 rows × 12 columns)
├── notebooks/
│   └── Blinkit_Analysis.ipynb           # Full analysis, cleaning & visualizations
├── presentation/
│   └── Blinkit_Analysis.pptx            # 3-slide summary deck
├── requirements.txt
├── .gitignore
├── ACKNOWLEDGMENTS.md
└── README.md
```

## 🧰 Tech Stack

Python · Jupyter Notebook · Pandas · NumPy · Matplotlib · Seaborn · Plotly · Excel

## 🧹 Data Cleaning

The raw dataset had two quality issues, both fixed in the notebook:

- **Inconsistent `Item Fat Content` labels** — `'LF'`, `'low fat'`, `'reg'` were standardized to `'Low Fat'` / `'Regular'`.
- **Missing `Item Weight`** — ~17% of rows (1,463 of 8,523) had no weight recorded. Rather than dropping them, missing values are imputed with the **mean weight for that Item Type**, preserving the full dataset for sales analysis.
- No duplicate rows were found.

## 🔑 Key Insights (computed from the cleaned dataset)

- **Total sales:** ₹12,01,681.49 across 8,523 items
- **Average sale per item:** ₹140.99 | **Average customer rating:** 3.97 / 5
- **Fat content mix:** Low Fat items drive **64.6%** of total sales vs. 35.4% for Regular — despite being a similar item count, low-fat products clearly outsell regular ones
- **Top-selling categories:** Fruits & Vegetables (₹1.78L) and Snack Foods (₹1.75L) lead, followed by Household (₹1.36L), Frozen Foods (₹1.19L), and Dairy (₹1.01L)
- **Outlet size:** Medium outlets generate the most sales (₹5.08L), ahead of Small (₹4.45L) and High (₹2.49L) — bigger isn't always better
- **Location tier:** Tier 3 cities lead in total sales (₹4.72L), narrowly ahead of Tier 2 (₹3.93L) and Tier 1 (₹3.36L) — smaller cities are the strongest revenue contributors
- **Outlet type:** Supermarket Type1 dominates with ₹7.88L in sales across 5,577 items (65% of all transactions), while Grocery Stores post the highest average rating (3.99)
- **10 outlets** span **16 item types**, established between **2011–2022**

> Ratings stay flat (~3.95–3.99) across every outlet type and size — suggesting customer satisfaction isn't what's driving the sales gap between formats; assortment, footfall, and location matter more.

## ▶️ How to Run

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS/Linux
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/Blinkit_Analysis.ipynb` and run the cells in order — it reads directly from `data/BlinkIT_Grocery_Data.xlsx` using a relative path, so no path edits are needed.

## 👤 Author

**Narasimha** — 23/CS/198, Delhi Technological University

## ⚠️ Disclaimer

This is an educational data-analysis project. The analysis is based on the included dataset and should not be treated as operational information from Blinkit.
