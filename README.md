# Healthcare Operations Analytics Project

[![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Excel](https://img.shields.io/badge/Analysis-Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel)
[![PivotTables](https://img.shields.io/badge/Analysis-PivotTables-217346)](#pivot-tables)
[![Dashboard](https://img.shields.io/badge/Deliverable-Interactive%20dashboard-0b7285)](#dashboard)
[![Coverage](https://img.shields.io/badge/Coverage-2022--2023-6f42c1)](#dataset)

An end-to-end healthcare data analytics case study using MySQL and Microsoft Excel to explore **500 patient visits** recorded between January 2022 and December 2023.

The project follows a practical workflow: inspect the `patient_visits` table, clean and validate the data in MySQL, move the prepared data into Excel, build PivotTables and KPIs, add slicers, design an interactive dashboard, and interpret the operational findings.

This repository is based on [“Beyond the Numbers: What 500 Patient Visits Reveal About Healthcare Operations”](https://medium.com/@infolinkmuoki/beyond-the-numbers-what-500-patient-visits-reveal-about-healthcare-operations-cd38e1a5a5d8), written by [Dennis Muoki](https://medium.com/@infolinkmuoki).

> **Accuracy note:** The source article publishes the project documentation, screenshots, SQL process, and selected results. It does not publish the original Excel workbook or the complete patient-level dataset. The included Excel file is a documentation companion containing only information explicitly published in the article.

## Table of contents

- [Project overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Data cleaning](#data-cleaning)
- [Analysis](#analysis)
- [Pivot Tables](#pivot-tables)
- [Dashboard](#dashboard)
- [Key insights](#key-insights)
- [Recommendations](#recommendations)
- [Tools used](#tools-used)
- [Repository contents](#repository-contents)
- [Conclusion](#conclusion)
- [Source documentation](#source-documentation)

## [![Project overview](https://img.shields.io/badge/01-Project%20overview-0b7285)](#project-overview)

Healthcare organisations collect operational information through patient visits, diagnoses, prescriptions, and insurance records. This project turns those records into an analytical report for examining service demand, recurring patterns, and operational planning questions.

The analysis looks at five areas:

- Patient visit patterns across months and years
- Diagnosis distribution
- Medication frequency
- Insurance-provider distribution
- Year-on-year patient-visit performance

![Project overview](Images/01-project-overview.png)

*Project overview screenshot from the source article.*

## [![Objectives](https://img.shields.io/badge/02-Objectives-0b7285)](#objectives)

The project was structured around these questions:

- How many visits were recorded, and how did activity change across months and years?
- Which diagnoses accounted for the largest share of recorded visits?
- Which medications appeared most frequently?
- Which insurance providers accounted for the highest number of visits?
- How did patient visits in 2023 compare with 2022?

The objective was to turn a raw patient-visits table into a structured report that could help hospital leadership understand operational patterns and support planning decisions.

## [![Dataset](https://img.shields.io/badge/03-Dataset-0b7285)](#dataset)

The analysis used a MySQL table named `patient_visits` with **500 records** covering **1 January 2022 to 29 December 2023**.

The documented fields were:

| Field | Purpose |
|---|---|
| `id` | Record identifier used for duplicate checks |
| `patient_id` | Patient identifier |
| `visit_date` | Date of the recorded visit |
| `diagnosis` | Diagnosis associated with the visit |
| `medication` | Medication recorded for the visit |
| `insurance_provider` | Insurance provider associated with the visit |
| `visit_reason` | Recorded explanation or reason for the visit |

![Dataset structure](Images/02-dataset-structure.png)

*Dataset structure screenshot from the source article.*

## [![Data cleaning](https://img.shields.io/badge/04-Data%20cleaning-0b7285)](#data-cleaning)

Data preparation was completed in MySQL before the data was moved into Excel.

### 1. Inspect the table

The table was previewed with:

```sql
SELECT *
FROM patient_visits;
```

This inspection identified missing values in `visit_reason`.

### 2. Standardise missing visit reasons

The article documents **47 NULL values** in `visit_reason`. These records were retained and standardised as `Not provided` with:

```sql
UPDATE patient_visits
SET visit_reason = "Not provided"
WHERE visit_reason IS NULL;
```

The table was previewed with `SELECT` before each `UPDATE` so the affected records could be understood before the change.

### 3. Check for duplicate records

Duplicate checks were performed on `id` and `patient_id`. The documented validation found no duplicate records, and the duplicate-ID query returned no rows:

```sql
SELECT id, COUNT(*) AS duplicate_counts
FROM patient_visits
GROUP BY id
HAVING COUNT(*) > 1;
```

### 4. Validate visit dates

The validated date range was:

- Earliest visit: **1 January 2022**
- Latest visit: **29 December 2023**

The cleaning stage retained all 500 records, standardised the 47 missing visit reasons, identified no duplicates, and validated the dates.

![MySQL data cleaning](Images/03-mysql-data-cleaning.png)

*MySQL data-cleaning screenshot from the source article.*

![Duplicate validation](Images/04-duplicate-validation.png)

*Duplicate-validation screenshot from the source article.*

## [![Analysis](https://img.shields.io/badge/05-Analysis-0b7285)](#analysis)

After validation, the prepared data was moved into Excel for summarisation, KPI calculation, and dashboard development.

The initial KPI summary showed:

- **Total Visits:** 500
- **Total Patients:** 500
- **Total Medications:** 5 medication categories

The analysis then examined diagnoses, medication frequency, insurance providers, monthly visits, and the comparison between 2022 and 2023.

The Excel report included slicers for:

- **Year:** filter 2022 and 2023
- **Diagnosis:** filter recorded diagnoses
- **Insurance Provider:** filter individual insurers

## [![Pivot Tables](https://img.shields.io/badge/06-Pivot%20Tables-0b7285)](#pivot-tables)

Eight PivotTables were created to support the analysis. They covered headline KPIs, monthly visits, diagnosis distribution, medication frequency, insurance-provider distribution, and the 2022-versus-2023 comparison.

PivotTables made it possible to summarise the records without manually calculating each result. Slicers connected the summaries to an interactive reporting experience.

![Excel PivotTables](Images/05-excel-pivottables.png)

*Excel PivotTables screenshot from the source article.*

## [![Dashboard](https://img.shields.io/badge/07-Dashboard-0b7285)](#dashboard)

The dashboard was organised into three navigation sections:

- **Overview**
- **Summary**
- **Analysis**

It included KPI cards for total visits, total patients, and total medications, plus visuals for:

- Patient visits by month
- Diagnosis distribution
- Medication frequency
- Insurance-provider frequency
- Patient visits in 2022 compared with 2023

Year, Diagnosis, and Insurance Provider slicers let users explore different combinations of the data. The documented design used a light background with green accents.

![Dashboard KPIs](Images/06-dashboard-kpis.png)

*Dashboard KPI screenshot from the source article.*

![Dashboard overview](Images/12-dashboard-overview.png)

*Interactive dashboard screenshot from the source article.*

## [![Key insights](https://img.shields.io/badge/08-Key%20insights-0b7285)](#key-insights)

### Diagnosis distribution

| Diagnosis | Visits | Approximate share |
|---|---:|---:|
| Flu | 176 | 35% |
| Hypertension | 114 | — |
| Diabetes | 101 | — |
| Infection | 60 | — |
| Allergy | 49 | — |
| **Total** | **500** | **100%** |

Flu was the leading recorded diagnosis. Hypertension and Diabetes together accounted for **215 visits**, or approximately **43%** of the dataset.

![Diagnosis distribution](Images/07-diagnosis-distribution.png)

*Diagnosis-distribution screenshot from the source article.*

### Medication frequency

The three leading recorded medications were:

| Medication | Records |
|---|---:|
| Ibuprofen | 145 |
| Metformin | 132 |
| Lisinopril | 109 |

The article frames these as recorded medication frequencies. They are not treatment-effectiveness or clinical-outcome measures.

![Medication frequency](Images/08-medication-frequency.png)

*Medication-frequency screenshot from the source article.*

![Medication summary](Images/09-medication-summary.png)

*Medication-summary screenshot from the source article.*

### Insurance coverage

| Insurance provider | Visits | Approximate share |
|---|---:|---:|
| Aetna | 151 | 30% |
| Blue Cross | 126 | 25% |
| Cigna | 95 | 19% |
| United Healthcare | 82 | 17% |
| Medicare | 46 | 9% |
| **Total** | **500** | **100%** |

Aetna and Blue Cross together represented **277 visits**, or approximately **55%** of the dataset. Including Cigna, the three leading providers accounted for **372 visits**, or approximately **74%**. Medicare had the smallest representation with **46 visits**, or approximately **9%**.

![Insurance distribution](Images/10-insurance-distribution.png)

*Insurance-distribution screenshot from the source article.*

### Visit trends

Monthly activity averaged approximately **42 visits per calendar month** across the combined two-year period. **May** recorded the highest monthly total at **48 visits**, while **January** recorded the lowest at **31 visits**.

Annual visits decreased from **255 in 2022** to **245 in 2023**, an approximate decline of **4%**. March and November each recorded a decrease of 10 visits, while February recorded an increase of 8 visits.

![Yearly visit comparison](Images/11-yearly-visit-comparison.png)

*Yearly visit comparison screenshot from the source article.*

## [![Recommendations](https://img.shields.io/badge/09-Recommendations-0b7285)](#recommendations)

The documented recommendations are:

1. **Plan staffing around consistent demand.** Maintain relatively consistent staffing levels and allow a small capacity buffer during busier periods such as May.
2. **Prepare for flu-related demand.** Consider planning for Ibuprofen availability and other flu-related resources when demand increases.
3. **Strengthen chronic-care support.** Plan medication availability and follow-up capacity for conditions associated with Metformin and Lisinopril.
4. **Prioritise coordination with major insurers.** Focus billing coordination and administrative processes on Aetna and Blue Cross while maintaining effective processes for other insurers.
5. **Improve patient-record completeness.** Make `visit_reason` mandatory where operationally appropriate to reduce future missing values.

## [![Tools used](https://img.shields.io/badge/10-Tools%20used-0b7285)](#tools-used)

- MySQL
- SQL `SELECT` and `UPDATE` statements
- Microsoft Excel
- Excel PivotTables
- Excel slicers
- KPI calculation
- Excel dashboard design
- Data visualisation
- GitHub portfolio documentation

## [![Repository contents](https://img.shields.io/badge/11-Repository%20contents-0b7285)](#repository-contents)

```text
.
├── Images/
│   ├── 01-project-overview.png
│   ├── 02-dataset-structure.png
│   ├── 03-mysql-data-cleaning.png
│   ├── 04-duplicate-validation.png
│   ├── 05-excel-pivottables.png
│   ├── 06-dashboard-kpis.png
│   ├── 07-diagnosis-distribution.png
│   ├── 08-medication-frequency.png
│   ├── 09-medication-summary.png
│   ├── 10-insurance-distribution.png
│   ├── 11-yearly-visit-comparison.png
│   └── 12-dashboard-overview.png
├── Healthcare_Operations_Analytics_Project.xlsx
├── ATTRIBUTION.md
└── README.md
```

The Excel companion contains documentation sheets for the published KPIs, diagnoses, medication frequencies, insurance distribution, annual and monthly findings, cleaning validation, and PivotTable plan. It does not recreate unpublished patient-level records.

## [![Conclusion](https://img.shields.io/badge/12-Conclusion-0b7285)](#conclusion)

This project shows how MySQL and Excel can work together in a practical healthcare analytics workflow. Database validation established a cleaner foundation, while PivotTables, slicers, KPIs, and dashboard visuals converted 500 patient visits into operational insights across diagnoses, medications, insurance, and time.

The central lesson is that dashboard work begins with the right operational questions and depends on disciplined data preparation before visualisation.

## [![Source documentation](https://img.shields.io/badge/Source-documentation-6f42c1)](#source-documentation)

- [Original Medium article](https://medium.com/@infolinkmuoki/beyond-the-numbers-what-500-patient-visits-reveal-about-healthcare-operations-cd38e1a5a5d8)
- [Dennis Muoki on Medium](https://medium.com/@infolinkmuoki)

The screenshots in `Images/` were downloaded from the image URLs embedded in the original article. See [`ATTRIBUTION.md`](ATTRIBUTION.md) for the exact asset mapping.
