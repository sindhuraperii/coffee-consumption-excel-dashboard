# Global Domestic Coffee Consumption Analysis & Dashboard (1990–2020)
**Microsoft Excel · Data Cleaning · PivotTables · Data Visualization · Exploratory Data Analysis**

An end-to-end spreadsheet data analysis case study examining three decades of global domestic coffee consumption across 55 countries, broken down by coffee bean varieties (`Arabica`, `Robusta`, and `Arabica/Robusta`).

---

## 🚀 Executive Summary
Raw agricultural and trade datasets often suffer from inconsistent text labels, wide multi-year layouts, and formatting anomalies that prevent direct reporting. This project transforms raw international coffee consumption records from **1990/91 to 2019/20** into a structured analytical workbook and a visual dashboard.

By standardizing categorical labels, aggregating multi-decade totals, and building dynamic PivotTables, this study answers core market questions: **which countries drive global domestic demand, which coffee bean varieties dominate total consumption, and how consumption patterns have evolved over 30 years.**

---

## 🎯 What It Solves
Working with raw multi-year tabular datasets creates several reporting bottlenecks:

* **Inconsistent Categorical Labels:** Equivalent bean blends recorded under reversed naming conventions (e.g., `Arabica/Robusta` vs. `Robusta/Arabica`) split metrics across duplicate groups.
* **Wide Multi-Year Spreads:** Thirty separate annual columns (`1990/91` through `2019/20`) make it difficult to compare aggregate market share alongside longitudinal growth.
* **High-Magnitude Readability:** Cumulative consumption figures reaching tens of billions obscure visual comparisons without proper sorting, ranking, and axis scaling.

This workbook establishes a clean, reproducible pipeline from raw ingestion to visual storytelling.

---

## 💡 What You'll See
* 🧹 **Cleaned & Standardized Dataset:** Deduplicated records with consolidated bean categories and verified numeric fields.
* 📊 **Four Core PivotTables:** Summarizing 30-year longitudinal trends, top-consuming countries, total volume share, and country counts per bean type.
* 📈 **4-Chart Visual Dashboard:** A grid of bar, column, doughnut, and trend visualizations designed for rapid comparison.
* 🏆 **Ranked Market Leaders:** Identification of the Top 10 domestic coffee-consuming nations out of 55 tracked countries.

---

## 🔁 Core Workflow
1. **Data Inspection & Cleaning:** Audited the raw `Coffee_domestic_consumption` sheet, removed extra whitespace, checked for missing/duplicate entries, and consolidated `Robusta/Arabica` into `Arabica/Robusta`.
2. **Feature Engineering:** Verified the `Total_domestic_consumption` summary field across all 30 crop years (`1990/91`–`2019/20`).
3. **PivotTable Modeling:** Built four targeted PivotTables on the `analysis` tab to slice consumption by bean variety, country ranking, and country distribution.
4. **Dashboard Design:** Created four linked PivotCharts on a gridline-free `dashboards` canvas with formatted titles, axis labels, and data labels.

---

## 🧱 Pipeline Architecture
```text
Raw Dataset (Coffee_domestic_consumption)
        ↓
Data Cleaning & Standardization (cleaned data sheet)
        ↓
Multi-Dimensional PivotTables (analysis tab)
  ├── Yearly Consumption by Coffee Type (1990/91–2019/20)
  ├── Top 10 Consuming Countries (Sorted Descending)
  ├── Total Consumption Volume Share by Coffee Type
  └── Count of Countries per Coffee Type
        ↓
Visual Dashboard (dashboards tab)
```

---

## 🧠 Methodology

### Data Cleaning Rules

| Issue Identified | Resolution Applied | Impact |
| :--- | :--- | :--- |
| Reversed blend labels (`Robusta/Arabica` vs. `Arabica/Robusta`) | Standardized all mixed-blend entries to `Arabica/Robusta` | Consolidated metrics into 3 distinct categories instead of 4 |
| Alphabetical country sorting | Applied descending value sort (`Largest to Smallest`) and `Top 10` value filter | Surfaced top market leaders immediately |
| Raw multi-column year layout | Leveraged aggregated `Total_domestic_consumption` alongside annual columns | Enabled both 30-year cumulative ranking and year-over-year trend tracking |

### Analytical Dimensions

| PivotTable | Rows | Values | Purpose |
| :--- | :--- | :--- | :--- |
| **Longitudinal Trend** | `Coffee type` | `1990/91` through `2019/20` (`Sum`) | Tracks 30-year growth trajectories across bean varieties |
| **Country Leaderboard** | `Country` (`Top 10`) | `Total_domestic_consumption` (`Sum`) | Ranks the highest-consuming domestic markets |
| **Volume Market Share** | `Coffee type` | `Total_domestic_consumption` (`Sum`) | Measures percentage share of total global volume |
| **Geographic Reach** | `Coffee type` | `Country` (`Count`) | Counts how many nations cultivate/consume each variety |

---

## 🗃️ Dataset

| Property | Value |
| :--- | :--- |
| **Dataset Name** | Global Domestic Coffee Consumption (`Coffee_domestic_consumption`) |
| **Time Span** | 30 Crop Years (`1990/91` – `2019/20`) |
| **Geographic Scope** | 55 Coffee-Producing / Consuming Countries |
| **Categories** | `Arabica`, `Robusta`, `Arabica/Robusta` |
| **Total Cumulative Volume** | `61,186,765,103` units (~61.19 Billion) |

---

## 🦾 Tech Stack

| Tool | Role in This Project |
| :--- | :--- |
| **Microsoft Excel (Web)** | Data cleaning, formula validation, PivotTable aggregation, and PivotChart creation |
| **GitHub** | Version control, workbook hosting, and project documentation |

---

## 📂 Project Structure
```text
coffee-consumption-excel-dashboard/
├── README.md                                     # Project documentation and findings
├── Coffee_Domestic_Consumption_Dashboard.xlsx    # Complete Excel workbook (raw, cleaned, analysis, dashboards)
└── dashboard_preview.png                         # Screenshot of the final dashboard
```

---

## ⚙️ How to Use
1. Download **`Coffee_Domestic_Consumption_Dashboard.xlsx`** from this repository.
2. Open the file in **Microsoft Excel** (Desktop or Excel for the Web).
3. Explore the four structured worksheets:
   * **`Coffee_domestic_consumption`:** Original unedited dataset.
   * **`cleaned data sheet`:** Standardized dataset ready for aggregation.
   * **`analysis`:** Four PivotTables summarizing trends, country rankings, and category counts.
   * **`dashboards`:** Final 4-chart visual dashboard.

---

## 📊 Results & Dashboard Preview

### Final Dashboard (`dashboards` tab)
![Dashboard Preview](dashboard_preview.png)

### Summary of Key Metrics

| Coffee Type | Country Count | Share of Countries | Total Domestic Consumption | Share of Volume |
| :--- | :---: | :---: | :---: | :---: |
| **Arabica/Robusta** | 18 | 32.7% | 46,596,744,540 | **76.15%** |
| **Arabica** | 22 | **40.0%** | 13,183,175,423 | 21.55% |
| **Robusta** | 15 | 27.3% | 1,406,845,140 | 2.30% |
| **Grand Total** | **55** | **100.0%** | **61,186,765,103** | **100.0%** |

---

## 🔍 Key Findings
* **Blended Markets Dominate Volume:** Although `Arabica/Robusta` accounts for 18 of the 55 countries (32.7%), it drives **76.15%** (`46.60B` units) of total global domestic consumption—largely propelled by high-volume markets like Brazil.
* **Arabica Has the Broadest Geographic Footprint:** Pure `Arabica` is consumed across the largest number of countries (**22 nations**, or **40.0%** of the dataset), contributing **21.55%** (`13.18B` units) of total volume.
* **Robusta-Only Domestic Markets Are Niche:** Pure `Robusta` represents **15 countries** (27.3%) and **2.30%** (`1.41B` units) of cumulative domestic consumption.
* **High Market Concentration:** Domestic coffee consumption is heavily concentrated among top-tier producing nations led by **Brazil**, **Indonesia**, and **Ethiopia**, with consistent upward growth across the 1990–2020 period.
