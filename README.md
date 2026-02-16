# 🚕 Urban Pulse: Fleet Optimization via Spatiotemporal Analysis

## 📌 Project Overview
This project analyzes six months of Uber pickup data in New York City to identify high-demand time windows and geographic hotspots.

The objective is to optimize fleet allocation and improve operational efficiency using time-series and geospatial analysis.

---

## 🎯 Key Findings

- Demand peaks at 5 PM during weekday rush hours.
- Thursday records the highest total pickup volume.
- Manhattan emerges as the dominant high-density demand zone.

---

## 📊 Analysis Performed

- Data ingestion and cleaning (duplicate removal, geospatial filtering)
- Feature engineering (Hour, Day of Week, Rush Hour flag)
- Temporal demand analysis
- Base market share comparison
- Geospatial density mapping (Hexbin visualization)
- K-Means clustering for demand zone segmentation

---

## 🧠 Business Recommendations

- Increase driver incentives between 4–7 PM on weekdays.
- Allocate higher fleet density within Manhattan during peak hours.
- Use cluster-based zone allocation to improve dispatch efficiency.

---

## 🛠 Tools Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

