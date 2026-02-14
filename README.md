# VANTAGE: 5G Strategy & Performance Analytics

### *Assessing National 5G Strategy Alignment with Real-World Network Performance*

## 📌 Project Overview

**VANTAGE** is a strategic analytics initiative designed to evaluate how effectively national 5G policies translate into real-world network performance. By integrating **GSMA’s 5G Strategy Index** with large-scale **Ookla network telemetry** (~500k data points), the project identifies "Efficiency Frontiers"—markets where infrastructure investment translates most effectively into user experience.

The analysis spans **300 strategic urban hubs** globally over the period **2024 Q4 – 2025 Q3**.

---

## 🛠️ The V.A.N.T.A.G.E. Framework

The project structures insights across seven interconnected dimensions:

* **Velocity (V):** Measures rollout momentum through temporal speed progression.
* **Alignment (A):** Evaluates the gap between national strategy and observed performance.
* **Network (N):** Examines technical quality via download, upload, and latency relationships.
* **Tiering (T):** Classifies markets into performance tiers (Tier 1–4) for benchmarking.
* **Analytics (A):** Applies derived KPIs such as Efficiency Scores and Stability Indices.
* **Geospatial (G):** Maps spatial distribution of network quality across global urban hubs.
* **Efficiency (E):** Identifies high-return regions through performance-to-investment analysis.

---

## 🏗️ Project Structure & Data Flow

The repository contains a full end-to-end pipeline from raw data ingestion to executive visualization.

### 📂 Repository Contents

* **`Bridge.ipynb`**: The ingestion engine. Handles cloud data extraction, geographic normalization (Alpha-2 to Alpha-3 ISO), and city-level aggregation.
* **`Vantage.ipynb`**: The analytical core. Performs feature engineering, Z-Score normalization, and stratified sampling (~100k rows) for optimized EDA.
* **`Vantage.pbix`**: The 5-page Power BI Executive Dashboard.
* **`ookla_5g_2025.csv`**: Processed telemetry data.
* **`5GI_Data_Download.xlsx`**: GSMA 5G Strategy Index source data.
* **`Vantage_Logo.png`**: Vantage project Logo. 
---

## 🧪 Methodology & Technical Rigor

Using tile-level telemetry, we merged policy scores with real-world results to compute the **Strategy Alignment Gap** ().

**Key Technical Steps:**

1. **Normalization:** Standardized disparate metrics using Z-Score Normalization:


2. **Feature Engineering:** Derived proprietary KPIs including **Network Efficiency** and **Market Volatility**.
3. **Data Bridging:** Synchronized temporal data from GSMA (2023-2025) with Ookla quarterly telemetry.

---

## 📈 Key Analytical Insights

* **The "Alignment Gap":** Strong policy frameworks (High GSMA Index) do not always guarantee superior performance. Several Tier-2 "Rising Stars" deliver higher marginal utility per policy point than Tier-1 markets.
* **Efficiency Frontiers:** Spectrum availability emerged as the most influential policy dimension correlated with real-world throughput.
* **Risk Metrics:** Market volatility (speed variance) was found to drive investment risk more significantly than median peak speeds.

---

## 🚀 How to Use

1. **Data Processing:** Run `Bridge.ipynb` to update raw telemetry, followed by `Vantage.ipynb` to generate the analytical dataset.
2. **Visualization:** Open `Vantage.pbix` in Power BI Desktop to explore the 5-page **Alignment Matrix** and **Executive Overview**.
3. **Analysis:** View the final outputs in the `data_processed` folder for city-level ROI and Stability indices.

---

## 👨‍💻 Roles & Responsibilities

* **Lead Data Analyst:** Data architecture, ETL pipeline design (Python), and feature engineering.
* **Strategy Analyst:** KPI design, comparative policy analysis, and Power BI dashboard optimization.

---

## 📝 Conclusion

VANTAGE moves beyond surface-level benchmarking to expose the efficiency, risk, and opportunity across global 5G markets. It provides a replicable model for evidence-based infrastructure evaluation.

---

### ✅ Final Repository Audit

* **6 Files Changed**
* **100% Documentation Coverage**
* **Verified Power BI Schema Integration**
