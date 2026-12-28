# 🌍 The World in Numbers — Global Macroeconomics Power BI Dashboard

An interactive, 12-page **Power BI** dashboard built on the **CIA World Factbook** dataset, analyzing **259 countries** across economy, trade, wealth, inflation, health, population, energy, and defense. Designed for **analysts, economists, and decision-makers** to quickly compare countries, spot regional disparities, and perform high-level market screening.

---

## 🖼️ Dashboard Preview

### Cover Page
![Cover Page](screenshots/01-cover.png)

### Executive Overview
![Executive Overview](screenshots/02-executive-overview.png)

### GDP Overview
![GDP Overview](screenshots/03-gdp-overview.png)

### Trade Overview
![Trade Overview](screenshots/04-trade-overview.png)
---

## 📊 Executive Snapshot (Key KPIs)
- **Countries Analyzed:** 259
- **Total Global GDP:** $55.6T
- **Total Global Population:** 6.45B
- **Total Global Exports:** $8.820T | **Total Imports:** $8.819T
- **Average Life Expectancy:** 67.60 years *(excluding zero/blank entries via DAX)*
- **Total External Debt:** $12.70T | **Total Reserves:** $3.82T
- **Total Military Spend:** $881.25B

> **Note on Data Period:** Figures reflect the historical **CIA World Factbook** snapshot available in the source CSVs (total population ~6.45B). Exact baseline year is not explicitly stated in the raw dataset.

---

## 🧭 Report Pages (12 Interactive Pages)
1. **Cover:** Landing page with headline KPIs and navigation button.
2. **Executive Overview:** Global GDP distribution map, development level breakdown, Avg GDP per capita by continent, and global economic indicators table.
3. **GDP Overview:** Average GDP growth (**3.90%**), fastest growing country (**Iraq**), Top 10 GDP share (**65.54%**), and cumulative GDP share analysis.
4. **Wealth Overview:** External debt vs. reserves by region, reserves coverage ratio ranking (**Malta** leading), and public debt by development level.
5. **Trade Overview:** Global trade balance map, imports vs. exports by region, trade openness by continent (**Europe** at **54.44%**), and trade balance waterfall breakdown.
6. **Inflation Overview:** Average inflation (**4.99%**), average unemployment (**11.27%**), Misery Index ranking (**Zimbabwe** highest at **203**), and inflation vs. unemployment scatter analysis.
7. **Health Overview:** Top life expectancy countries (**Andorra** at **84 years**), birth vs. death rates by region, infant mortality by development level, and HIV/AIDS cases by country.
8. **Population Overview:** Regional population distribution treemap, global population density map, fertility rate by population size, and labor participation ranking.
9. **Energy Overview:** Oil production (**76.01M bbl/day**) vs. consumption (**77.04M bbl/day**), oil self-sufficiency (**98.67%**), electricity production vs. consumption, and natural gas balance by country.
10. **Defense & Infra Overview:** Military spending by country (**United States** leading at **$370.7B**), military spending as % of GDP, internet penetration, and infrastructure density by region.
11. **Country Profile:** Individual country deep-dive view.
12. **Insights:** Summary of key findings and takeaways.

---

## 🔍 Key Business & Macroeconomic Insights
- **Economic Concentration:** The top 10 economies account for **65.54%** of total global GDP, led by the **United States ($11.8T)** and **China ($7.3T)** — critical for prioritizing high-impact markets.
- **Regional Disparities:** **Europe** leads in average GDP per capita (**$19.5K**) and trade openness (**54.44%**), while **Africa** records the lowest average GDP per capita (**$2.5K**).
- **Trade Dynamics:** Global exports (**$8.820T**) slightly outpace imports (**$8.819T**), yielding a global surplus of **$1.20B** across **69 countries in surplus**.
- **Inflation & Misery Index:** Low-development economies face the highest average inflation (**6.1%**), with **Zimbabwe** recording the highest inflation (**133%**) and Misery Index (**203**), signaling severe macroeconomic instability.
- **Energy & Oil Position:** **Saudi Arabia** (+7.5M bbl/day) and **Russia** (+6.1M bbl/day) lead in net oil position, whereas the **United States** (-11.9M bbl/day) and **Japan** (-5.3M bbl/day) are the largest net oil importers.

---

## 🧹 Data Preparation & Modeling
- **Data Cleaning:** Standardized country names, handled missing/zero values across economic and health indicators, and formatted currencies, percentages, and units.
- **Data Modeling:** Built a clean **relational model** connecting `Fact_table` and `Energy_Flow`, with a dedicated **`Dax`** measures table to organize all calculations.
- **DAX & Calculations:** Created custom measures for KPI cards (including filtered averages excluding zeros), rankings, cumulative shares, coverage ratios, trade balance, and dynamic conditional formatting.

---

## 🛠️ Tools & Skills Demonstrated
- **Microsoft Power BI Desktop**
- **Power Query** (Data Cleaning & Transformation)
- **DAX** (Calculated Measures & KPIs)
- **Data Visualization & Storytelling** (Custom dark-themed cover, page navigation buttons, maps, waterfall charts, treemaps, scatter plots, and executive tables)

---

## 📁 Repository Contents
- `Global analysis project.pbix` — Complete 12-page Power BI report file
- `Country Data Comparison.csv` — Primary macroeconomic & demographic dataset
- `Country_Region.csv` — Country-to-region mapping lookup table
- `Screenshot (656).png`, `Screenshot (684).png`, `Screenshot (658).png` to `Screenshot (667).png` — Full set of dashboard page screenshots

---

## 🚀 How to Use
1. Download `Global analysis project.pbix`.
2. Open it using **Power BI Desktop**.
3. Use the **Start Exploring** button on the cover page or the left navigation panel to move smoothly across all 12 analytical pages.

---

## 📚 Data Source
- **CIA World Factbook**
