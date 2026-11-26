# 🎬 Movie Industry Analysis (Power BI)

An end-to-end Power BI project analysing **7,643 films released between 1980 and 2019** to understand what drives box-office success: genre, studio, budget, ratings and talent.

> **Status:** 🚧 In progress. Data cleaning, data model and DAX measures are complete. The dashboard pages are being built next.

---

## 📌 Business Questions

1. Which genres give the best **return on budget**, not just the biggest gross?
2. Does spending more lead to higher profit, or does ROI drop at high budgets?
3. Which studios are **consistently** profitable?
4. Do audience scores relate to box-office success?
5. How have budgets, grosses and genre mix changed from 1980 to 2019?
6. Which directors and stars are linked with the highest-grossing films?

---

## 🗂️ Dataset

- **Source:** [Movie Industry dataset on Kaggle](https://www.kaggle.com/datasets/danielgrijalvas/movies), saved in [`data/movies.csv`](data/movies.csv)
- **Size:** 7,668 rows × 15 columns (name, rating, genre, year, released, score, votes, director, writer, star, country, budget, gross, company, runtime)
- **Gross** is worldwide box office in nominal US dollars (not inflation-adjusted).

---

## 🧹 Data Cleaning (Power Query)

| Issue found | How it was handled |
|---|---|
| 2020 has only 25 films (data ends mid-year) | Removed 2020 so trends aren't distorted, leaving **7,643 films** |
| Budget missing for ~28% of films, gross for ~2% | Kept all rows, and added a **Has Financials** flag so profit/ROI only use the 5,428 films with both values |
| `released` mixed date and country, e.g. "June 13, 1980 (United States)" | Split into **Release Date** (parsed with en-US locale) and **Release Country** |
| Rating had "Unrated", "Not Rated" and blanks | Merged into a single **Not Rated** value |
| 19 genres, 11 of them with fewer than 50 films | Grouped the small ones into **Other**, giving a 9-value **Genre Group** |
| Blank writer, star, country, company | Replaced with **Unknown** so slicers have no blank entries |
| No way to compare budget sizes | Added a **Budget Band** column (Under $10M, $10M–$40M, $40M–$100M, $100M+) |
| No unique key | Added a **MovieID** index |

Data quality was checked with Power Query's column quality and distribution profiling on the **entire dataset** (0% errors after cleaning).

---

## 🧱 Data Model (Star Schema)

One fact table, **Movies**, surrounded by six dimension tables, all joined **one-to-many** with single-direction filtering:

```
              Dim Genre      Dim Company
                    \           /
  Dim Budget Band — Movies (fact) — Dim Country
                    /           \
              Dim Rating      Dim Year (+ Decade)
```

---

## 🧮 DAX Measures

| Measure | What it shows |
|---|---|
| `Total Films` | Number of films |
| `Total Gross` | Worldwide box office |
| `Total Budget` | Production budget (films with financials only) |
| `Total Profit` | Gross − Budget (films with financials only) |
| `ROI %` | Total Profit ÷ Total Budget |
| `Median ROI %` | ROI of the *typical* film, not skewed by blockbusters |
| `Avg Score` | Average IMDb-style rating |
| `Hit Rate %` | Share of films grossing **at least 2.5× their budget** (a common break-even rule, since budgets exclude marketing and cinemas keep part of ticket sales) |

---

## 📊 Early Insights

| Metric | Value |
|---|---|
| Total films analysed | 7,643 |
| Total worldwide gross | ~$584B |
| Total profit (films with financials) | ~$363B |
| Overall ROI | **186.7%** |
| Median ROI (typical film) | **83.1%** |
| Hit Rate (≥ 2.5× budget) | **38.9%** |

- **Blockbusters skew the average:** overall ROI (186.7%) is more than double the median (83.1%), so a few huge hits carry the industry.
- **Horror has the best typical return** (≈205% median ROI), while **Action earns the most in total** (≈$241B gross).
- **Mid-budget films ($10M–$40M) have the weakest median ROI** (≈53%), lower than both low-budget (<$10M, ≈102%) and big-budget ($100M+, ≈178%) films.
- Only about **2 in 5 films** clear the 2.5× "truly profitable" bar.

---

## 🛠️ Tools

- **Power BI Desktop:** Power Query (M), data modelling, DAX
- **Kaggle:** data source

---

## 📁 Repository Structure

```
├── Movie_Industry_Analysis.pbix   # Power BI report and data model
├── data/
│   └── movies.csv                 # Raw dataset from Kaggle
└── README.md
```

---

## 🔜 Next Steps

- [ ] Overview page: KPI cards, gross over time, genre breakdown
- [ ] Genre & Studio performance page
- [ ] "What drives success?" page: budget band vs ROI, score vs gross, top directors and stars
- [ ] Dashboard screenshots added to this README
