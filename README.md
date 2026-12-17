# ✈️ SkyRoutes Profit Lab — Revenue, Cost, Profit & Occupancy Analytics Dashboard

**SQL and Power BI Project for Airline Route Analysis, DAX KPIs, Interactive Filtering & Geographic Reporting**

> *"Turn raw flight records into clear insights and smarter route decisions."*

**Author:** Gosai Kishal  
**Project File:** `RouteProfitDashboard.pbix`

---

## 📋 Table of Contents

- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🔄 Project Workflow](#-project-workflow)
- [📥 Part A — Dataset & Preparation](#-part-a--dataset--preparation)
- [📊 Part B — Analysis, Visualisation & Dashboard](#-part-b--analysis-visualisation--dashboard)
- [🧰 Tech Stack](#-tech-stack)
- [📈 Results & Insights](#-results--insights)
- [🚀 How to Use](#-how-to-use)
- [🏆 Advantages](#-advantages)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)
- [🔗 Project Files](#-project-files)

---

## 📌 Overview

**SkyRoutes Profit Lab** analyses **10,000 flights** across **44 routes**, **16 airports** and **9 countries**, covering **January 2025 – December 2025**.

SQL is used to explore route performance, and an interactive Power BI dashboard presents revenue, operational cost, profit and seat occupancy.

This project demonstrates how to:

- Create a MySQL database and load flight data from CSV.
- Analyse routes using aggregation, `GROUP BY`, `HAVING`, `CASE` and window functions.
- Build KPI cards, a gauge, bar and column charts, a line chart and a map in Power BI.
- Filter the report by route, aircraft type and flight date.

---

## 🎯 Problem Statement

**Objective:** Identify which airline routes make or lose money, how full the flights are, and how profit changes over time.

| Task | Skills Tested | Project Implementation |
|---|---|---|
| 1. Data Import | SQL, CSV loading | `AirlineRoutes` table in `SkyRoutesDB` |
| 2. Route Analysis | Aggregation | Flight count and average revenue, cost and profit |
| 3. Loss Detection | `HAVING` | Routes with negative average profit |
| 4. Occupancy | Calculated ratios | Seats sold ÷ seats available |
| 5. Route Comparison | `CASE` | Domestic vs international |
| 6. Ranking | Window functions | Revenue per flight minute |
| 7. Dashboard | Power BI, DAX | KPIs, charts, map and slicers |

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 💰 Total Revenue | Revenue from all selected flights |
| 🧾 Total Cost | Operational cost of all selected flights |
| 📈 Total Profit | Revenue minus operational cost |
| 💺 Occupancy Rate | Gauge showing seats filled |
| 🏆 Top 10 Routes | Most profitable routes |
| ⚖️ Cost vs Revenue | Comparison for each route |
| 📉 Profit Trend | Line chart of profit |
| 🌍 Route Map | Airport locations on a map |
| 🎚️ Slicers | Route, aircraft type and flight date |

---

## 🏗️ Project Structure

```text
📦 SkyRoutes-Profit-Lab/
│
├── 📄 AirlineRoutesData.csv        ← Flight dataset
├── 📄 skyRoutesAnalytics.sql       ← Database setup and analysis queries
├── 📄 RouteProfitDashboard.pbix    ← Power BI dashboard
├── 📄 RouteInsights.txt            ← Business insights notes
└── 📄 README.md                    ← Project documentation
```

---

## 🔄 Project Workflow

```text
   AirlineRoutesData.csv
            │
     ┌──────┴──────┐
     ▼             ▼
  MySQL         Power BI
  Analysis      Data Model & DAX
     │             │
     │             ▼
     │         Dashboard
     └──────┬──────┘
            ▼
     Business Insights
```

---

## 📥 Part A — Dataset & Preparation

### 📝 1. Dataset

The dataset has **10,000 rows** and **17 columns**, with no missing values and a unique `FlightID` for every row.

| Column Group | Columns |
|---|---|
| Flight | `FlightID`, `FlightDate`, `FlightDurationMins`, `AircraftType` |
| Route | `RouteCode`, `Origin`, `Destination`, `OriginCountry`, `DestinationCountry` |
| Capacity | `SeatsAvailable`, `SeatsSold` |
| Finance | `Revenue`, `OperationalCost` |
| Location | `OriginLatitude`, `OriginLongitude`, `DestinationLatitude`, `DestinationLongitude` |

**Aircraft types:** Airbus A320, Airbus A321, Airbus A350, ATR 72, Boeing 737-800 and Boeing 787-9.

### 🧹 2. Database Preparation

- Created the `SkyRoutesDB` database and the `AirlineRoutes` table.
- Set `FlightID` as the primary key.
- Loaded the CSV using `LOAD DATA LOCAL INFILE`.
- Converted `FlightDate` to the `DATE` type.

---

## 📊 Part B — Analysis, Visualisation & Dashboard

### 🧮 3. SQL Analysis

| No. | Query |
|---|---|
| 1 | Top 10 routes by number of flights |
| 2 | Average revenue, cost and profit per route |
| 3 | Routes with negative average profit |
| 4 | Seat occupancy percentage per route |
| 5 | Monthly profit per route |
| 6 | Domestic vs international performance |
| 7 | Route ranking by revenue per flight minute |

### 💳 4. Dashboard Measures

| Measure | Meaning |
|---|---|
| Total Revenue | Sum of revenue |
| Total Cost | Sum of operational cost |
| Total Profit | Total revenue minus total cost |
| Occupancy % | Share of available seats that were sold |

### 📉 5. Visuals & Filters

| Type | Details |
|---|---|
| KPI Cards | Total Revenue, Total Cost, Total Profit |
| Gauge | Average Occupancy Rate |
| Bar Chart | Top 10 Profitable Routes |
| Column Chart | Cost vs Revenue per route |
| Line Chart | Profit trend by day of month |
| Map | Destination airport locations |
| Slicers | Route Code, Aircraft Type, Flight Date |

---

## 🧰 Tech Stack

| Tool / Feature | Purpose |
|---|---|
| 🗄️ MySQL | Data storage and SQL analysis |
| 📊 Power BI Desktop | Interactive dashboard |
| 🧮 DAX | KPI measures |
| 📄 CSV | Source data |

---

## 📈 Results & Insights

### Overall Performance

| Metric | Value |
|---|---|
| Total flights | 10,000 |
| Total revenue | 9.35 billion |
| Total operational cost | 1.88 billion |
| Total profit | 7.47 billion |
| Seat occupancy | 80.49% |

### Top 5 Routes by Total Profit

| Route | Total Profit |
|---|---|
| JFK-BOM | 593.4 million |
| BOM-JFK | 476.6 million |
| DEL-LHR | 323.9 million |
| MAA-DEL | 319.9 million |
| BLR-DEL | 319.1 million |

### Loss-Making Routes

| Route | Total Loss |
|---|---|
| DEL-BLR | 66.8 million |
| BLR-KUL | 24.4 million |
| BOM-DXB | 20.5 million |

### Domestic vs International (Average per Flight)

| Route Type | Revenue | Cost | Profit |
|---|---|---|---|
| Domestic | 601,285 | 121,026 | 480,259 |
| International | 2,250,085 | 453,001 | 1,797,085 |

💡 **Key Insights**

- International flights earn about 3.7 times more average profit per flight than domestic flights.
- Monthly profit ranged from 553 million (September) to 684 million (June).
- DEL-BLR has the most flights (357) but is also the largest loss-making route.
- DEL-NRT has the highest seat occupancy at 83.72%.

---

## 🚀 How to Use

### SQL

1. Open `skyRoutesAnalytics.sql` in a MySQL client with local file loading enabled.
2. Change the CSV path in the `LOAD DATA LOCAL INFILE` statement to your own location.
3. Run the script from top to bottom.

### Power BI

1. Open `RouteProfitDashboard.pbix` in Microsoft Power BI Desktop.
2. If refreshing the data, point the source to your copy of `AirlineRoutesData.csv`.
3. Use the Route Code, Aircraft Type and Flight Date slicers to filter the report.

---

## 🏆 Advantages

| Advantage | Detail |
|---|---|
| 🎯 Decision-Ready | Highlights profitable and loss-making routes |
| 🔍 Two Layers of Analysis | SQL queries and visual dashboard |
| 🎚️ Interactive | Filter by route, aircraft and date |
| 🌍 Geographic View | Shows the spread of the route network |

---

## 👤 Author

**Gosai Kishal**  
🎓 Student | Power BI & Data Analysis Enthusiast

**🛠️ Skills Demonstrated:** SQL, Data Analysis, DAX Measures, Data Visualisation, Interactive Dashboards

> *"Good dashboards don't just show data — they make the next question easier to ask."*

---

## Screenshot
![alt text]({BB9EA9A6-6C7B-46B9-BD9B-F53F9F5A61D1}.png)


## 🙏 Acknowledgements

- **Dataset:** Airline routes flight dataset
- **Tools:** MySQL and Microsoft Power BI Desktop

---

## 🔗 Project Files

- [Dataset](AirlineRoutesData.csv)
- [SQL Script](skyRoutesAnalytics.sql)
- [Power BI Dashboard](RouteProfitDashboard.pbix)
- [Business Insights](RouteInsights.txt)

---

Made with ❤️ and ☕

**Last updated:** 17 December 2026