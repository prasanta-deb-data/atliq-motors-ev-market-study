# 🚗 AtliQ Motors — India EV Market Analysis

> **Excel-based analysis of India's EV market for AtliQ Motors, covering sales, penetration, manufacturers, CAGR, revenue, forecasting and strategic recommendations.**

## 📌 Overview

Excel-based EV market analysis for AtliQ Motors covering FY2022--FY2024,
combining primary analysis (Q1--Q10) with secondary research (SR1--SR6).

## 🔑 Key Insights

- FY2024 EV sales reached **1,019,593 units**.
- 2-wheelers accounted for the majority of FY2024 EV sales with **932,692 units**.
- 4-wheeler EV sales reached **86,901 units** in FY2024.
- **Goa** recorded the highest combined FY2024 EV penetration at **13.75%**.
- **Tata Motors** led FY2024 4-wheeler EV sales with **48,181 units**.
- **OLA ELECTRIC** led FY2024 2-wheeler EV sales with **322,489 units**.
- **March** was the peak cumulative EV-sales month at **291,587 units**, while **June** was the lowest at **106,709 units**.
- Based on the assumed average prices in the workbook, estimated 4W revenue growth from FY2022 to FY2024 was **367.79%**.

## 📊 Dashboard Preview

![AtliQ Motors EV Dashboard](images/dashboard.png)

## 🎯 Objectives

-   Analyze EV sales by vehicle category, manufacturer, state, quarter
    and month.
-   Measure EV penetration and CAGR.
-   Compare states and manufacturers.
-   Estimate EV revenue using assumed average prices.
-   Build a CAGR-based 2030 EV sales scenario.
-   Translate findings into strategic recommendations.

## 📁 Workbook Structure

-   `State Data` --- state-level sales data.
-   `Maker Data` --- manufacturer-level EV sales data.
-   `Date Dimension` --- date/fiscal attributes.
-   `Q1_Top_Bottom_2W_Makers` through `Q10_Revenue_Growth` --- primary
    analysis.
-   `Secondary Research` --- SR1--SR6 findings.
-   `Validation Summary` --- QA checks for Q1--Q10.
-   `Executive Summary` --- management takeaways and recommendations.
-   `Dashboard` --- final visual dashboard.

## 📊 Key FY2024 Results

-   Total EV sales: **1,019,593**
-   2W EV sales: **932,692**
-   4W EV sales: **86,901**
-   Total EV sales FY2022--FY2024: **2,066,111**
-   Highest combined EV penetration: **Goa --- 13.75%**
-   Leading 4W maker by FY2024 volume: **Tata Motors --- 48,181**
-   Leading 2W maker by FY2024 volume: **OLA ELECTRIC --- 322,489**

## 🗺️ Top FY2024 Penetration States

1.  Goa --- 13.75%
2.  Kerala --- 11.59%
3.  Karnataka --- 10.18%
4.  Maharashtra --- 8.60%
5.  Delhi --- 7.71%
6.  Chandigarh --- 6.37%
7.  Odisha --- 6.33%
8.  Chhattisgarh --- 5.67%
9.  Tamil Nadu --- 5.49%
10. Puducherry --- 5.37%

## 🏭 4W Competitive Landscape

FY2024 top five: - Tata Motors --- 48,181 - Mahindra & Mahindra ---
23,346 - MG Motor --- 8,829 - BYD India --- 1,466 - Hyundai Motor ---
1,390

BYD India has the highest FY2022--FY2024 CAGR among these five at
**566.52%**, while Tata Motors leads absolute volume.

## 📅 Seasonality

Across the workbook's FY2022--FY2024 monthly aggregation: - Peak:
**March --- 291,587** - Low: **June --- 106,709**

## 💰 Revenue Scenario

Assumed average prices: - 2W EV: **₹85,000** - 4W EV: **₹15,00,000**

Estimated revenue growth: - 2W FY2022→FY2024: **269.28%** - 4W
FY2022→FY2024: **367.79%** - 2W FY2023→FY2024: **28.13%** - 4W
FY2023→FY2024: **83.08%**

These are estimates based on unit volume × assumed average price.

## 🔮 2030 Projection

The workbook projects each top-10 penetration state's FY2024 EV sales
using that state's FY2022--FY2024 CAGR for six additional years.

Formula: `Projected 2030 = FY2024 EV Sales × (1 + CAGR)^6`

This is a **mathematical scenario**, not a market forecast. High
historical CAGR can produce very large projected values.

## 🔎 Secondary Research

### SR1 --- Purchase Drivers

Environmental benefits and lower running/ownership costs are identified
as major 4W EV purchase drivers; charging, battery and affordability
concerns are also highlighted.

### SR2 --- Subsidies

Central and state incentives can accelerate adoption, with a stronger
affordability effect expected for 2-wheelers. Gujarat, Maharashtra and
Delhi are highlighted as strong incentive environments in the researched
period.

### SR3 --- Charging Infrastructure

Charging infrastructure is an adoption enabler, but absolute station
count does not fully explain penetration. Goa and Kerala illustrate this
limitation.

### SR4 --- Brand Ambassador

The workbook recommends **Amitabh Bachchan**, supported by credible
product communication and a digital/influencer layer.

### SR5 --- Manufacturing State

The workbook recommends **Tamil Nadu** based on its automotive/EV
ecosystem, incentives, supplier base, workforce and logistics
connectivity.

### SR6 --- Top 3 Recommendations

1.  Launch a competitive 4W EV focused on TCO, range, safety, warranty,
    technology and sustainability.
2.  Build the charging ecosystem through partnerships and
    home/dealership/highway/workplace charging.
3.  Manufacture in Tamil Nadu and initially prioritize
    high-EV-penetration markets.

## 🧮 Analytical Methods

### EV Penetration

`EV Penetration = EV Units Sold / Total Vehicle Units Sold`

### CAGR

For FY2022 to FY2024: `CAGR = (FY2024 / FY2022)^(1/2) - 1`

### Revenue

`Estimated Revenue = EV Units Sold × Assumed Average Price`

## 🔍 QA Note

The workbook's `Validation Summary` describes Q9 as using an "India-wide 2W/4W CAGR", while the visible Q9 formulas and methodology use **each state's own FY2022–FY2024 CAGR** to project that state's FY2024 EV sales. This README follows the visible Q9 formula/methodology.

## ⚠️ Data Quality / Limitations

-   Q3 finds no decline in overall EV penetration among states with
    available FY2022 data; Sikkim remains at 0%.
-   Missing FY2022 observations are excluded from decline/CAGR
    comparisons where required.
-   Revenue uses assumed average prices rather than actual transaction
    prices.
-   CAGR uses only the FY2022 and FY2024 endpoints.
-   2030 projections assume historical CAGR continues unchanged.
-   Secondary research findings are the conclusions recorded in the
    workbook.



## 📂 Project Files

| File / Folder | Description |
|---|---|
| [`excel/AtliQ_Motors_EV_Market_Study.xlsx`](excel/AtliQ_Motors_EV_Market_Study.xlsx) | Complete Excel analysis, Q1–Q10, secondary research and dashboard |
| [`presentation/AtliQ_Motors_EV_Market_Study_Presentation.pptx`](presentation/AtliQ_Motors_EV_Market_Study_Presentation.pptx) | Executive presentation of findings and recommendations |
| [`documentation/`](documentation/) | Supporting project documentation |
| [`data/`](data/) | Source/reference data |
| [`images/dashboard.png`](images/dashboard.png) | Dashboard preview |

## 👨‍💻 Portfolio / Interview Positioning

**Project title:**  
**AtliQ Motors — India EV Market Analysis | Excel Data Analytics Project**

**Business story:**  
**Business Problem → Data Analysis → Insights → Strategy**

### Interview Flow

1. Start with the dashboard.
2. Explain overall EV growth and 2W dominance.
3. Highlight the highest-penetration states.
4. Discuss the 4W competitive landscape.
5. Explain one method such as CAGR or EV penetration.
6. Present the secondary-research findings.
7. Finish with the three strategic recommendations.
8. Clearly explain the assumptions behind revenue estimates and 2030 projections.

## 🛠️ Skills Demonstrated

`Microsoft Excel` · `PivotTables` · `GETPIVOTDATA` · `CAGR` ·
`EV Penetration` · `Revenue Estimation` · `Dashboarding` ·
`Secondary Research` · `Business Recommendations`
