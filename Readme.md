
# 🌍 AQI Index Analysis

_An advanced Business Intelligence project analyzing Air Quality Index (AQI) trends across Indian states and cities using Power BI. This dashboard enables environmental monitoring, pollutant analysis, and time-based AQI trend evaluation to support data-driven public health and policy decisions._

---

## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#data-cleaning--preparation">Data Cleaning & Preparation</a>
- <a href="#data-modeling">Data Modeling</a>
- <a href="#research-questions--key-findings">Research Questions & Key Findings</a>
- <a href="#dashboard">Dashboard</a>
- <a href="#dax-measures">DAX Measures</a>
- <a href="#conclusion">Conclusion</a>
- <a href="#author--contact">Author & Contact</a>

---
<h2><a class="anchor" id="overview"></a>Overview</h2>

Air pollution is a critical environmental and public health issue. This project builds a scalable BI solution to:

- Monitor AQI levels across states and cities
- Identify pollution hotspots
- Analyze dominant pollutants
- Track AQI trends over time
- Categorize pollution severity levels

The solution follows a structured BI workflow:
- Excel Data → Power Query (ETL) → Data Modeling (Star Schema) → DAX Measures → Interactive Dashboard

---
<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

Air pollution is a major public health and environmental concern. Government bodies and environmental agencies require:

- Continuous monitoring of AQI across states and cities
- Identification of high-risk pollution zones
- Understanding dominant pollutants
- Trend analysis for seasonal or monthly fluctuations
- Categorization of AQI severity levels for public alerts

This project addresses these requirements by building a centralized analytical dashboard using day-wise AQI data.

---
<h2><a class="anchor" id="dataset"></a>Dataset</h2>

- CSV files located in `/data/` folder (day_wise_aqi_data)

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- Power BI (Advanced DAX & Data Modeling)
- Power Query (ETL & Transformation)
- Microsoft Excel (Data Source)
- GitHub

---
<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```
aqi_analysis/
│
├── README.md
├── .gitignore
├── AQI_Index_Analysis_Documentation.pdf
│
├── dashboard/                  # Power BI dashboard file
│   └── aqi_dashboard.pbix
```

---
<h2><a class="anchor" id="data-cleaning--preparation"></a>Data Cleaning & Preparation</h2>

Data transformation steps included:

- Date formatting and extraction of Year & Month
- Standardization of state and city names
- Removal of null or inconsistent AQI records
- AQI categorization using environmental thresholds:
  - Good (50–100)
  - Moderate (101–150)
  - Poor (151–200)
  - Unhealthy (201–250)
  - Very Unhealthy (251–300)
  - Hazardous (>300)

These transformations ensured analytical consistency and reporting accuracy.

---
<h2><a class="anchor" id="data-modeling"></a>Data Modeling</h2>

A structured data model was implemented for performance and scalability.

**Fact Table**
- AQI Daily Measurements (AQI value, pollutant)

**Dimension Tables**
- Date Dimension (Year, Month hierarchy)
- Location Dimension (State, City)
- AQI Category Dimension

**Modeling Best Practices**
- One-to-many relationships
- Controlled filter direction
- Separate Date table for time-intelligence
- Optimized model to improve report responsiveness

---
<h2><a class="anchor" id="research-questions--key-findings"></a>Research Questions & Key Findings</h2>

**1. Geographic Hotspots**
- Certain states consistently show higher AQI values.
- Major metropolitan areas demonstrate elevated pollution levels.

**2. Pollutant Trends**
- PM2.5 appears as the most frequent dominant pollutant.
- Combined pollutants indicate complex air quality challenges.

**3. Severity Distribution**
- Significant portion of readings fall under Unhealthy and Very Unhealthy categories.
- Hazardous cases are limited but critical.

**4. Time-Based Patterns**
- AQI fluctuations suggest seasonal impact.
- Certain months show recurring spikes in pollution levels.

---
<h2><a class="anchor" id="dashboard"></a>Dashboard</h2>

- Power BI Dashboard shows:
🔑 KPI Section
- Current AQI (City-level)
- Maximum AQI Recorded
- Primary Pollutant
- AQI Category Indicator

🗺 Geographic Analysis
- AQI by State (Map visualization)
- Bubble intensity reflects AQI severity

🏙 City-Level Comparison
- Top Cities by AQI
- High-risk urban identification

📈 AQI Trend Over Time
- Monthly AQI trend visualization
- Detects seasonal pollution spikes

🧪 Pollutant Occurrence Analysis
- Frequency ranking of dominant pollutants
- Identifies most impactful pollutants (e.g., PM2.5)

🎛 Interactive Filters
- Year
- State
- City

![AQI Index Dashboard](Images/dashboard.png)


---
<h2><a class="anchor" id="dax-measures"></a>DAX Measures</h2>

1. Calculates the average AQI for the selected filter context (Year/State/City).
```bash
Average AQI = AVERAGE(AQI_Fact[AQI Value])
```

2. Measures frequency of pollutants contributing to AQI
```bash
Pollutant Frequency = COUNT(AQI_Fact[Dominant Pollutant])
```

3. Returns the highest recorded AQI value within the selected context.
```bash
Max AQI = Max(AQI_Fact[AQI])
```

4. Classifies AQI values into severity levels dynamically.
```bash
AQI Category =
SWITCH(
TRUE(),
[Average AQI] <= 100, "Good",
[Average AQI] <= 150, "Moderate",
[Average AQI] <= 200, "Poor",
[Average AQI] <= 250, "Unhealthy",
[Average AQI] <= 300, "Very Unhealthy",
"Hazardous"
)
```

5. Enables year-to-date AQI trend analysis.
```bash
YTD Average AQI =
TOTALYTD(
AVERAGE(AQI_Fact[AQI Value]),
'Date'[Date]
)
```

---
<h2><a class="anchor" id="conclusion"></a>Conclusion</h2>

The AQI Index Analysis project demonstrates BI competencies including structured data modeling, environmental KPI design, time-intelligence analysis, and geographic visualization. The dashboard transforms raw AQI records into actionable environmental insights, supporting informed decision-making at administrative and policy levels.

---
<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Shruti Bade**    
📧 Email: shrutibade12@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/shruti-bade)  
