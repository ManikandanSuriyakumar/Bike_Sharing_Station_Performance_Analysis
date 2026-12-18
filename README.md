# 🚲 Bike Sharing Station Performance Analysis

An interactive **Power BI** dashboard that analyzes bike-sharing station performance across 25 cities, covering station capacity, bike and parking availability, operational status, banking facilities and geographic distribution.

---

## 📑 Table of Contents

1. [📖 Project Overview](#-project-overview)
2. [🎯 Project Objectives](#-project-objectives)
3. [🧰 Tools and Technologies](#-tools-and-technologies)
4. [🗂️ Data Model Overview](#%EF%B8%8F-data-model-overview)
5. [💡 Visual-by-Visual Business Insights](#-visual-by-visual-business-insights)
6. [🔎 Interactive Analysis and Filters](#-interactive-analysis-and-filters)
7. [📈 Key Business Questions](#-key-business-questions)
8. [🚀 Recommendations for Further Improvement](#-recommendations-for-further-improvement)
9. [🧠 Key Learnings](#-key-learnings)
10. [📁 Repository Structure](#-repository-structure)
11. [📷 Project Screenshots](#-project-screenshots)
12. [🏁 Conclusion](#-conclusion)
13. [👤 Author](#-author)
14. [🙏 Acknowledgement](#-acknowledgement)

---

## 📖 Project Overview

The **Bike Sharing Station Performance Analysis** dashboard is an interactive Power BI report developed to analyze bike-sharing station performance, bike and parking availability, station operational status, city-wise distribution, banking facilities and geographical station locations.

The report combines KPI cards with comparative charts, a gauge, a donut chart, a pie chart, slicers and a map, so users can move from a network-level summary to focused location-level analysis. This supports efficient monitoring and data-driven operational decisions.


**Data source:** `Bike_Sharing_Station_Raw_Dataset.xlsx` — 2,856 rows and 12 columns, with no blank cells. The records cover 25 cities and have last-update timestamps from January 2022 to November 2025. After duplicate removal in Power Query, the model holds 1,028 unique stations.

---

## 🎯 Project Objectives

1. **Monitor Station Performance:** Analyze the total number of bike-sharing stations and evaluate their operational status across different cities.
2. **Analyze Bike Availability:** Identify the availability of bikes and empty parking stands at each station to understand the distribution of available resources.
3. **Evaluate Station Capacity Utilization:** Measure parking occupancy and available capacity to identify stations with high or low utilization.
4. **Monitor Operational Status:** Identify open and closed stations to evaluate network availability and highlight stations requiring operational attention.
5. **Analyze Geographical Distribution:** Visualize station locations using geographical coordinates to understand the spatial distribution of bike-sharing facilities.
6. **Evaluate Additional Station Facilities:** Analyze banking-enabled stations to understand the distribution of different station features.
7. **Improve Resource Allocation:** Provide insights into bike and parking-space distribution to help identify opportunities for better resource allocation across stations.
8. **Enable Interactive Analysis:** Allow users to filter the dashboard by City, Station Status, Date and Time, and restore the default view with Reset.

---

## 🧰 Tools and Technologies

| Tool | Purpose |
|---|---|
| **Microsoft Power BI** | Data modeling, visuals, slicers, bookmark and dashboard design |
| **Power Query Editor (M)** | Data cleaning, transformation and preparation |
| **DAX** | KPI measures and one calculated column |
| **Microsoft Excel** | Raw data source (`Bike_Sharing_Station_Raw_Dataset.xlsx`) |

---

## 🗂️ Data Model Overview

### Model structure

The model is a **single-table model** with a dedicated measures table. No Relationship is updated

| Table | Type | Description |
|---|---|---|
| `Bike_Station_Details` | Data table | One row per station (1,028 rows) with 14 prepared columns plus 1 calculated column |


### Columns in `Bike_Station_Details`

| Column | Data type | Preparation |
|---|---|---|
| Station ID | Whole number | Renamed from `number`; key used for duplicate removal and station counts |
| Station Name | Text | Renamed from `name` |
| Station Address | Text | Renamed from `address` |
| Latitude | Decimal number | Split from `position` |
| Longitude | Decimal number | Split from `position` |
| Banking Availability | Text | `true` → Banking, `false` → Non-Banking |
| Bonus Station Indicator | True/False | Renamed from `bonus` |
| Status | Text | `OPEN` / `CLOSED` |
| City | Text | Renamed from `Contract Name`, capitalized with `Text.Proper` |
| Total Bike Stands | Whole number | Renamed from `Bike Stands` |
| Available Bike Stands | Whole number | Typed as whole number |
| Available Bikes | Whole number | Typed as whole number |
| Last Update Date | Date | Split from `Last Update` |
| Last Update Time | Time | Split from `Last Update` |
| Occupied Bike Stands | Whole number | **Calculated column** |

### Calculated column

```DAX
Occupied Bike Stands =
Bike_Station_Details[Total Bike Stands] - Bike_Station_Details[Available Bike Stands]
```

### DAX measures (`Measures_Details`)

```DAX
Total Stations        = DISTINCTCOUNT(Bike_Station_Details[Station ID])
Total Bike Stands     = SUM(Bike_Station_Details[Total Bike Stands])
Available Bike Stands = SUM(Bike_Station_Details[Available Bike Stands])
Occupied Bike Stands  = SUM(Bike_Station_Details[Occupied Bike Stands])
Available Bikes       = SUM(Bike_Station_Details[Available Bikes])

Open Stations   = CALCULATE([Total Stations], Bike_Station_Details[Status] = "OPEN")
Closed Stations = CALCULATE([Total Stations], Bike_Station_Details[Status] = "CLOSED")

Bike Availability %    = DIVIDE([Available Bikes], [Total Bike Stands], 0)
Parking Occupancy %    = DIVIDE([Occupied Bike Stands], [Total Bike Stands], 0)
Parking Availability % = DIVIDE([Available Bike Stands], [Total Bike Stands], 0)
```

### Power Query transformation steps

1. **Source and Navigation:** Connected to the Excel workbook and selected the `Bike_Station_Details` table.
2. **Renamed All Columns:** Replaced raw headers with readable names (for example, `number` → Station ID, `Bike Stands` → Total Bike Stands).
3. **Split Column by Delimiter (Position):** Split `Position` at `", "` into two columns and converted them to decimal numbers.
4. **Renamed Latitude and Longitude:** Prepared the two columns as map coordinates.
5. **Capitalized Each Word (Contract Name):** Applied `Text.Proper` so labels such as `marseille` appear as Marseille.
6. **Split Column by Delimiter (Last Update):** Split the timestamp at `"T"` into a date part and a time part and assigned the Date and Time types.
7. **Renamed Last Update Date and Time:** Named the two columns for use in the Date and Time slicers.
8. **Changed All Columns Data Type:** Set explicit data types for every column.
9. **Renamed Columns:** Renamed `Contract Name` to City.
10. **Changed Type (Banking Availability):** Converted true/false to text so the values could be replaced.
11. **Replaced True to Banking:** `true` → Banking.
12. **Replaced False to Non-Banking:** `false` → Non-Banking.
13. **Removed Duplicates (Station ID):** Applied `Table.Distinct` on Station ID, reducing 2,856 rows to 1,028.

### Validation of the prepared data

- 2,856 source rows reduce to **1,028 unique Station IDs**, which matches the Total Stations KPI.
- **913 Open + 115 Closed = 1,028** stations.
- **190 Banking + 838 Non-Banking = 1,028** stations.
- **19,418 stands**, **10,481 available stands**, **5,961 available bikes** and **8,937 occupied stands**.

---

## 💡 Visual-by-Visual Business Insights

The dashboard follows a summary-to-detail layout. The top row has six KPI cards, the middle row compares availability and status, and the lower row shows distribution and location.

| Visual | Fields and measures | Purpose |
|---|---|---|
| Stacked column chart | City, Available Bikes, Available Bike Stands | Compare available bikes and free stands by city |
| Gauge | Parking Occupancy % | Show the share of stand capacity in use |
| Donut chart | Status, Total Stations | Show the Open and Closed split |
| Horizontal bar chart | City, Total Stations | Rank cities by number of stations |
| Pie chart | Banking Availability, Total Stations | Compare Banking and Non-Banking stations |
| Map | Latitude, Longitude, City, Total Bike Stands | Show where stations are located |

### KPI cards

| KPI | Value |
|---|---|
| Total Stations | 1,028 |
| Total Stands | 19.4K |
| Available Stands | 10.5K |
| Available Bikes | 6.0K |
| Bike Availability | 30.7% |
| Parking Availability | 54.0% |
| Parking Occupancy | 46.0% |

### City-level station distribution

- **Lyon has 419 stations (40.8%)**, followed by Marseille (129), Toulouse (122), Bruxelles-Capitale (83), Valence (79), Seville (55), Cergy-Pontoise (45) and Dublin (17).
- The top three cities hold 670 stations (65.2%) and the top five hold 832 (80.9%), so the network is concentrated in a few cities.

### Bike and parking availability by city

| City | Stations | Total stands | Available bikes | Available stands | Bike availability | Parking occupancy | Closed stations |
|---|---|---|---|---|---|---|---|
| Lyon | 419 | 8,675 | 3,256 | 4,602 | 37.5% | 47.0% | 8 |
| Marseille | 129 | 1,863 | 46 | 658 | 2.5% | 64.7% | 52 |
| Toulouse | 122 | 1,841 | 651 | 1,038 | 35.4% | 43.6% | 1 |
| Bruxelles-Capitale | 83 | 2,003 | 700 | 1,023 | 34.9% | 48.9% | 1 |
| Valence | 79 | 1,515 | 562 | 888 | 37.1% | 41.4% | 0 |
| Seville | 55 | 958 | 427 | 370 | 44.6% | 61.4% | 0 |
| Cergy-Pontoise | 45 | 873 | 17 | 812 | 1.9% | 7.0% | 32 |
| Dublin | 17 | 524 | 136 | 385 | 26.0% | 26.5% | 0 |
| **All cities (25)** | **1,028** | **19,418** | **5,961** | **10,481** | **30.7%** | **46.0%** | **115** |

- Seville (44.6%) has the highest bike availability among the larger cities, while Marseille (2.5%), Cergy-Pontoise (1.9%), Mulhouse (2.4%) and Rouen (0.4%) are close to zero.
- At station level, 381 stations (37.1%) report no available bikes, and 273 of them are Open (29.9% of all Open stations).

### Station operational status (donut chart)

- **913 Open stations (88.8%)** and **115 Closed stations (11.2%)**.
- Marseille (52), Cergy-Pontoise (32), Mulhouse (8), Lyon (8) and Rouen (7) account for 107 of the 115 closures (93%).
- Closed stations hold 1,858 stands (9.6% of capacity) and only 18 available bikes.

### Banking facility distribution (pie chart)

- **190 Banking stations (18.5%)** and **838 Non-Banking stations (81.5%)**.
- Marseille has 128 of the 190 Banking stations (67.4%), and 99.2% of its stations have a banking facility. Only 4.3% of Lyon's stations do. Bruxelles-Capitale, Seville and Dublin have none.

### Parking occupancy (gauge)

- Network occupancy is **46.0%**. Marseille (64.7%) and Seville (61.4%) have the highest occupancy among the larger cities, Lyon (47.0%) is close to the network average, and Cergy-Pontoise is at only 7.0%, with 812 of its 873 stands free.

### Geographic location of stations (map)

- Most markers cluster in Western Europe, where the large French networks, Bruxelles-Capitale, Seville and Dublin are located.
- A few isolated markers sit far from the main cluster, such as the single Toyama station in Japan.

---

## 🔎 Interactive Analysis and Filters

| Control | Field | Use |
|---|---|---|
| **Select City** | City | Focus every visual on one or more cities |
| **Select Station Status** | Status | Show only Open or Closed stations |
| **Select Date** | Last Update Date | Filter by update date (January 2022 to November 2025) |
| **Select Time** | Last Update Time | Filter by update time |
| **RESET** | Report bookmark | Restore the default view of the dashboard |

For example, selecting **Marseille** and the **Closed** status shows the stations behind its 52 closures on the map, while the KPI cards update to the capacity and availability of that selection.

---

## 📈 Key Business Questions

| Question | Answer from the dashboard |
|---|---|
| How many stations does the network have? | 1,028 unique stations in 25 cities |
| How much stand capacity is free? | 10.5K of 19.4K stands (54.0%) are free; 46.0% are occupied |
| How many bikes are available? | 6.0K bikes, equal to 30.7% of stand capacity |
| Which city has the most stations? | Lyon, with 419 stations (40.8%) |
| How many stations are Open or Closed? | 913 Open (88.8%) and 115 Closed (11.2%) |
| Where are most closures? | Marseille (52) and Cergy-Pontoise (32) account for 84 of 115 |
| Which cities have the lowest bike availability? | Rouen (0.4%), Cergy-Pontoise (1.9%), Mulhouse (2.4%) and Marseille (2.5%) |
| How many Open stations have no bikes? | 273 stations, or 29.9% of Open stations |
| Which cities have the highest parking occupancy? | Marseille (64.7%) and Seville (61.4%) among the larger cities |
| How are banking facilities distributed? | 190 Banking stations, 67.4% of them in Marseille |

---

## 🚀 Recommendations for Further Improvement

### Business recommendations

1. **Replenish bikes where availability is near zero:** Marseille, Cergy-Pontoise, Mulhouse and Rouen have bike availability below 3%. In Cergy-Pontoise most stands are free (7.0% occupancy), which points to a bike-supply gap.
2. **Investigate closed stations in Marseille and Cergy-Pontoise:** They account for 84 of the 115 closures, and closed stations hold 9.6% of total stand capacity.
3. **Act on open stations with no bikes:** 273 Open stations report zero available bikes. A replenishment alert would help refill them quickly.
4. **Check stand usage in Marseille:** It has 64.7% occupancy but only 2.5% bike availability and 40.3% of its stations closed. Inspect whether occupied stands hold faulty or unrentable bikes.
5. **Use Lyon as an operating benchmark:** Lyon has the largest network (419 stations), 37.5% bike availability and only 1.9% of stations closed.
6. **Review banking-facility coverage:** Banking facilities are concentrated in Marseille, while Bruxelles-Capitale, Seville and Dublin have none.
7. **Monitor data freshness:** 135 stations (13.1%) have a last update in 2022.

---

## 🧠 Key Learnings

- Cleaning and shaping raw data in **Power Query**: renaming, splitting columns, changing data types, standardizing values and removing duplicates.
- Building a clean **data model** with a measures table, a calculated column and a date relationship.
- Writing **DAX measures** for distinct counts, filtered counts (`CALCULATE`) and ratios (`DIVIDE`).
- Designing a **summary-to-detail dashboard** with KPI cards, a gauge, donut, pie, bar and column charts, a map, slicers and a reset bookmark.
- Validating results against the source data and documenting data-quality issues, such as duplicate rules, inconsistent capacity values and stale timestamps.
- Turning dashboard results into **business insights and recommendations**.

---

## 📁 Repository Structure

```text
Bike_Sharing_Station_Performance_Analysis/
│
├── Analysis_Report/
│   └── Bike_Sharing_Station_Performance_Analysis_Report.pdf
│
├── PowerBI_Project/
│   └── Bike_Sharing_Station_Performance_Analysis_Dashboard.pbix
│
├── PowerQuery_Images/
│   ├── Power_Query_1.png
│   └── Power_Query_2.png
│
├── Raw_Dataset/
│   └── Bike_Sharing_Station_Raw_Dataset.xlsx
│
├── Bike_Sharing_Station_Dashboard.png
│
└── README.md
```

---

## 📷 Project Screenshots

### Power BI Dashboard

![Bike Sharing Station Performance Analysis Dashboard](Bike_Sharing_Station_Dashboard.png)

---

## 🏁 Conclusion

The Bike Sharing Station Performance Analysis dashboard gives a clear view of network capacity, availability, station status and geographic coverage. It covers 1,028 stations and 19.4K stands, with 30.7% bike availability, 54.0% parking availability and 46.0% parking occupancy. Of the stations, 913 are Open, and Lyon holds 419.

Most of the 115 closed stations are in Marseille and Cergy-Pontoise, which also have bike availability below 3%. In addition, 273 Open stations have no available bikes. Before the figures are used for formal reporting, the duplicate rule should keep the latest update per station, and four stations with inconsistent capacity values should be corrected.

---

## 👤 Author

**Manikandan S**

Aspiring Data Analyst | Advanced Excel | SQL | Power BI | Tableau | Python | Data Visualization & Business Insights

* 🔗 LinkedIn: [https://www.linkedin.com/in/manikandan042/](https://www.linkedin.com/in/manikandan042/)
* 💻 GitHub: [https://github.com/ManikandanSuriyakumar](https://github.com/ManikandanSuriyakumar)
* 📧 Email: manisuriyakumar042@gmail.com

---

## 🙏 Acknowledgement

This project was developed as a hands-on learning exercise to demonstrate data preparation, transformation, aggregation, modeling workflows and Dashboard & Reports in Microsoft Power BI using Bike Sharing Station datasets and Data Models.

⭐ If you found this project helpful, consider giving the repository a star!
