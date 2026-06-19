# Heart Disease Analysis Dashboard

## Overview
Interactive Power BI dashboard analyzing patient survival, mortality, diabetes impact, and age-group trends.

## Tools Used
- Power BI
- DAX
- Power Query

## KPIs
- Alive Percentage
- Average Age of Surviving Patients
- Total Alive
- Total Death

## Dashboard Preview

![Dashboard](Images/dashboard_overview.png)

## DAX Measures

### Alive Percentage
```DAX
Alive_Percentage =
1 - DIVIDE(
SUM(heart_Disease_clinical_records_[DEATH_EVENT]),
COUNT(heart_Disease_clinical_records_[count])
)
