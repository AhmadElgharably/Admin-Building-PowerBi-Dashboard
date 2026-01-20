# Construction Project Performance (Administrative Building Dashboard)

## 🎯 Project Overview
This project involves a comprehensive **Data Analysis and Visualization** of an Administrative Building construction project. The goal was to transform complex scheduling data from **Primavera P6** into an interactive Power BI dashboard to monitor project health, track progress, and provide actionable insights for project management.

## 🖼️ Dashboard Preview
![alt text](/Image/Image%20of%20Admin%20Building%20Dashboard.png)

## 📊 Key Performance Indicators (KPIs)
As of the status date (**18 Jan 2026**), the dashboard highlights critical metrics:
* **Budget Total Cost:** 178.00M
* **Planned Value (PV):** 95.18M
* **Earned Value (EV):** 62.07M
* **Schedule Performance Index (SPI):** **0.65** (Indicating the project is currently behind schedule).
* **Original Duration:** 389 Days.

## 🔍 Technical Features & Insights
### 1. Performance Tracking (S-Curve)
The **Planned Value vs. Earned Value (S-Curve)** visualizes the cumulative performance over time. A significant divergence is noted starting from Nov 2025, showing a widening gap between planned and actual progress.

### 2. Schedule Health (SPI Gauge)
The SPI gauge provides an instant health check. An SPI of **0.65** alerts stakeholders that the project is only progressing at 65% of its planned velocity.

### 3. Work Breakdown Structure (WBS) Analysis
The **Budget Distribution by WBS** identifies high-value work packages such as *Site Mobilization* and *Vertical & Slab* works. Analyzing these against the **Status Donut Chart** (where **64.27%** of activities are "Not Started") reveals the root cause of the current delay.

## 🛠️ Tools & Skills Used
* 📂 **Data Source:** Primavera P6 (XER/Excel Export).
* 🧹 **ETL Process:** Power Query for data cleaning and transformation.
* 🔗 **Modeling:** Building relationships between Baseline and Actual datasets.
* 🔢 **Calculations:** DAX (Data Analysis Expressions) for SPI, EV, and PV measures.
* 🎨 **Visualization:** Power BI (Custom Gauges, S-Curves, and Interactive Slicers).

## 💡 Conclusion
The dashboard acts as a decision-making tool, identifying that the project requires immediate acceleration in the "Not Started" high-budget activities to recover a **33M variance** in Earned Value.

---
**Author:** [ِ Ahmed Elgharably ]
**Role:** Project Data Analyst | Plannig Engineer