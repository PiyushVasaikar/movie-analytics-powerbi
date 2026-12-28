# Movie Analytics Dashboard (Power BI)

An interactive **4-page Microsoft Power BI dashboard** analyzing **1,000 IMDb movies (2006–2016)** across box-office revenue, audience ratings, Metascores, genres, directors, and runtime patterns.

## Screenshots

### 1. Movie Overview & Time Trends
![Movie Overview & Time Trends](screenshots/overview.png)

### 2. Revenue Trend Over Time
![Revenue Trend Over Time](screenshots/revenue-trend.png)

### 3. Top Performers
![Top Performers](screenshots/top-performers.png)

### 4. Correlation & Advanced Metrics
![Correlation & Advanced Metrics](screenshots/correlation-metrics.png)

## Project Highlights

| Metric | Value |
| --- | --- |
| Movies Analyzed | **1,000** (`2006–2016`) |
| Unique Genre Combinations | **207** |
| Total Revenue | **$72,337.96M** |
| Average Movie Revenue | **$82.96M** |
| Highest-Grossing Movie Revenue | **$936.63M** |
| Average IMDb Rating | **6.72** |
| Average Metascore | **58.99** |
| Average Runtime | **113.17 min** |
| Average Votes | **169,808** |

## Dashboard Pages

| Page | Visuals Included |
| --- | --- |
| **Movie Overview & Time Trends** | Movie count by year, average rating trend line, genre distribution bar chart, KPI cards, and Yearly Metrics Summary table |
| **Revenue Trend Over Time** | Yearly revenue waterfall chart, revenue by genre, average IMDb rating & Metascore by genre, genre count & Metascore KPIs |
| **Top Performers** | Top 10 directors by total revenue, top 10 most-voted movies, top-grossing movies share donut chart, ranked movie summary table |
| **Correlation & Advanced Metrics** | Yearly revenue impact matrix (Revenue, Rating, Votes, Runtime), revenue vs. rating scatter plot with trendline, revenue & rating by runtime line chart |

Every page includes interactive **Year** (`2006–2016`) and **Genre** slicers.

## Yearly Metrics Summary (2006–2016)

| Year | Total Revenue ($M) | Avg. Rating | Avg. Votes | Avg. Runtime (min) |
| --- | --- | --- | --- | --- |
| 2006 | $3,624.46 | 7.13 | 269,289.95 | 120.84 |
| 2007 | $4,306.23 | 7.13 | 244,331.04 | 121.62 |
| 2008 | $5,053.22 | 6.78 | 275,505.38 | 110.83 |
| 2009 | $5,292.26 | 6.96 | 255,780.65 | 116.12 |
| 2010 | $5,989.65 | 6.83 | 252,782.32 | 111.13 |
| 2011 | $5,431.96 | 6.84 | 240,790.30 | 114.60 |
| 2012 | $6,910.29 | 6.93 | 285,226.09 | 119.11 |
| 2013 | $7,666.72 | 6.81 | 219,049.65 | 116.07 |
| 2014 | $7,997.40 | 6.84 | 203,930.22 | 114.49 |
| 2015 | $8,854.12 | 6.60 | 115,726.22 | 114.50 |
| 2016 | $11,211.65 | 6.44 | 48,591.75 | 107.37 |
| **Total** | **$72,337.96** | **6.72** | **169,808.26** | **113.17** |

## Top Performers

### Top 5 Directors by Total Revenue

1. **J.J. Abrams** — `$1,683M`
2. **David Yates** — `$1,631M`
3. **Christopher Nolan** — `$1,515M`
4. **Michael Bay** — `$1,421M`
5. **Francis Lawrence** — `$1,300M`

### Top 5 Highest-Grossing Movies

| Rank | Title | Director | Revenue ($M) | Rating |
| --- | --- | --- | --- | --- |
| 51 | Star Wars: Episode VII - The Force Awakens | J.J. Abrams | $936.63 | 8.10 |
| 88 | Avatar | James Cameron | $760.51 | 7.80 |
| 86 | Jurassic World | Colin Trevorrow | $652.18 | 7.00 |
| 77 | The Avengers | Joss Whedon | $623.28 | 8.10 |
| 55 | The Dark Knight | Christopher Nolan | $533.32 | 9.00 |

## Key Insights

- **Action, Adventure, Sci-Fi** leads both movie count (**50** titles) and total revenue across all **207** genre combinations.
- **Volume & Revenue surged**, with annual total revenue growing more than **3×** from **$3,624.46M (2006)** to **$11,211.65M (2016)**.
- **Ratings vs. Volume**: Average IMDb rating trended down from **7.13 (2006)** to **6.44 (2016)** as the number of releases rose sharply.
- **Audience Engagement**: **The Dark Knight (`1.79M` votes)** and **Inception (`1.58M` votes)** are the most-voted titles in the dataset.
- **Revenue vs. Rating**: The scatter plot shows a mild positive trend — higher-rated films tend to earn more on average, though franchise blockbusters dominate the top tier.

## Built With

- Microsoft Power BI Desktop (`powerbi_movie_project.pbix`)
- IMDb Movie Dataset (`IMDB-Movie-Data`)

## How to Open

1. Download `powerbi_movie_project.pbix`.
2. Open it in **Microsoft Power BI Desktop**.
3. Switch between the 4 report tabs at the bottom and use the **Year** and **Genre** slicers to explore interactively.
