# 🚚 Logistics Control Tower Dashboard (Big Data Project)

## 📊 Project Overview
This project demonstrates an end-to-end **Supply Chain Analytics pipeline** using **PySpark and Power BI**. It processes logistics data to analyze delivery performance, route efficiency, and inventory trends, enabling data-driven decision-making.

---

## 🎯 Objectives
- Monitor delivery performance (ETA vs Actual)
- Identify inefficient routes
- Analyze inventory trends over time
- Build an interactive dashboard for business insights

---

## 🧠 Solution Architecture

Raw Data (CSV)
↓
PySpark (Distributed Processing)
↓
Parquet (Optimized Storage)
↓
CSV (Final Output)
↓
Power BI Dashboard (Visualization)

---

## ⚙️ Technologies Used

- 🐍 Python
- ⚡ PySpark
- 📂 Pandas
- 📊 Power BI
- 🗄️ Parquet (Columnar Storage)

---

## 🔄 Project Workflow

### 🔹 1. Data Ingestion
- Loaded raw CSV data into PySpark
- Validated schema and data quality

### 🔹 2. Data Processing
- Calculated **delivery delay (ETA vs Actual)**
- Aggregated data by route
- Performed distributed computations

### 🔹 3. Optimization
- Analyzed Spark DAG execution plan
- Identified shuffle operations
- Applied **repartitioning** for performance improvement

### 🔹 4. Feature Engineering
- Rolling average of inventory
- Running total of inventory

### 🔹 5. Data Export
- Converted processed data into CSV for visualization

### 🔹 6. Visualization
- Built Power BI dashboard with KPIs and charts

---

## 📊 Dashboard Features

- 📌 Average Delay KPI
- 📌 Total Shipments KPI
- 📌 Average Inventory KPI
- 📊 Route Efficiency Analysis (Top 5 worst routes)
- 📈 Inventory Trends Over Time
- 📉 Rolling Average Inventory Trend
- 📦 Cumulative Inventory Growth
- 🎛️ Interactive Filters (Route & Warehouse)

---

## 🔍 Key Insights

- Identified routes with **high delivery delays**
- Observed **inventory demand patterns**
- Rolling average revealed **short-term trends**
- Running total showed **inventory growth over time**

---

## 🚀 Business Impact

- Improved visibility into logistics performance
- Enables route optimization
- Supports inventory planning
- Helps in reducing delivery delays

---

## 📈 Scalability

This solution uses **PySpark distributed processing**, allowing it to scale efficiently with increasing data volumes (10x or 100x growth) by adding more compute resources.

---

## 🎤 Conclusion

This project showcases how **Big Data technologies** can be leveraged to build scalable analytics solutions for supply chain optimization, combining data engineering, analytics, and visualization.

---

## 🙌 Author

- Drishan Vig


