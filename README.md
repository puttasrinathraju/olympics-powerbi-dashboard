# Olympic Insights Dashboard (Power BI)

126 years of the Olympic Games (1896 to 2022) in an 8-page Power BI dashboard. I set myself six questions and gave each one its own page: who wins the most medals, what one country's story looks like, who the greatest Olympians are, which sports hand out the most medals, whether hosting helps, and how gender and age have changed.

**Tools:** Power BI Desktop, Power Query, DAX, star-schema data modelling

![Executive summary page](images/executive-summary.png)

## Key findings

- **One country is far ahead.** The USA has 3,009 medals, about 15% of the 20,654 ever awarded and 2.5 times the Soviet Union in second place.
- **Home advantage is real.** Hosts average 42 medals in the year they host, against 10 for other medal-winning countries.
- **Most Olympians go home without a medal.** Only 1 in 5 has ever won one (31,585 of 155,867).
- **Women have almost closed the gap.** They were 48% of Summer athletes at Tokyo 2020, up from 2% at Paris 1900.
- **India's story is written in hockey.** 12 of India's 35 medals came from hockey, 8 of them gold.

## How I built it

1. **Clean:** in Power Query I fixed data types, pulled birth years out of text dates and removed a duplicate country.
2. **Model:** I built a star schema of 6 tables joined on IDs, never on names, with calculated columns for age, host flag and a medal key.
3. **Measure:** I wrote 24 DAX measures for totals, medal efficiency, ratios, rankings and host comparisons.
4. **Design:** I built 8 pages with a custom theme, my own icons and navigation buttons on every page.

## Problems I had to solve

| Problem | Fix |
|---|---|
| A hockey gold was counted once per player, up to 16 times | A Medal Key with DISTINCTCOUNT, so each team medal counts once |
| Four different athletes called "Sven Johansson" merged into one | Athletes identified by ID instead of name |
| 1916, 1940 and 1944 were cancelled by war, and future Games were listed | Only Games with events are counted |
| Gold, Silver and Bronze all showed the same total | Adding KEEPFILTERS to the measure fixed the split |

```DAX
Sport Medals =
CALCULATE ( DISTINCTCOUNT ( Results[Medal Key] ), KEEPFILTERS ( Results[medal] <> "" ) )
```

## More pages

| Home | Global medal overview |
|---|---|
| ![Home page](images/home.png) | ![Global medal overview page](images/global-medal-overview.png) |

## Files

| File | What it is |
|---|---|
| `Olympic_Insights_Dashboard.pbix` | The dashboard. Open it in Power BI Desktop (free). |
| `Olympic_Insights_Report.pdf` | A 22-page walkthrough of every page and finding |
| `images/` | Screenshots used in this README |

## Data

Six CSV files from Olympedia.org: 316,834 athlete results, 155,861 athlete profiles and the medal tally for 55 Games. The raw CSVs are too large for GitHub, but the data is already loaded inside the `.pbix` file.

**Limits:** 312 medal rows have no birth year, so the age charts leave them out. The 1904 St. Louis Games include World's Fair races, which I kept but flagged.
