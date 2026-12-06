# Heavy Supplier, Inventory & Warehouse Analytics (12-Week Applied Project)

> **Execution Mode:** Solo End-to-End Delivery — Independently executed across Data Engineering, Statistical & Predictive Analytics, Business Intelligence (Power BI), and Supply Chain Strategy.  
> **Tech Stack:** Power BI Desktop · Data Modeling · ABC/Pareto & RFM Segmentation · Time-Series Demand Forecasting · Git/GitHub

---

## 📌 Business Problem & Objective
Warehouses managing heavy industrial components often operate reactively, leading to capital locked in excess stock, uneven regional operating costs, and limited visibility into supplier reliability and customer churn. Using **6 years of ERP transactional data (2019–2025)** across **6 regional branches, 8 suppliers, 30 heavy-machinery SKUs, and 500 customers**, this project builds an end-to-end warehouse intelligence framework to optimize inventory levels, evaluate operational efficiency, and forecast future demand.

---

## 📊 Power BI Executive Dashboard (`/Dashboard`)
The interactive 3-page report (**`Warehouse_Analytics_Dashboard.pbix`**) and high-resolution page previews are available in the **`/Dashboard`** folder:

1. **Page 1 — `Executive & Inventory`:**  
   Tracks top-level KPIs (**₹2,296 Cr** Total Revenue, **₹28,046 Cr** Excess Stock Value, **18K** Total Orders), SKU-level ABC revenue Pareto breakdown, and warehouse overstock status across all 180 SKU-branch combinations.
   <img width="811" height="292" alt="image" src="https://github.com/user-attachments/assets/fe0f08c3-6271-4665-ad5d-30d29c8b7ffc" />

2. **Page 2 — `Branch & Supplier`:**  
   Benchmarks regional sales revenue across all 6 hubs, monitors Supplier On-Time Delivery (OTD) rates (`SUP0001`–`SUP0008`), and compares branch-level operating cost ratios.
   <img width="811" height="402" alt="image" src="https://github.com/user-attachments/assets/aa49d1fa-ca16-4f1e-8874-db826ae037e7" />

3. **Page 3 — `RFM & Forecast`:**  
   Visualizes 500-customer behavioral segmentation (*Champions, Loyal, Potential/Mid, At-Risk*) alongside historical monthly revenue (2019–2024) and a 6-month projected demand forecast (Jan–Jun 2025).
   <img width="812" height="310" alt="image" src="https://github.com/user-attachments/assets/bb75849e-435f-4fe5-9dc8-bc464107a5b7" />


---

## 🔍 Key Business Findings
- **ABC Revenue Concentration:** **9 Class-A products** (led by *Engine Block EB-600* and *Transmission Assembly TA-800*) generate **78.5%** of total revenue.
- **Severe Overstock Exposure:** **100% (180/180)** of SKU-branch pairs exceed optimal stock thresholds, locking **₹28,046 Cr** in excess working capital.
- **Regional Branch Efficiency:** **Chennai South Hub** leads revenue at **₹468.22 Cr** with the lowest operating cost ratio (**59.96%**), whereas **Ahmedabad West Hub** records the highest operating cost ratio (**62.17%**) against a network average of **60.76%**.
- **Supplier Reliability:** Suppliers maintain an average **84.9%** On-Time Delivery (OTD) rate with an average replenishment lead time of **17.9 days**.
- **Customer Segmentation (RFM):** Out of 500 customers, **27.4% (137)** are *Potential/Mid*, **26.8% (134)** are *Champions*, **23.0% (115)** are *At-Risk*, and **22.8% (114)** are *Loyal*.
- **6-Month Demand Outlook:** Projected revenue of **₹179.21 Cr** over the next 6 months (Jan–Jun 2025).

---

## 💡 Strategic Recommendations
1. **Working Capital Release:** Tighten reorder points and pause replenishment on overstocked Class-C items to free up locked inventory capital without impacting Class-A service levels.
2. **Branch Cost Optimization:** Audit logistics and overhead workflows at *Ahmedabad West Hub* (62.17% op-cost ratio) by adopting operational benchmarks from *Chennai South Hub* (59.96%).
3. **Proactive Customer Retention:** Launch targeted account-retention outreach and volume incentives for the **115 At-Risk customers** (23% of the customer base) to prevent revenue churn.
4. **Supplier SLA Enforcement:** Introduce lead-time buffer adjustments and quarterly SLA reviews for suppliers falling below the 85% OTD benchmark.

---

## 🗓️ 12-Week Sprint Execution Roadmap (`week-01` to `week-12`)

| Sprint / Folder | Focus Area | Key Activities & Deliverables |
| :--- | :--- | :--- |
| **`week-01`** | **Project Setup & Data Profiling** | Defined business KPIs, audited raw ERP schemas across 12 transactional tables, and documented data types, primary keys, and data quality gaps. |
| **`week-02`** | **Data Cleaning & Integration** | Standardized formats, handled anomalies, joined transactional headers/lines, and built validated master datasets for downstream analysis. |
| **`week-03`** | **Exploratory Data Analysis (EDA)** | Established baseline metrics across 6 years (₹2,296 Cr revenue, 18K orders) and analyzed category-level sales velocity and regional distributions. |
| **`week-04`** | **ABC / Pareto Product Analysis** | Ranked all 30 heavy components by cumulative revenue contribution, isolating the 9 Class-A SKUs driving 78.5% of revenue. |
| **`week-05`** | **Inventory Health & Overstock Audit** | Evaluated current stock against maximum capacity thresholds across 180 SKU-branch pairs, quantifying ₹28,046 Cr in excess stock. |
| **`week-06`** | **Safety Stock & Reorder Optimization** | Calculated demand variability, lead-time buffers, optimal safety stock levels, and revised reorder points to prevent over-procurement. |
| **`week-07`** | **Warehouse & Branch Benchmarking** | Compared regional throughput, revenue generation, and operating cost ratios across all 6 hubs (*Chennai, Kolkata, Ahmedabad, Delhi, Pune, Hyderabad*). |
| **`week-08`** | **Supplier Reliability & OTD Analysis** | Evaluated 8 core suppliers (`SUP0001`–`SUP0008`) on On-Time Delivery (84.9% avg) and lead-time consistency (17.9 days avg). |
| **`week-09`** | **Customer RFM Segmentation** | Scored 500 customers on Recency, Frequency, and Monetary value to classify *Champions, Loyal, Potential/Mid,* and *At-Risk* cohorts. |
| **`week-10`** | **6-Month Demand Forecasting** | Built a time-series demand projection model using 2019–2024 historical trends, forecasting ₹179.21 Cr revenue for Jan–Jun 2025. |
| **`week-11`** | **Power BI Executive Dashboard** | Designed and published the 3-page interactive Power BI report (`Executive & Inventory`, `Branch & Supplier`, `RFM & Forecast`). |
| **`week-12`** | **Executive Synthesis & Portfolio Delivery** | Compiled final strategic recommendations, verified all weekly Scrum notes, and finalized repository documentation for stakeholder review. |

---

## 📁 Repository Structure
- **`Dashboard/`** — Interactive Power BI report (`Warehouse_Analytics_Dashboard.pbix`) and high-resolution dashboard screenshots.
- **`week-01/` to `week-12/`** — Weekly sprint folders containing processed analytical outputs, scripts/workbooks, and Scrum `sprint_notes.md`.
- **`README.md`** — Full project documentation, executive findings, and 12-week sprint roadmap.
