# Medical Laboratory Analytics Dashboard — Final Project

> **Final Project** for the 2-Month Data Analytics Internship at **NextGen Institute**  
> **Tools:** Microsoft Excel (`PACE` Framework, Dynamic Formulas, Charts) · Power BI Desktop (`DAX`, Custom Theme, Multi-Page Navigation)

---

## Project Overview

This project analyzes **3,000 medical laboratory orders** across **4 branches** in the Suez Canal region (**Ismailia**, **Port Said**, and **Suez**) over a 6-month period (**June 1 – November 30, 2026**). The goal is to convert raw operational and billing data into an interactive reporting solution that supports both **Executive** (financial & growth) and **Operational** (turnaround time, SLA, and patient experience) decision-making.

---

## Repository Structure

```text
medical-lab-analytics/
├── README.md                          # Project overview, KPIs, insights & DAX
├── data/
│   └── Lab_data_Updated.xlsx          # Full workbook: PACE, medical_lab (3,000 rows), for analysis, LOG
├── powerbi/
│   ├── Medical_Lab_Dashboard.pbix     # Power BI Desktop report (add your saved .pbix here)
│   └── medical_lab_theme.json         # Importable clinical teal/ice-blue Power BI theme
└── assets/
    ├── Lab_Dashboard_Prototype.html   # Interactive HTML preview of both dashboard pages
    ├── executive_dashboard.png        # (Optional) Screenshot of Page 1: Executive Overview
    └── operational_dashboard.png      # (Optional) Screenshot of Page 2: Operational Performance
```

---

## Dataset Summary (`medical_lab` sheet)

- **Volume:** 3,000 orders × 22 columns
- **Date Range:** June 1, 2026 – November 30, 2026
- **Branches:** Ismailia – El Sheikh Zayed, Ismailia – El Sultan Hussein, Port Said – El Gomhouria, Suez – El Arbaeen
- **Data Quality:** 0 missing values, 0 duplicate rows, 0 duplicate `Order_ID` values
- **Revenue Check:** `Base_Price_EGP × (1 − Discount_Pct / 100) + Home_Visit_Fee_EGP = Net_Revenue_EGP` (0.00 EGP discrepancy across all 3,000 rows)

---

## Key Performance Indicators (KPIs)

### Financial KPIs
| Metric | Value |
| :--- | ---: |
| Base Test Price Revenue | 850,590.00 EGP |
| Home Visit Fee Revenue | 23,700.00 EGP |
| **Gross Revenue (Incl. Fees)** | **874,290.00 EGP** |
| Total Discounts Given | 117,163.50 EGP |
| **Net Revenue** | **757,126.50 EGP** |
| Discount Rate (% of Base Price) | 13.8% |
| Average Order Value (Net) | 252.38 EGP |
| Avg Net Revenue per Unique Patient | 511.57 EGP |

### Operational KPIs
| Metric | Value |
| :--- | ---: |
| **Total Orders** | **3,000** |
| **Unique Patients** | **1,480** |
| Repeat Patients (>1 Order) | 898 (60.7%) |
| Home Sample Collection Orders | 474 (15.8%) |
| SLA On-Time Rate | **65.3%** (1,960 On-Time / 1,040 Delayed) |
| Avg Expected vs. Actual TAT | 7.29 hrs vs. 7.68 hrs (+0.39 hr variance) |
| Overall Patient Satisfaction | 4.11 / 5.00 |
| Avg Satisfaction — On-Time Orders | **4.76 / 5.00** |
| Avg Satisfaction — Delayed Orders | **2.87 / 5.00** |
| Clinical Result Mix | Normal 66.4% · Abnormal 29.4% · Critical 4.2% (126 orders) |

---

## Power BI Dashboard Architecture

- **Custom Theme:** `medical_lab_theme.json` using a clinical medical-laboratory palette (`#0B4F6C` Navy-Teal, `#1B9AAA` Aqua, `#F0F6F9` Ice-Blue canvas).
- **Synced Left-Hand Filter Panel:** Dropdown slicers for `Order_Date`, `Branch`, `Visit_Type`, `Payment_Type`, `Test_Category`, and `SLA_Status`, synced across both pages.
- **Page 1 — Executive Overview:** KPI cards (`Gross Revenue`, `Total Discount`, `Net Revenue`, `AOV (Net)`, `Repeat Patient Rate`), monthly Gross vs. Net revenue trend, Net Revenue by Branch, Net Revenue vs. Discount by Payment Type, Net Revenue by Test Category, and Age Group donut chart.
- **Page 2 — Operational Performance:** KPI cards (`Total Orders`, `Unique Patients`, `SLA On-Time %`, `Avg Actual TAT`, `Critical Results`, `Avg Satisfaction`), SLA % by Branch and by Test Category, Expected vs. Actual TAT by Category, Satisfaction by SLA Status, Visit Type donut, and Result Status donut.
- **Page Navigation:** Interconnected navigation button allowing seamless switching between both dashboards.

### Core DAX Measures (`_Measures` table)
```dax
Base Revenue = SUM(medical_lab[Base_Price_EGP])
Home Visit Fees = SUM(medical_lab[Home_Visit_Fee_EGP])
Gross Revenue = [Base Revenue] + [Home Visit Fees]
Total Discount = SUMX(medical_lab, medical_lab[Base_Price_EGP] * medical_lab[Discount_Pct] / 100)
Net Revenue = SUM(medical_lab[Net_Revenue_EGP])
Discount % of Base = DIVIDE([Total Discount], [Base Revenue], 0)

Total Orders = COUNTROWS(medical_lab)
Unique Patients = DISTINCTCOUNT(medical_lab[Patient_ID])
Repeat Patients = COUNTROWS(FILTER(VALUES(medical_lab[Patient_ID]), CALCULATE(COUNTROWS(medical_lab)) > 1))
Repeat Patient Rate = DIVIDE([Repeat Patients], [Unique Patients], 0)
AOV (Net) = DIVIDE([Net Revenue], [Total Orders], 0)

On-Time Orders = CALCULATE(COUNTROWS(medical_lab), medical_lab[SLA_Status] = "On-Time")
SLA On-Time % = DIVIDE([On-Time Orders], [Total Orders], 0)
Avg Expected TAT = AVERAGE(medical_lab[Expected_TAT_Hours])
Avg Actual TAT = AVERAGE(medical_lab[Actual_TAT_Hours])
TAT Variance (Hrs) = [Avg Actual TAT] - [Avg Expected TAT]
Avg Satisfaction = AVERAGE(medical_lab[Patient_Satisfaction])
Critical Results = CALCULATE(COUNTROWS(medical_lab), medical_lab[Result_Status] = "Critical")
Home Visit % = DIVIDE(CALCULATE(COUNTROWS(medical_lab), medical_lab[Visit_Type] = "Home Sample Collection"), [Total Orders], 0)
```

---

## Key Insights & Recommendations

1. **SLA Delays Drive a Major Satisfaction Drop:** Delayed orders average **2.87/5** compared to **4.76/5** for on-time orders (−1.89 pts). Reducing delays—especially in **Clinical Pathology** (50.9% on-time) and **Hematology** (58.0% on-time)—is the top priority to lift overall CSAT toward 4.7+.
2. **Discount Concentration:** Medical Syndicate (30% discount) accounts for **45,534 EGP** — **38.9%** of total discounts. Renegotiating volume tiers or introducing bundled preventive packages can protect margins.
3. **Branch Volume Leader:** Ismailia – El Sheikh Zayed handles **39.9%** of all orders (1,197), making it the key branch for peak-hour phlebotomy & analyzer capacity balancing.
4. **Home Sample Growth Opportunity:** Home visits currently represent **15.8%** of orders (474 visits, generating 23,700 EGP in fees) and offer room for targeted expansion.
5. **Critical Result Escalation:** **126 Critical results (4.2%)** require fast-track physician notification workflows.
