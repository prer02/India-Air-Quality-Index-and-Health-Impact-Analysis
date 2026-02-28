
# India Air Quality Index (AQI) & Health Impact Analysis

India's air pollution crisis isn't just an environmental issue — it's a public health emergency.
This Power BI project analyzes **16 years of AQI data (2009–2025)** across Indian cities to uncover pollution patterns, identify the most at-risk cities, and quantify the health toll of poor air quality.

**An interactive data analysis exploring the relationship between air pollution,
vehicular emissions, and respiratory health outcomes across India.**

---

## 📋 Table of Contents

1. [Project Overview](#-project-overview)
2. [Problem Statement](#-problem-statement)
3. [Dataset Description](#-dataset-description)
4. [Key Findings](#-key-findings)
5. [Dashboard Walkthrough](#-dashboard-walkthrough)
6. [Technical Implementation](#-technical-implementation)
7. [Insights & Recommendations](#-insights--recommendations)
8. [How to Explore](#-how-to-explore)
9. [About](#-about)

---

## 🎯 Project Overview

| | |
|---|---|
| **Project Type** | Exploratory Data Analysis · Public Health Analytics |
| **Domain** | Environment & Public Health |
| **Time Period** | January 2009 – December 2025 |
| **Tool** | Power BI Desktop (DAX, Interactive Visuals) |
| **Pages** | 4 (City Risk Scorecard, State Tooltip, AQI Overview, Health Impact) |
| **Audience** | Data Analysts, Environmental Researchers, Recruiters |

### What This Project Does

India consistently ranks among the world's most polluted countries. But national averages hide a much more nuanced story — some cities are in crisis while others are improving, some months are far deadlier than others, and the health consequences vary drastically by state.

This project brings those patterns to light by answering three core questions:

1. **Which cities and regions face the worst air quality, and how has it changed over time?**
2. **Is there a measurable link between vehicular load and AQI levels?**
3. **What is the actual health toll — in cases and deaths — across Indian states?**

---

## 💼 Problem Statement

### The Challenge

India's air quality monitoring generates massive amounts of data across hundreds of cities, but raw AQI numbers alone don't tell policymakers or citizens what they need to know. There is a gap between **data availability** and **actionable insight**.

This project was designed to bridge that gap by building an interactive analytical tool that:

- **Tracks AQI trends** across cities and time periods (2009–2025)
- **Ranks cities by pollution risk** using average AQI scoring
- **Visualizes air quality distribution** (Good, Moderate, Satisfactory, Poor, Severe, Very Poor)
- **Connects pollution data to health outcomes** — respiratory cases, deaths, and case fatality rates (CFR) by state
- **Enables year-over-year comparison** so users can see whether things are getting better or worse

### Analysis Questions Addressed

**Air Quality Analysis:**
1. What is the overall average, maximum, and minimum AQI across the dataset?
2. How does AQI vary month-by-month — which months are the most dangerous?
3. Which cities have the highest average AQI and therefore the greatest risk?
4. What proportion of readings fall into each air quality category (Good → Very Poor)?
5. How does current year AQI compare to the previous year (YoY change)?
6. Is there a correlation between vehicle count and AQI levels?

**Health Impact Analysis:**
7. How many total respiratory cases and deaths are recorded, and what is the case fatality rate?
8. Which states bear the heaviest health burden in terms of total cases?
9. How does average AQI by state relate to health outcomes?
10. How have health metrics changed year-over-year (cases, deaths, CFR)?

---

## 📊 Dataset Description

### Data Scope

| Dimension | Detail |
|---|---|
| **Time Range** | January 2009 – December 2025 |
| **Geographic Coverage** | Multiple Indian states and cities |
| **AQI Records** | Daily/monthly readings across monitoring stations |
| **Health Records** | State-level respiratory cases, deaths, CFR |
| **Vehicle Data** | Cumulative vehicle count (~248M in 2024) |

### Key Fields

| Field | Description |
|---|---|
| `Date` | Date of AQI reading |
| `State` / `Area` (City) | Geographic identifiers |
| `AQI` | Air Quality Index value (0–500 scale) |
| `Vehicle Count` | Registered vehicles contributing to emissions |
| `Total Cases` | Respiratory illness cases by state |
| `Total Deaths` | Deaths attributed to respiratory illness |
| `Case Fatality Rate (CFR)` | Deaths ÷ Cases × 100 |

### AQI Scale Reference

| AQI Range | Category | Health Implication |
|---|---|---|
| 0–50 | Good | Minimal impact |
| 51–100 | Satisfactory | Minor discomfort for sensitive people |
| 101–200 | Moderate | Discomfort for people with lung/heart disease |
| 201–300 | Poor | Discomfort for most people on prolonged exposure |
| 301–400 | Very Poor | Respiratory illness on prolonged exposure |
| 401–500 | Severe | Serious health effects for entire population |

---

## 📈 Key Findings

### Air Quality Snapshot (2024)

| Metric | Value | vs Last Year |
|---|---|---|
| **Average AQI** | 105.69 | ▼ from 115.02 (improving) |
| **Max AQI Recorded** | 500 (Severe) | Same as LY |
| **Min AQI Recorded** | 7 (Good) | ▲ from 3 |
| **Vehicle Count** | 248 Million | Same as LY |

### Most Polluted Cities (Top 5 by Avg AQI)

| Rank | City | Avg AQI | Risk Level |
|---|---|---|---|
| 1 | Byrnihat | 218.70 | Severe Risk |
| 2 | Sri Ganganagar | 215.12 | Severe Risk |
| 3 | Delhi | 208.93 | Severe Risk |
| 4 | Greater Noida | 207.75 | Severe Risk |
| 5 | Gurugram | 188.51 | High Risk |

### Seasonal Pattern

The month-wise AQI trend reveals a clear **winter pollution spike**. November through February consistently records the highest average AQI values (130–167 range), driven by crop stubble burning, lower wind speeds, and temperature inversions. The monsoon months (July–September) show the cleanest air due to rain-driven particulate washout.



### Air Quality Distribution

| Category | Share |
|---|---|
| Satisfactory | 38.2% |
| Moderate | 19.72% |
| Good | 8.33% |
| Poor | 1.58% |
| Very Poor + Severe | < 1% combined |

> Nearly **60% of readings** fall in the Satisfactory or better range nationally — but the cities that are bad are *really* bad. The national average masks extreme regional disparities.

### Health Impact (2024)

| Metric | Value | vs Last Year |
|---|---|---|
| **Total Respiratory Cases** | 110,000 | ▲ from 68,100 (+61.5%) |
| **Total Deaths** | 750 | ▲ from 302 (+148%) |
| **Case Fatality Rate** | 0.68% | ▲ from 0.44% |

### States with Highest Caseload

| State | Cases | Notable |
|---|---|---|
| Kerala | 12,949 | Highest case count |
| Maharashtra | 11,137 | Second highest |
| Madhya Pradesh | 9,614 | Central India hotspot |
| Karnataka | 8,812 | — |
| Chhattisgarh | 8,135 | — |

### Critical Observation

States with the highest AQI (like Delhi at 208.93) don't always have the highest case counts — this suggests that **reporting infrastructure and healthcare access** vary significantly by state. High-AQI states with low reported cases may actually be *under-reporting*, not performing better.

---

## 🖥️ Dashboard Walkthrough

![City Risk Scoreboard](City_Risk_Scorecard.PNG)

### Page 1: AQI Overview & City Risk Scorecard

The primary analysis page featuring:
- **KPI Cards** — Average AQI, Max AQI, Min AQI, Vehicle Count with YoY comparison
- **Month-wise Average AQI** — Line chart revealing seasonal pollution cycles
- **City Risk Scores Table** — Cities ranked by average AQI with risk ratings
- **Air Quality Status Radar** — Spider chart showing performance across quality categories
- **Air Quality Distribution** — Donut chart breaking down readings by category (Good → Very Poor)
- **Filters** — Year selector (2022–2025), State dropdown, Date range slider

<!-- Add your screenshot here -->
<!-- ![Page 1 - AQI Overview](screenshots/page1-aqi-overview.png) -->
![Health Cost Impact](Health_Cost_Impact.PNG)
### Page 2: Health Impact Analysis

The health dimension of air pollution:
- **KPI Cards** — Total Cases (110K), Total Deaths (750), CFR (0.68%) with YoY trends
- **Cases by State** — Geographic map visualization
- **Top 5 States by Cases** — Horizontal bar chart (Cases/Deaths toggle)
- **Health Impact Table** — State-level breakdown with Average AQI, Rank, Total Cases, and CFR
- **Filters** — Same year/state/date controls for synchronized analysis

<!-- Add your screenshot here -->
<!-- ![Page 2 - Health Impact](screenshots/page2-health-impact.png) -->

### Supporting Pages

- **City Risk Scorecard** — Detailed city-level risk assessment view
- **State Month Tooltip** — Custom tooltip page showing monthly AQI breakdown on hover

---

## 🛠️ Technical Implementation

### Tools & Technologies

| Tool | Usage |
|---|---|
| **Power BI Desktop** | Dashboard development, data modeling, DAX calculations |
| **DAX** | Custom measures for YoY comparison, AQI categorization, risk scoring, CFR calculation |
| **Power Query** | Data cleaning, transformation, and date table generation |

### Key DAX Measures (Examples)

```dax
-- Year-over-Year AQI Comparison
LY Average AQI = 
CALCULATE(
    AVERAGE('AQI Data'[AQI]),
    SAMEPERIODLASTYEAR('Date'[Date])
)

-- AQI Category Classification
AQI Category = 
SWITCH(
    TRUE(),
    [AQI] <= 50, "Good",
    [AQI] <= 100, "Satisfactory",
    [AQI] <= 200, "Moderate",
    [AQI] <= 300, "Poor",
    [AQI] <= 400, "Very Poor",
    "Severe"
)

-- Case Fatality Rate
CFR = DIVIDE([Total Deaths], [Total Cases], 0) * 100
```

### Visual Types Used

Cards, Line Chart, Donut Chart, Radar/Spider Chart, Horizontal Bar Chart, Matrix Table, Map, Custom Tooltips, Slicers (Year buttons, Dropdowns, Date Range Slider)

---

## 💡 Insights & Recommendations

### What the Data Tells Us

1. **Winter is the danger zone.** November–February AQI averages are 30–60% higher than monsoon months. Public health advisories and pollution control measures should intensify during this window.

2. **The NCR region dominates risk rankings.** Delhi, Greater Noida, Gurugram, and NOIDA all appear in the top 10 — this cluster effect means pollution policies must be regional, not city-by-city.

3. **Health impact is accelerating.** A 61.5% jump in respiratory cases and 148% increase in deaths year-over-year (2024 vs 2023) signals a worsening trend that outpaces population growth.

4. **Reporting gaps likely exist.** The disconnect between high-AQI states and reported health cases suggests under-reporting in states with weaker healthcare infrastructure.

5. **Vehicle count alone doesn't explain AQI.** Despite stable vehicle numbers (248M), AQI fluctuates significantly — pointing to seasonal factors (stubble burning, weather) as major drivers beyond vehicular emissions.

### Potential Next Steps

- Integrate real-time AQI data via API for live monitoring
- Add pollutant-level breakdown (PM2.5, PM10, NO₂, SO₂, O₃)
- Include socioeconomic data (GDP per capita, healthcare spend) for deeper correlation analysis
- Build forecasting models using historical AQI trends
