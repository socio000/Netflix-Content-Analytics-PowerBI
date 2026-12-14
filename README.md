# 🎬 Netflix Content Analytics Dashboard (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-dashboard-yellow) ![Titles](https://img.shields.io/badge/titles-8.5k%2B-red) ![Type](https://img.shields.io/badge/analysis-descriptive%20%26%20trend-blue)

An interactive Power BI dashboard that explores the Netflix catalogue: what kind of content it carries, where that content comes from, who it is rated for, and how the library grew over time.

![Netflix content analytics dashboard](images/dashboard.jpg)

## Questions it answers

- **Movies or TV?** About 69% of titles are movies (6.13K) and 31% are TV shows (2.38K).
- **Which genres dominate?** International Movies (21.7%), Dramas (19.1%) and Comedies (13.2%) lead, followed by International TV Shows and Documentaries.
- **Where does content come from?** The United States contributes the most titles (3.69K), then India (1.05K) and the United Kingdom (0.81K), with a geographic map of distribution.
- **Who is it rated for?** TV-MA is the most common rating, followed by TV-14, TV-PG, R and PG-13.
- **How did the library grow?** Additions rose sharply from 2015 and peaked around 2019 for movies, while TV-show additions kept rising more steadily.

## Dashboard features

| Visual | Purpose |
|---|---|
| KPI cards | Total titles, total movies, country count |
| Donut chart | Movie vs TV-show split |
| Bar charts | Top categories, top 10 countries, top 5 ratings |
| Filled map | Global content distribution |
| Line chart | Content added per year, by type |
| Title search slicer | Filters every visual to a single title |

## Data

Public Netflix titles dataset, one row per `show_id`, with type, genre, country, rating and date added.

## Tools

Power BI Desktop · Power Query · DAX

> The `.pbix` file will be added to this repository.
