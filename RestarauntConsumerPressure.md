# Restaurant Consumer Pressure Dashboard

**Are consumers under more or less financial pressure right now, and what does that mean for restaurants?**

A self-refreshing Power BI dashboard that tracks 8 Federal Reserve economic indicators and turns them into a read on restaurant demand. One click of **Refresh** pulls the newest data straight from FRED. There is no manual downloading or copy-pasting.

![Overview page](images/overview.png)
![Interest Rates & Jobs page](images/rates-jobs.png)

---

## Key Findings

*Data through October 2026. Year-over-year (YoY) inflation figures run through September 2026; see "Data quality" below.*

**1. Restaurant prices were the last to cool, and only recently fell below overall inflation.**
Overall inflation peaked at **8.98% in June 2022**. Restaurant prices didn't peak until **March 2023 (8.78%)**, nine months later, and ran *above* overall inflation from **September 2022 to March 2026**, about three and a half years. As of September 2026, restaurant prices are rising **3.46%** a year vs. **3.72%** for overall inflation.

**2. Diners are still spending, even though they feel worse about the economy.**
Restaurant and bar sales are up **7.05%** from a year ago, about double the 3.46% rise in restaurant prices. That means people are buying more, not just paying more. At the same time, consumer sentiment sits at **48.0**, the second-lowest reading since 2015 and less than half its 2018 high of 101.4.

**3. Borrowing is still expensive, even after the Fed started cutting.**
The Fed funds rate held at its **5.33%** peak from August 2023 to August 2024 and has since come down to **3.88%**. Mortgage rates haven't followed. The 30-year rate is still around **7.2%**, close to its October 2023 high of 7.62%.

**4. Phoenix weathered 2020 better than the U.S., but now runs slightly above it.**
In April 2020, Phoenix unemployment peaked at **12.9%**, below the national peak of **14.8%**. Today Phoenix is at **4.4%** vs. **4.1%** nationally.

## Recommendations for Restaurant Operators

- **Compete on value, not discounts.** Customers are still spending but feel pessimistic. Bundles, portion value, and loyalty perks protect traffic better than across-the-board price cuts.
- **Keep price increases at or below overall inflation.** Restaurant prices outran inflation for over three years. With sentiment near record lows, another round of above-inflation increases risks pushing price-sensitive diners away.
- **Be cautious with debt-funded expansion.** Mortgage and lending rates remain above 7%. New locations and remodels financed with debt cost much more than they did before 2022.
- **Watch local jobs data monthly.** Phoenix unemployment is now above the national rate, an early signal for local demand. This dashboard refreshes with each new FRED release.

---

## How It Works

### Data sources (all from [FRED](https://fred.stlouisfed.org), Federal Reserve Bank of St. Louis)

| Indicator | FRED ID | Frequency |
|---|---|---|
| Overall inflation (CPI) | `CPIAUCSL` | Monthly |
| Restaurant prices: CPI for food away from home | `CUSR0000SEFV` | Monthly |
| Restaurant and bar sales | `RSFSDP` | Monthly |
| U.S. unemployment rate | `UNRATE` | Monthly |
| Phoenix-area unemployment rate | `PHOE004UR` | Monthly |
| Fed funds rate | `FEDFUNDS` | Monthly |
| 30-year mortgage rate | `MORTGAGE30US` | Weekly, averaged to monthly |
| Consumer sentiment (University of Michigan) | `UMCSENT` | Monthly |

### Automation
Each indicator is a Power Query connection to FRED's CSV endpoint (`fredgraph.csv?id=...`). Power BI stores the **connection**, not a file, so **Refresh** re-downloads every series, re-runs all cleaning steps, and updates every card, chart, and the "Data through" date automatically.

### Data model
A **star schema**: one `Calendar` date table connected one-to-many to all 8 indicator tables, with single-direction filtering. This lets every indicator share one timeline and one Year slicer, synced across both pages.

### Key DAX measures
- **Year-over-year % change** uses `DATEADD` to compare each month to the same month a year earlier, and returns blank when either month is missing.
- **"Latest" KPI measures** find the most recent month with valid data, so cards stay correct as new data arrives.

```DAX
CPI YoY % =
VAR Curr = SUM('Inflation'[CPI])
VAR Prev = CALCULATE(SUM('Inflation'[CPI]), DATEADD('Calendar'[Date], -12, MONTH))
RETURN IF(ISBLANK(Curr) || ISBLANK(Prev), BLANK(), DIVIDE(Curr - Prev, Prev))

Latest CPI YoY % =
VAR MaxDate = CALCULATE(MAX('Calendar'[Date]), FILTER(ALL('Calendar'[Date]), NOT ISBLANK([CPI YoY %])))
RETURN CALCULATE([CPI YoY %], 'Calendar'[Date] = MaxDate)
```

### Data quality
While building the dashboard, the inflation charts showed sudden drops to **-100%** in late 2025. The cause: **October 2025 CPI data is missing** from FRED. The fall 2025 federal government shutdown interrupted Bureau of Labor Statistics data collection. The original formula treated the missing month as zero. The YoY measures now skip any month without a valid comparison, and the KPI cards fall back to the latest month with complete data (September 2026).

---

## Tools
Power BI Desktop · Power Query (M) · DAX · FRED API

## Files
- `Restaurant_Consumer_Pressure.pbix`: the Power BI report
- `images/`: dashboard screenshots

## How to Run It
1. Open `Restaurant_Consumer_Pressure.pbix` in Power BI Desktop (free).
2. Click **Home → Refresh** to pull the latest data from FRED.

---
*Built by Pierce Johnson · [LinkedIn](https://linkedin.com/in/piercejohnson-analytics)*
