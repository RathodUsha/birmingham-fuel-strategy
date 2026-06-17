# birmingham-fuel-strategy
#  West Midlands Public Fuel & EV Infrastructure Strategy

An advanced data analytics project exploring market pricing anomalies, cost distributions, and local forecourt infrastructure across the West Midlands using Python, Advanced SQL (SQLite), and Power BI geographic mapping.

##  Project Overview
This project analyzes live retail fuel data sourced from the **Birmingham City Observatory** and the national Fuel Finder service. By normalizing a flat, multi-column government schema into a relational star-schema database, this analysis isolates regional pricing outliers and identifies the most competitive energy networks for consumers and public sector planning.

##  Tech Stack & Skills Used
- **Data Engineering & ETL:** Python (Pandas)
- **Advanced Relational Database Querying:** SQL (SQLite)
- **Advanced SQL Concepts:** Common Table Expressions (CTEs), Window Functions (`DENSE_RANK`), Correlated Subqueries
- **Geographic Information Systems (GIS):** Power BI Desktop Mapping

##  Advanced Data Pipeline Steps

### 1. Schema Normalization & ETL (`clean_and_pivot.py`)
- Extracted raw multi-column government forecourt data.
- Structured a clean relational database (`birmingham_fuel.db`) by separating static properties into a dimension table (`stations_dim`) and pivoting flat fuel columns into a structured, transactional metrics table (`fuel_prices_fact`).

### 2. Advanced SQL Analytics (`advanced_analytics.sql`)
- **District Price Optimization:** Utilized **Window Functions (`PARTITION BY` and `DENSE_RANK`)** to dynamically isolate the single cheapest station within each individual local council jurisdiction for every fuel type.
- **Market Anomaly Detection:** Implemented **Correlated Subqueries** to compute live city-wide brand averages, successfully flagging local stations charging a massive premium (up to 94p per liter) relative to their own corporate brand baseline.

### 3. Power BI Geographic Strategic Dashboard
- Rendered spatial distributions using precise Latitude/Longitude plot matrices on an interactive map.
- Added brand performance charts evaluating the financial spread between supermarket fuel stations and major multinational oil operators.
- Deployed dynamic multi-slicers allowing planners to drill down instantly by Local Authority and Fuel Classification.

##  Key Business & Infrastructure Findings
1. **The Brand Variance Trap:** Independent operators operating under national brand names (e.g., Murco, Texaco) frequently show drastic upward pricing anomalies, charging significantly higher premiums than city-wide corporate averages.
2. **Supermarket Dominance:** Wholesale and supermarket hubs (e.g., Costco, Tesco, Morrisons) consistently anchor the lowest cost spectrums across Birmingham, Coventry, and Dudley, driving regional price competition.
