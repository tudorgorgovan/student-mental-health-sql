<div align="center">

<img src="./mentalhealth.jpg" alt="Student Mental Health Illustration" width="320" />

# Student Mental Health Analytics

*Analyzing how length of stay, social connectedness, and acculturative stress relate to depression scores among international students, using SQL.*

[![SQL: PostgreSQL](https://img.shields.io/badge/SQL-PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Environment: Jupyter](https://img.shields.io/badge/Environment-Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org)
[![Data: CSV](https://img.shields.io/badge/Data-CSV-4CAF50?style=flat-square)](./students.csv)
[![Platform: DataCamp](https://img.shields.io/badge/Platform-DataCamp-03EF62?style=flat-square&logo=datacamp&logoColor=white)](https://www.datacamp.com)

[Overview](#overview) • [Dataset](#dataset) • [Project Structure](#project-structure) • [SQL Analysis](#sql-analysis) • [Key Findings](#key-findings) • [Getting Started](#getting-started)

</div>

---

## Overview

Does studying abroad affect a student's mental health? This project analyzes survey data collected in 2018 from international and domestic students at a Japanese university, using SQL to explore whether **length of stay** is a contributing factor to depression risk.

> [!NOTE]
> This is a guided project completed on [DataCamp](https://www.datacamp.com), built to practice writing SQL aggregate queries against a real-world dataset. The original 2019 study found that international students face a higher risk of mental health difficulties than the general population, with social connectedness and acculturative stress as key predictors of depression.

---

## Dataset

The analysis uses [students.csv](./students.csv), containing 285 survey responses across 50 columns. The fields relevant to this analysis:

| Field Name | Description | Range / Meaning |
|---|---|---|
| `inter_dom` | Type of student | `Inter` (International) or `Dom` (Domestic) |
| `japanese_cate` | Japanese language proficiency | Categorical (`Low`, `Average`, `High`) |
| `english_cate` | English language proficiency | Categorical (`Low`, `Average`, `High`) |
| `academic` | Current academic level | `Under` (Undergraduate) or `Grad` (Graduate) |
| `age` | Student's current age | Integer |
| `stay` | Length of stay in the host country | Years (Integer) |
| `todep` | PHQ-9 depression score | 0–27 (higher = more severe depression) |
| `tosc` | SCS social connectedness score | 8–40 (higher = stronger connectedness) |
| `toas` | ASISS acculturative stress score | 36–180 (higher = higher stress) |

---

## Project Structure

| File | Description |
|---|---|
| [notebook.ipynb](./notebook.ipynb) | Jupyter notebook with the write-up and interactive SQL analysis (used for the DataCamp submission) |
| [explore_data.sql](./explore_data.sql) | Standalone query to preview the raw `students` table |
| [analyze_mental_health.sql](./analyze_mental_health.sql) | Standalone query for the primary stay-length analysis |
| [students.csv](./students.csv) | Source dataset |

---

## SQL Analysis

The primary query filters the dataset for international students, groups them by length of stay, and computes counts alongside average metric scores:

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
> The queries run against a PostgreSQL database loaded with the `students` table. Make sure your database connection is active before running the scripts or notebook cells.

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

**Insights:**

- **Acculturative stress peaks early-to-mid stay.** Students staying 4–5 years show the highest average acculturative stress (`87.71` and `91.00`), possibly reflecting the challenges of transitioning from student life to long-term residency or career adjustments.
- **Depression trend in larger cohorts.** For the majority of international students (stays of 1–3 years), the average depression score gradually rises from `7.48` in year one to `9.09` in year three.
- **Social connectedness correlation.** Lower social connectedness scores generally align with higher depression scores, supporting the original study's finding that belonging to a social group acts as a buffer against depression.

> [!TIP]
> Sample sizes for stays of 5+ years are very small (1–3 students per group), so those data points should be interpreted with caution.

---

## Getting Started

To explore the data and run the SQL analysis locally:

1. **Prerequisites**
   - VS Code with the [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) and SQL extensions, or any Jupyter Notebook environment.
   - A running PostgreSQL instance.

2. **Load the dataset**
   - Create a table named `students` in your database.
   - Import [students.csv](./students.csv) into the `students` table.

3. **Run the analysis**
   - Open [notebook.ipynb](./notebook.ipynb), or run [explore_data.sql](./explore_data.sql) and [analyze_mental_health.sql](./analyze_mental_health.sql) directly.
   - Point the SQL connection at your PostgreSQL instance and execute the cells/queries to view the results.
