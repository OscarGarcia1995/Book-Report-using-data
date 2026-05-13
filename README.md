# 📚 Amazon Best-Selling Books — Data Analyst Dashboard

> A data analysis and visualization project exploring **210 Amazon best-seller titles** across 2023–2025, built with Python.

![Dashboard Preview](books_dashboard.png)

---

## 🗂 Project Overview

This project performs an end-to-end exploratory data analysis (EDA) on Amazon's best-selling books dataset. It covers data cleaning, feature engineering, statistical analysis, and a multi-panel dashboard built with Matplotlib, Seaborn, and Scikit-learn.

**Dataset:** `best_sellin_books_total.csv`  
**Records:** 210 books · 13 variables · 3 years (2023, 2024, 2025)

---

## 📊 Dashboard Panels

| Panel | Description |
|-------|-------------|
| **Key Metrics** | KPI cards — total books, avg rating, avg price, median reviews |
| **Genre Distribution** | Donut chart of top 10 genres by title count |
| **Avg Reviews by Genre** | Horizontal bar chart comparing audience engagement per genre |
| **Rating Distribution** | Histogram with mean & median overlays |
| **Rating vs Reviews** | Scatter plot with linear regression trend (colored by price) |
| **Price by Format** | Boxplot comparing Paperback, Hardcover, Board book pricing |
| **Top 10 Authors** | Bar chart of authors with the most best-seller titles |
| **Year Presence** | Donut chart — books appearing in 1, 2, or all 3 years |
| **Rating Heatmap** | Genre × Format avg rating matrix |
| **Reviews by Longevity** | Overlapping histograms by number of years on the list |

---

## 🔑 Key Findings

- **Fiction dominates** with 26% of all titles; Reading & Writing (18%) follows
- **Sarah J. Maas** leads with 10 best-seller titles — franchise-level dominance
- **64% of books** appear only once — high churn, low longevity
- **Rating vs. reviews correlation is negative (r = −0.41)** — higher-volume genres attract more reviews despite slightly lower ratings
- **Hardcover avg $13.10 vs Paperback $11.84** — surprisingly thin premium
- **66% of `Reading Age` values are missing** — largest data quality gap

---

## 🛠 Tech Stack

| Library | Usage |
|---------|-------|
| `pandas` | Data loading, cleaning, aggregation |
| `numpy` | Numerical operations, log transforms |
| `matplotlib` | Dashboard layout, all chart rendering |
| `seaborn` | Heatmap visualization |
| `scikit-learn` | Linear regression trend line |

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/amazon-books-dashboard.git
cd amazon-books-dashboard
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3. Add the dataset

Place `best_sellin_books_total.csv` in the root of the project directory.

### 4. Run the script

```bash
python books_dashboard.py
```

The dashboard will be saved as `books_dashboard.png` in the same folder.

---

## 📁 Project Structure

```
amazon-books-dashboard/
├── books_dashboard.py        # Main analysis & visualization script
├── best_sellin_books_total.csv  # Dataset (add manually)
├── books_dashboard.png       # Output dashboard image
└── README.md
```

---

## ⚠️ Data Quality Notes

- `Reading Age` is **66.2% missing** — excluded from analysis
- `price` and `Rating` columns required parsing (string → numeric)
- Yearly rank columns (`id_2023`, `id_2024`, `id_2025`) have partial coverage by design (not all books appear every year)

---

## 🔭 Potential Improvements

- [ ] Enrich missing `Reading Age` via ISBN/Open Library API
- [ ] Add **review velocity** tracking (reviews per day since publish)
- [ ] Build an interactive version with **Plotly Dash** or **Streamlit**
- [ ] Expand genre granularity — current categories are too broad
- [ ] Add publisher-level aggregation via ISBN linkage

---

## 📄 License

This project is for educational and analytical purposes. Dataset sourced from Amazon public listings.

---

*Built with Python · Analyzed with curiosity*
