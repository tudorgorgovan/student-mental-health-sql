<div align="center">

<img src="./mentalhealth.jpg" alt="Student Mental Health Illustration" width="320" />

# Student Mental Health Analytics

*Analyzing the impact of stay duration, social connectedness, and acculturative stress on international student depression scores using PostgreSQL.*

[![SQL: PostgreSQL](https://img.shields.io/badge/SQL-PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Environment: Jupyter](https://img.shields.io/badge/Environment-Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org)
[![Data Format: CSV](https://img.shields.io/badge/Data-CSV-4CAF50?style=flat-square)](./students.csv)



[Overview](#overview) • [Dataset Description](#dataset-description) • [SQL Analysis](#sql-analysis) • [Key Findings](#key-findings) • [Getting Started](#getting-started)

</div>

---

## Overview

Does studying abroad affect a student's mental health? This project analyzes a dataset containing survey responses collected in 2018 from international and domestic students at a Japanese international university. The original study, published in 2019, explored how academic stressors, language proficiency, social connectedness, and acculturative stress affect depression scores.

This project implements PostgreSQL queries in a Jupyter Notebook to examine whether the **length of stay** is a major contributing factor to the mental health status of international students.

> [!NOTE]
> The study concluded that international students have a higher risk of mental health difficulties than the general population, with social connectedness (belonging to a social group) and acculturative stress (stress from joining a new culture) being key predictors of depression.

---

## Dataset Description

The analysis uses the dataset [students.csv](file:///c:/Users/gorgo/Downloads/workspace/workspace/students.csv). Below are the key fields utilized for the study:

| Field Name | Description | Range / Meaning |
|---|---|---|
| `inter_dom` | Type of student | `'Inter'` (International) or `'Dom'` (Domestic) |
| `japanese_cate` | Japanese language proficiency | Categorical (`'Low'`, `'Average'`, `'High'`) |
| `english_cate` | English language proficiency | Categorical (`'Low'`, `'Average'`, `'High'`) |
| `academic` | Current academic level | `'Under'` (Undergraduate) or `'Grad'` (Graduate) |
| `age` | Student's current age | Integer |
| `stay` | Length of stay in the host country | Years (Integer) |
| `todep` | PHQ-9 depression score | 0 to 27 (Higher score indicates more severe depression) |
| `tosc` | SCS social connectedness score | 8 to 40 (Higher score indicates stronger connectedness) |
| `toas` | ASISS acculturative stress score | 36 to 180 (Higher score indicates higher stress) |

---

## SQL Analysis

The SQL queries are available in standalone scripts:
* **[explore_data.sql](file:///c:/Users/gorgo/Downloads/workspace/workspace/explore_data.sql)**: Basic query to view the student dataset.
* **[analyze_mental_health.sql](file:///c:/Users/gorgo/Downloads/workspace/workspace/analyze_mental_health.sql)**: The primary query analyzing international student metrics by stay length.

You can also run the analysis interactively in the Jupyter Notebook: **[notebook.ipynb](file:///c:/Users/gorgo/Downloads/workspace/workspace/notebook.ipynb)**.

The primary query filters the dataset for international students, groups them by their length of stay, and computes counts along with average metric scores:

```sql
SELECT 
    stay,
    COUNT(inter_dom) AS count_int,
    ROUND(AVG(todep), 2) AS average_phq,
    ROUND(AVG(tosc), 2) AS average_scs,
    ROUND(AVG(toas), 2) AS average_as
FROM students
WHERE inter_dom = 'Inter'
GROUP BY stay
ORDER BY stay DESC;
```

> [!IMPORTANT]
> The SQL code executes against a PostgreSQL database loaded with the `students` table. Ensure your database connection is active before running the scripts or notebook cells.

---

## Key Findings

Running the query yields the following results for international students:

| Stay (Years) | Student Count | Avg Depression Score (PHQ-9) | Avg Social Connectedness (SCS) | Avg Acculturative Stress (ASISS) |
| :---: | :---: | :---: | :---: | :---: |
| **10** | 1 | 13.00 | 32.00 | 50.00 |
| **8** | 1 | 10.00 | 44.00 | 65.00 |
| **7** | 1 | 4.00 | 48.00 | 45.00 |
| **6** | 3 | 6.00 | 38.00 | 58.67 |
| **5** | 1 | 0.00 | 34.00 | 91.00 |
| **4** | 14 | 8.57 | 33.93 | 87.71 |
| **3** | 46 | 9.09 | 37.13 | 78.00 |
| **2** | 39 | 8.28 | 37.08 | 77.67 |
| **1** | 95 | 7.48 | 38.11 | 72.80 |

### Insights

* **Acculturation Stress Peaks early-to-mid stay:** Students staying for 4 to 5 years show the highest average acculturative stress (`87.71` and `91.00`), possibly reflecting the challenges of transitioning from student life to long-term residency or career adjustments.
* **Depression Trend in Larger Cohorts:** For the majority of international students (stays of 1 to 3 years), the average depression score (`average_phq`) gradually increases from `7.48` in Year 1, to `8.28` in Year 2, and reaches `9.09` in Year 3.
* **Social Connectedness Correlation:** A lower social connectedness score (`tosc`) generally aligns with higher depression scores (`todep`), supporting the study's prediction that belonging to a social group acts as a buffer against depression.

> [!TIP]
> Keep in mind that sample sizes for stays of 5 years or longer are extremely small (1 to 3 students per stay group). Data from these groups should be interpreted with caution.

---

## Getting Started

To explore the data and run the SQL analysis locally:

1. **Prerequisites**:
   - Install VS Code with the **Jupyter** and **SQL** extensions, or install a Jupyter Notebook environment.
   - Set up a PostgreSQL database instance.

2. **Load Dataset**:
   - Create a table named `students` in your database.
   - Import the contents of [students.csv](file:///c:/Users/gorgo/Downloads/workspace/workspace/students.csv) into the `students` table.

3. **Run Notebook**:
   - Open [notebook.ipynb](file:///c:/Users/gorgo/Downloads/workspace/workspace/notebook.ipynb).
   - Configure the SQL cell integration to point to your PostgreSQL instance.
   - Execute the cells to run the query and view the results in real-time.
