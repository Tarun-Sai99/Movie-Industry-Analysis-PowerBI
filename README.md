# 🎬 Movie Industry Analysis (Power BI)

An end-to-end Power BI project analysing **7,643 films released between 1980 and 2019** to understand what drives box-office success: genre, studio, budget, ratings and talent.

A 3-page interactive report: **Overview**, **Genre & Studio Performance** and **What Drives Box Office Success?**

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

## 📊 Dashboard

### 1. Overview
KPI strip, box office gross over time, gross by genre and median ROI by budget band. A year slider and a decade slicer filter the whole page.

![Overview page](images/01_overview.jpg)

### 2. Genre & Studio Performance
Genre scorecard (films, median ROI, hit rate, average score, gross), top 10 studios, median ROI by genre and hit rate by MPAA rating.

![Genre and Studio page](images/02_genre_studio.jpg)

### 3. What Drives Box Office Success?
Budget vs gross for every film, median ROI by release year, and the top 10 directors and lead stars by gross.

![What Drives Success page](images/03_what_drives_success.jpg)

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
| `Gross ($B)` | Gross shown in billions, used in tables and Top 10 charts |
| `Hit Rate %` | Share of films grossing **at least 2.5× their budget** (a common break-even rule, since budgets exclude marketing and cinemas keep part of ticket sales) |

---

## 💡 Key Insights

| Metric | Value |
|---|---|
| Total films analysed | 7,643 |
| Total worldwide gross | ~$584B |
| Total profit (films with financials) | ~$363B |
| Overall ROI | **186.7%** |
| Median ROI (typical film) | **83.1%** |
| Hit Rate (≥ 2.5× budget) | **38.9%** |

1. **Blockbusters skew the average.** Overall ROI (186.7%) is more than double the median (83.1%), so a small number of huge hits carry the industry.
2. **Biggest is not the most efficient.** Action earns the most in total (~$241B gross), but **Horror (~205%)** and **Animation (~193%)** give the best typical return. Animation also has the highest hit rate (~58%).
3. **The mid-budget trap.** Films budgeted at **$10M–$40M** have the weakest median ROI (~53%), lower than both low-budget (<$10M, ~102%) and big-budget ($100M+, ~178%) films.
4. **Family-friendly ratings hit more often.** G-rated films clear the 2.5× bar ~52% of the time, against ~42% for PG and PG-13 and ~35% for R.
5. **Budget is the strongest single driver of gross** (correlation ~0.74), while audience score is weak (~0.22). Spending more raises the ceiling, but does not guarantee a hit.
6. **Returns have recovered since the 1990s.** Median ROI fell from ~57% in the 1980s to ~15% in the 1990s, then climbed to ~88% in the 2000s and ~155% in the 2010s, driven by franchise and global box office growth.
7. **Studio and talent concentration.** Warner Bros. (~$56B) and Universal (~$52B) lead the studios. Steven Spielberg (~$9.6B) and Robert Downey Jr. (~$11.6B, lead roles) top the director and star rankings.

> Note: gross is nominal (not inflation-adjusted) and budgets exclude marketing, so ROI here is a box-office view, not studio accounting profit.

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
├── images/                        # Dashboard screenshots
└── README.md
```

---

## 🔜 Possible Extensions

- Adjust gross and budget for inflation to compare decades fairly
- Add marketing spend estimates for a truer profit view
- Publish to Power BI Service with scheduled refresh
