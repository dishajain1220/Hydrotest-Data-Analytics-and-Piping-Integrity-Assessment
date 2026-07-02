# 🔧 Hydrotest Data Analytics & Piping Integrity Assessment using Excel and SQL

An end-to-end engineering data analytics project focused on evaluating the integrity of industrial process pipelines through hydrotest inspection data. The project combines **Microsoft Excel**, **MySQL**, and **Statistical Analysis** to assess hydrotest performance, identify failure trends, perform root cause analysis, and generate engineering insights that support quality assurance and pipeline reliability.

---

## 📌 Project Overview

Hydrotesting is the final quality assurance process performed before commissioning industrial process pipelines. It verifies that pipelines can safely withstand pressures above their normal operating conditions while ensuring leak-tightness and structural integrity.

This project analyzes a comprehensive hydrotest dataset using engineering calculations, SQL queries, and statistical visualization to identify operational trends, evaluate hydrotest performance, detect failure patterns, and recommend corrective actions for improving pipeline quality and reducing rework.

---

## 🎯 Project Objectives

- Evaluate the integrity of industrial pipelines using hydrotest inspection data.
- Analyze hydrotest performance across multiple process units.
- Identify pass/fail trends and pressure drop behavior.
- Perform SQL-based engineering analysis for quality monitoring.
- Conduct statistical analysis and data visualization.
- Identify root causes of hydrotest failures.
- Generate actionable recommendations for improving pipeline reliability.
- Demonstrate the application of engineering data analytics in quality assurance.

---

# 📂 Dataset Overview

The project uses a simulated industrial hydrotest dataset consisting of **5,000+ hydrotest inspection records** collected from multiple process units. After preprocessing and validation, **1,485 high-quality hydrotest packages** were selected for detailed statistical analysis and visualization. :contentReference[oaicite:0]{index=0}

### Dataset Features

- Line Number
- Process Unit
- Fluid Service
- Pipe Material
- Nominal Pipe Size (NPS)
- Pipe Schedule
- Design Pressure (bar)
- Hydrotest Pressure (bar)
- Holding Time (minutes)
- Pressure Drop (bar)
- Test Result (Pass/Fail)
- Leakage Status
- Package Status
- Inspector ID
- Inspection Remarks

The dataset contains both numerical and categorical engineering parameters, making it suitable for engineering analytics, SQL querying, and statistical analysis. :contentReference[oaicite:1]{index=1}

---

# 🛠 Tools & Technologies

- Microsoft Excel
- MySQL
- SQL
- Statistical Analysis
- Engineering Data Analytics
- Data Visualization

---

# ⚙️ Hydrotest Workflow

The hydrotesting process followed in this project:

```
Pipeline Fabrication
        │
        ▼
Visual Inspection
        │
        ▼
Water Filling & Air Removal
        │
        ▼
Pressure Build-Up
        │
        ▼
Pressure Holding
        │
        ▼
Leak Inspection
        │
        ▼
Pass / Fail Evaluation
        │
        ▼
Documentation & Commissioning
```

This workflow follows standard hydrotesting practices used for industrial process pipelines. :contentReference[oaicite:2]{index=2}

---

# 📊 Engineering Parameters Analyzed

- Design Pressure
- Hydrotest Pressure
- Holding Time
- Pressure Drop
- Leakage Status
- Test Result
- Pipe Material
- Pipe Size
- Fluid Service
- Inspector Performance
- Package Status

These parameters were monitored to assess pipeline strength, leak tightness, inspection quality, and project progress. :contentReference[oaicite:3]{index=3}

---

# 🔄 Project Workflow

### 1. Data Collection

- Compiled hydrotest inspection data from engineering reports and quality documentation.
- Organized the dataset in Microsoft Excel using standardized engineering units and formats. :contentReference[oaicite:4]{index=4}

---

### 2. Data Cleaning & Validation

Performed preprocessing by:

- Removing duplicate records
- Handling missing values
- Standardizing engineering units
- Validating pressure readings
- Correcting inconsistencies
- Preparing the dataset for SQL analysis

After cleaning, **1,485 validated hydrotest packages** were used for analysis. :contentReference[oaicite:5]{index=5}

---

### 3. SQL-Based Engineering Analysis

Imported the cleaned dataset into MySQL and developed analytical SQL queries to evaluate hydrotest performance.

SQL concepts used:

- SELECT
- WHERE
- GROUP BY
- ORDER BY
- COUNT()
- AVG()
- SUM()
- MAX()
- MIN()
- CASE
- HAVING
- LIMIT

These operations enabled efficient analysis of thousands of hydrotest records. :contentReference[oaicite:6]{index=6}

---

### 4. Statistical Analysis

Performed engineering analysis using:

- Pass vs Fail Distribution
- Pressure Drop Analysis
- Unit-wise Performance
- Fluid Service Analysis
- Pipe Size Analysis
- Package Completion Status
- Root Cause Analysis

---

### 5. Data Visualization

Created charts including:

- Pie Charts
- Bar Charts
- Histograms
- Scatter Plots
- Comparative Analysis Graphs

These visualizations simplified interpretation of hydrotest performance and quality trends. :contentReference[oaicite:7]{index=7}

---

# 📝 SQL Analysis Performed

The project includes analytical SQL queries to answer key engineering questions such as:

- Total Hydrotests Conducted
- Pass vs Fail Analysis
- Unit-wise Hydrotest Count
- Unit-wise Failure Analysis
- Average Pressure Drop
- Average Test Pressure by Fluid Service
- Inspector Performance Ranking
- Package Status Monitoring
- Most Common Leakage Causes
- Top 10 Highest Pressure Drops
- Pipe Size Analysis
- Holding Time Analysis
- ASME B31.3 Compliance Check
- Process Unit Performance Summary

These analyses transformed raw inspection data into meaningful engineering insights. :contentReference[oaicite:8]{index=8}

---

# 📈 Statistical Summary

| KPI | Value |
|------|-------|
| Total Hydrotest Packages | **1,485** |
| Successful Hydrotests | **1,146 (77.2%)** |
| Failed Hydrotests | **339 (22.8%)** |
| Process Units | **5** |
| Fluid Services | **5** |
| Pressure Range | **7.5 – 37.5 bar** |
| Average Pressure Drop | **0.28 bar** |
| Holding Time | **30 – 120 min** |

Data summarized from the validated analysis dataset. :contentReference[oaicite:9]{index=9}

---

# 📊 Key Engineering Insights

- 77.2% of hydrotest packages successfully passed inspection.
- 22.8% failed due to leakage, pressure loss, or quality issues.
- Chemical pipelines recorded the highest number of failures.
- Hydrocarbon pipelines had the second-highest failure rate.
- Unit U-105 showed the highest pending and retest packages.
- Most pressure drops ranged between 0.2–0.4 bar.
- Pressure drops above 0.5 bar indicate pipelines requiring immediate investigation.
- Larger pipe diameters exhibited a moderate positive correlation (r = 0.63) with pressure drop.
- Overall package completion reached 68.4%, with pending and retest packages requiring follow-up. :contentReference[oaicite:10]{index=10}

---

# 🔍 Root Cause Analysis

The study identified the primary causes of hydrotest failures:

| Failure Cause | Contribution |
|---------------|-------------:|
| Weld Joint Leakage | 35% |
| Flange Leakage | 25% |
| Valve Leakage | 15% |
| Excessive Pressure Drop | 12% |
| Material Defects | 8% |
| Human/Procedural Errors | 5% |

The analysis showed that weld joint defects and flange leakage together accounted for nearly **60% of hydrotest failures**, making them the most critical quality improvement areas. :contentReference[oaicite:11]{index=11}

---

# 💡 Recommendations

- Improve welding quality through qualified welders and NDT.
- Follow proper flange assembly and bolt torque procedures.
- Regularly calibrate hydrotest pumps and pressure gauges.
- Digitize hydrotest records using Excel, SQL, and Power BI.
- Increase inspection frequency for Chemical and Hydrocarbon pipelines.
- Monitor recurring defects using engineering data analytics.
- Train inspection personnel on ASME B31.3 requirements.
- Implement a data-driven quality assurance system for continuous monitoring. :contentReference[oaicite:12]{index=12}

---

# 🚀 Skills Demonstrated

- Engineering Data Analytics
- SQL Query Development
- Microsoft Excel
- Data Cleaning & Validation
- Statistical Analysis
- Root Cause Analysis
- Engineering Reporting
- Quality Assurance
- Pipeline Integrity Assessment
- Data Visualization
- Mechanical Engineering Analytics
- Industrial Process Analysis

---

# 📁 Repository Structure

```
Hydrotest-Data-Analytics/
│
├── Dataset/
│   └── Hydrotest_Dataset.xlsx
│
├── SQL/
│   └── Hydrotest_SQL_Queries.sql
│
├── Reports/
│   └── Hydrotest Data Analytics and Piping Integrity Assessment.pdf
│
├── Charts/
│   ├── Pass_vs_Fail.png
│   ├── Pressure_Drop_Distribution.png
│   ├── Unit_Performance.png
│   ├── Fluid_Service_Failures.png
│   ├── Pipe_Size_vs_Pressure_Drop.png
│   └── Package_Status.png
│
├── Images/
│   └── Dashboard.png
│
├── README.md
└── LICENSE
```

---

# 📸 Project Screenshots

## Hydrotest Dashboard

> Add your dashboard screenshot here.

```
Images/Dashboard.png
```

---

## Statistical Analysis Charts

- Pass vs Fail Distribution
- Pressure Drop Distribution
- Unit-wise Performance
- Failure by Fluid Service
- Pressure Drop vs Pipe Size
- Package Status

```
Charts/
```

---

# 🎥 Project Walkthrough Video

A complete walkthrough covering:

- Project Overview
- Hydrotesting Methodology
- Dataset Description
- Excel Data Cleaning
- SQL Analysis
- Statistical Analysis
- Engineering Insights
- Root Cause Analysis
- Recommendations

📹 **Video Location**

```
Walkthrough Video/Hydrotest Project Walkthrough.mp4
```

*(You can also upload the walkthrough to YouTube and include the link here.)*

---

# 📈 Project Outcome

This project demonstrates how engineering data analytics can improve industrial quality assurance by integrating **Microsoft Excel**, **SQL**, and **statistical analysis**. The analysis successfully evaluated pipeline integrity, identified hydrotest failure trends, highlighted critical quality issues, and provided data-driven recommendations to reduce rework, improve hydrotest success rates, and enhance the safety and reliability of industrial piping systems. :contentReference[oaicite:13]{index=13}

---

---

⭐ **If you found this project useful, consider giving it a Star!**
