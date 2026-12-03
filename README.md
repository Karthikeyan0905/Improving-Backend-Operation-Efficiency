# Improving Backend Operation Efficiency Using Data Analytics

## Project Overview
This MBA analytics project evaluates key operational factors affecting backend efficiency across **90 employees** in four core departments: **Accounts, Billing, Logistics, and Order Processing**. Using **Microsoft Excel**, **IBM SPSS**, and **Power BI**, the study examines how KPI-based monitoring, employee experience, workload, and system downtime relate to processing time, error rates, and task completion rates.

**Data:** 90 questionnaire responses on a 5-point scale (1 = lowest, 5 = highest). Confidential company data was not available, so the study uses questionnaire-based sample data (see Limitations, Section 1.5 of the report).

---

## Tools & Methodology
* **Microsoft Excel:** Data cleaning, numeric coding of questionnaire responses, and **One-Sample T-Test** hypothesis testing.
* **IBM SPSS:** Frequency/percentage distribution analysis and **Bivariate Pearson Correlation** testing ($N = 90$).
* **Power BI:** Interactive dashboard comparing 6 operational measures as 3 paired visual analyses across departments and experience levels.

---

## Key Statistical Findings

### 1. IBM SPSS Correlation Analysis ($N = 90$)
All tested pairs showed strong, statistically significant positive correlations ($p < 0.001$):
* **Q25 (*My current workload is manageable*) & Q8 (*Able to complete backend tasks within the expected time*):** $r = 0.962$
* **Q14 (*Delays in backend operations are minimal*) & Q8:** $r = 0.932$
* **Q16 (*Errors in backend processes occur rarely in my department*) & Experience:** $r = 0.914$

How the questions map to the Excel and Power BI columns:

| Question | Column name in Excel / Power BI |
|---|---|
| Q25 | Workload |
| Q8 | Processing Time |
| Q14 | System Downtime |
| Q16 | Error Rate |

Correlation shows that scores move together. It does not prove that one causes the other.

### 2. Excel Hypothesis Testing (One-Sample T-Test)
* **Null Hypothesis ($H_0$):** There is no significant impact of KPI-based monitoring on backend operational completion rate ($\mu = 3.0$).
* **Alternative Hypothesis ($H_1$):** There is a significant impact of KPI-based monitoring on backend operational completion rate ($\mu \neq 3.0$).
* **Result (two-tailed, $\alpha = 0.05$):** $N = 90$, $df = 89$, mean = **3.66**, SD = 1.18, **t = 5.26**, critical t = 1.99, **p < 0.001**. Decision: **reject $H_0$**. The average completion score (3.66) is significantly above the neutral value of 3.
* **How to read it:** The test compares the average score with the neutral midpoint of the scale. The scores come from a 5-point scale and are treated as numbers.

### 3. Power BI Operational Insights
* **Overall averages:** processing time score **3.08**, error rate score **3.08**, completion rate score **3.66** across 90 employees.
* **Percentages on the dashboard:** the 73% completion figure is the average score 3.66 out of 5 shown as a percentage. It is a score index, not a measured completion rate from company systems.
* **Comparisons:** slicers filter by department (Accounts, Billing, Logistics, Order Processing) and experience level (1 to 5).

---

## Limitations
* Questionnaire-based sample data, not system data from SAP or company records.
* The data covers one organisation's backend teams during the internship period.
* Likert-scale scores are ordinal, so averages and correlations are indicative.
* Correlation does not show cause and effect.

---

## Repository Structure
```text
Improving-Backend-Operation-Efficiency/
├── README.md
├── 01_Data_and_Questionnaire/
│   ├── Project_Questionnaire.pdf
│   └── Questionnaire_Numeric_Value.xlsx
├── 02_Excel_Hypothesis_Testing/
│   └── T_Test_Analysis.xlsx
├── 03_SPSS_Statistical_Analysis/
│   ├── Correlation_Analysis/
│   │   ├── POSITIVE CORRELATION.sav
│   │   └── POSITIVE CORRELATION.spv
│   └── Percentage_Frequencies/
│       ├── Questionare value.sav
│       └── Questinore value.spv
├── 04_PowerBI_Dashboard/
│   ├── Employee_Data_PowerBI.xlsx
│   ├── Survey_Comparison_Dashboard.pbix
│   └── Dashboard_Preview.png
└── 05_Final_Report/
    └── MBA_Project_Report.pdf
```

---

## How to View the Results
1. **Dashboard preview:** open `04_PowerBI_Dashboard/Dashboard_Preview.png`, or open `Survey_Comparison_Dashboard.pbix` in Power BI Desktop.
2. **Statistical tables and report:** open `05_Final_Report/MBA_Project_Report.pdf` (SPSS correlation tables, percentage distributions, full findings). The raw `.sav` and `.spv` files are in `03_SPSS_Statistical_Analysis/`.
3. **Hypothesis test:** open `02_Excel_Hypothesis_Testing/T_Test_Analysis.xlsx` to see the formulas and results.
