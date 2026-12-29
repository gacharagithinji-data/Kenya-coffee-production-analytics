# ☕ Global Coffee Trade & Value-Addition Analytics (Power BI)

An end-to-end Business Intelligence solution analyzing global coffee production, supply-chain reconciliation, bilateral trade flows, and processed-export value-addition scenarios from **1960 to 2026**.

---

## 📌 Project Overview

Coffee-producing nations frequently export the vast majority of their harvest as low-margin raw green beans while forfeiting higher-margin roasted and soluble (instant) coffee value. 

This interactive Power BI application bridges **UN Comtrade bilateral trade records** and **USDA FAS Production, Supply & Distribution (PSD) balance sheets** to answer four core strategic questions:
1. **Production Landscape:** How have global and regional Arabica vs. Robusta outputs evolved over six decades?
2. **Data Integrity:** Do reported supply and utilization balance sheets reconcile without structural variance?
3. **Trade Distribution:** Who are the top bilateral export partners for key producers, and what are those buyers' long-term import trajectories?
4. **Value-Addition Economics:** What is the revenue impact of reallocating raw green bean exports into locally processed roasted and soluble coffee?

---

## 🖼️ Dashboard Previews

> *Tip: Export each Power BI page as a PNG (`File → Export → Export to PDF` or high-res screenshot) and save them inside an `assets/screenshots/` folder in this repository using the filenames below.*

### Main Report Pages

| 1. Overview (`Coffee Production Analysis`) | 2. Stocks Audit (`Supply & Utilization Ledger`) |
| :---: | :---: |
| ![Overview Page](assets/screenshots/01-overview.png) | ![Stocks Audit Page](assets/screenshots/02-stocks-audit.png) |
| *Global & regional output trends, Arabica/Robusta mix, and rank callouts* | *Zero-variance accounting reconciliation across supply and utilization* |

| 3. Distribution (`Trade Partners & Import Trends`) | 4. Scenario Analysis (`What-If Simulation`) |
| :---: | :---: |
| ![Distribution Page](assets/screenshots/03-distribution.png) | ![Scenario Analysis Page](assets/screenshots/04-scenario-analysis.png) |
| *Dynamic Top 3 export customers & single-source import trajectories* | *Processed export reallocation & revenue uplift modeling* |

### Drill-Through Detail Pages

| Export Volume Detail (`Metric Tonnes`) | Export Value Detail (`1000 USD`) |
| :---: | :---: |
| ![Volume Drill-Through](assets/screenshots/05-drillthrough-volume.png) | ![Value Drill-Through](assets/screenshots/06-drillthrough-value.png) |
| *Category sparklines, YoY audit table & 2027 forecast switcher* | *Monetary valuation trends & origin differential breakdowns* |

---

## 🏗️ Data Architecture & ETL Pipeline

### Data Sources
* **UN Comtrade Database:** Bilateral coffee trade flows (`Reporter Country`, `Partner Country`, `Flow`, `Year`, `Trade Value (USD)`, `Net Weight`) mapped across Harmonized System (HS) 6-digit codes:
  * `090111 / 090112` → **Green Bean**
  * `090121 / 090122` → **Roasted**
  * `210111 / 210112` → **Soluble / Instant** *(excluding aggregate `210110` to prevent double-counting)*
* **USDA FAS PSD Online:** Macro supply, domestic consumption, stocks, and trade balance sheets (`1960–2026`).

### Key Data Engineering & Modeling Decisions
* **Star Schema Design:** Built around `Fact_UNComtrade_Coffee_Trade_Data` and `Fact_USDA_PSD_Data` connected to shared conformance dimensions (`Production Year Calendar`, `Dim_Producers_Geography`).
* **EU-27 Standardization (`Dim_Country_Mapping`):** Resolved structural granularity mismatches where USDA PSD aggregates all 27 European Union member states into `"European Union"` while UN Comtrade reports individual nations (e.g., Germany, Italy, Belgium). Kept standalone to eliminate circular dependencies, paired with a downstream `Audit_Unmapped_Countries` validation query.
* **Double-Counting Prevention:** Filtered out `Flow = "Export"` paired with `Partner = "World"` while preserving `Flow = "Import"` + `Partner = "World"` for fast aggregate customer import lookups.

### Data Model Diagram (Galaxy / Fact Constellation Schema)

![Data Model Schema](assets/screenshots/00-data-model.png)

---

## 📊 Dashboard Structure (4 Main Pages + 2 Drill-Throughs)

1. **Overview (`Coffee Production Analysis`):** Global and regional production footprint across Arabica and Robusta varieties, long-term output trendline with historical benchmark averages, and dynamic global rank callouts.
2. **Stocks Audit (`Supply & Utilization Ledger`):** Accounting-style reconciliation verifying `Total Supply` (`Beginning Stocks + Production + Imports`) against `Total Utilization` (`Domestic Consumption + Exports + Ending Stocks`) with automated variance checks.
3. **Distribution (`Trade Partners & Import Trends`):** Dynamic **Top 3 Export Customers** (`TOPN` + `EXCEPT` DAX pattern) paired with single-source import trend lines (UN Comtrade priority with seamless USDA PSD fallback), automated chart titles, dynamic source footers, and YoY growth callout banners.
4. **Scenario Analysis (`Processed Coffee What-If Simulation`):** Interactive parameter modeling shifting green bean export allocations into **Roasted** and **Soluble** coffee exports using percentage-based origin quality differentials across 1960–2026.
5. **Drill-Through Detail Pages:**
   * **Export Volume Detail (`Metric Tonnes`):** Category-level historical trajectories (`Bean`, `Roasted`, `Soluble`), year-by-year audit table with conditional YoY indicators, and interactive **2027 Forecast** cards.
   * **Export Value Detail (`1000 USD`):** Granular monetary breakdown across categories with dynamic origin price fallbacks and historical valuation trends.

---

## 🛠️ Technical Stack
* **BI & Visualization:** Microsoft Power BI Desktop
* **ETL & Data Wrangling:** Power Query (M)
* **Analytics & Modeling:** DAX (Context Transition, `CALCULATE`, `TOPN`/`EXCEPT` Dynamic Ranking, Time Intelligence, Conditional Formatting, Dynamic Titles & Narratives)

---

## 🚀 How to Explore
1. Download the `.pbix` file from this repository.
2. Open in **Power BI Desktop** (latest version recommended).
3. Use the left-hand navigation rail to move sequentially from **Overview → Stocks Audit → Distribution → Scenario Analysis**.
4. Right-click any country data point on summary visuals to **Drill Through** into detailed volume or export value timelines.
