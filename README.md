# Data Analyst Job Market Analysis

## Introduction

Explore the data analyst job market through five PostgreSQL queries covering high-paying roles, skills requested by employers, skill-related salaries, and skills that combine demand with reported pay.

**SQL project folder:** [sql_projects](./sql_projects)  
**Individual SQL files:** [01 Top-Paying Jobs](./sql_projects/01_top_paying_jobs.sql) · [02 Skills for Top-Paying Jobs](./sql_projects/02_top_paying_job_skills.sql) · [03 Most-Demanded Skills](./sql_projects/03_top_demanded_skills.sql) · [04 Top-Paying Skills](./sql_projects/04_top_paying_skills.sql) · [05 Optimal Skills](./sql_projects/05_optimal_skills.sql)

## Background

This project uses the job-postings dataset included in this repository. It connects job postings to company and skill tables to answer practical questions for people exploring data analyst roles and career development.

### Questions explored

1. What are the top-paying Data Analyst jobs?
2. Which skills are listed for those high-paying jobs?
3. Which skills are most in demand for work-from-home Data Analyst postings?
4. Which skills are associated with higher average salaries?
5. Which skills combine a meaningful level of demand with higher average salaries?

## Tools and data

- **SQL / PostgreSQL** — querying, joining, and aggregating the job market data.
- **Visual Studio Code** — editing the SQL scripts.
- **GitHub** — sharing the project and its source files.

Project data and setup resources:

- [CSV data folder](../csv_files-20261127T043046Z-1-001/csv_files/)
- [Database setup folder](../sql_load-20261127T043107Z-1-001/sql_load/)
- [Create database](../sql_load-20261127T043107Z-1-001/sql_load/1_create_database.sql)
- [Create tables and indexes](../sql_load-20261127T043107Z-1-001/sql_load/2_create_tables.sql)
- [Load instructions and table modifications](../sql_load-20261127T043107Z-1-001/sql_load/3_modify_tables.sql)

The scripts query four tables: `job_postings_fact` (job details and salary), `company_dim` (company names), `skills_dim` (skill names and categories), and `skills_job_dim` (the job-to-skill relationship).

## Getting started

1. Run `1_create_database.sql` while connected to a PostgreSQL database where you have permission to create a database.
2. Connect to the resulting `sql_course` database and run `2_create_tables.sql`.
3. Import the four CSV files. Load `company_dim` and `skills_dim` before `job_postings_fact`, then load `skills_job_dim` last to satisfy the foreign-key relationships.
4. Run the scripts in [sql_projects](./). Each analysis can be run independently after the tables are loaded.

For local imports, run `\copy` commands in `psql` or pgAdmin's PSQL Tool. Replace the example paths with the actual absolute paths to the CSV files:

```text
\copy company_dim FROM 'C:\path\to\repository\csv_files-20261127T043046Z-1-001\csv_files\company_dim.csv' WITH (FORMAT csv, HEADER true, ENCODING 'UTF8');
\copy skills_dim FROM 'C:\path\to\repository\csv_files-20261127T043046Z-1-001\csv_files\skills_dim.csv' WITH (FORMAT csv, HEADER true, ENCODING 'UTF8');
\copy job_postings_fact FROM 'C:\path\to\repository\csv_files-20261127T043046Z-1-001\csv_files\job_postings_fact.csv' WITH (FORMAT csv, HEADER true, ENCODING 'UTF8');
\copy skills_job_dim FROM 'C:\path\to\repository\csv_files-20261127T043046Z-1-001\csv_files\skills_job_dim.csv' WITH (FORMAT csv, HEADER true, ENCODING 'UTF8');
```

`\copy` reads files using the client account's permissions. The supplied `3_modify_tables.sql` also contains server-side `COPY` commands with machine-specific paths; update those paths and ensure the PostgreSQL server account can access the files if using that alternative.

## The analysis

### 1. Top-paying Data Analyst jobs

This query selects the ten highest annual salary postings for Data Analyst roles whose location is recorded as `Anywhere`. It includes company names and posting details.

**SQL file:** [01_top_paying_jobs.sql](./01_top_paying_jobs.sql)

```sql
SELECT
    job_id,
    job_title,
    job_location,
    job_schedule_type,
    salary_year_avg,
    job_posted_date,
    name AS company_name
FROM job_postings_fact
LEFT JOIN company_dim
    ON job_postings_fact.company_id = company_dim.company_id
WHERE
    job_title_short = 'Data Analyst'
    AND job_location = 'Anywhere'
    AND salary_year_avg IS NOT NULL
ORDER BY salary_year_avg DESC
LIMIT 10;
```

**Insight:** In the supplied result snapshot, the top ten annual salaries range from approximately **$184,000 to $650,000**. The highest-paying results include employers such as SmartAsset, Meta, and AT&T, and the job titles show that high-paying analytics opportunities can include specialized and leadership roles as well as conventional analyst titles.

### 2. Skills listed for top-paying jobs

The query first selects the same top-ten postings as Query 1, then joins those jobs to their skills. The results are ordered by the salary of the corresponding posting.

**SQL file:** [02_top_paying_job_skills.sql](./02_top_paying_job_skills.sql)

```sql
WITH top_paying_jobs AS (
    SELECT
        job_id,
        job_title,
        salary_year_avg,
        name AS company_name
    FROM job_postings_fact
    LEFT JOIN company_dim
        ON job_postings_fact.company_id = company_dim.company_id
    WHERE
        job_title_short = 'Data Analyst'
        AND job_location = 'Anywhere'
        AND salary_year_avg IS NOT NULL
    ORDER BY salary_year_avg DESC
    LIMIT 10
)
SELECT
    top_paying_jobs.*,
    skills
FROM top_paying_jobs
INNER JOIN skills_job_dim
    ON top_paying_jobs.job_id = skills_job_dim.job_id
INNER JOIN skills_dim
    ON skills_job_dim.skill_id = skills_dim.skill_id
ORDER BY salary_year_avg DESC;
```

**Insight:** In the supplied results, SQL appears in 8 of the selected postings, Python in 7, and Tableau in 6. These are counts across only the ten selected jobs—not a measure of demand across the whole market.

### 3. Most in-demand skills

This query counts skill-to-job associations among Data Analyst postings marked as work-from-home and returns the five most frequent skills.

**SQL file:** [03_top_demanded_skills.sql](./03_top_demanded_skills.sql)

```sql
SELECT
    skills,
    COUNT(skills_job_dim.job_id) AS demand_count
FROM job_postings_fact
INNER JOIN skills_job_dim
    ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim
    ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst'
    AND job_work_from_home = TRUE
GROUP BY skills
ORDER BY demand_count DESC
LIMIT 5;
```

| Skill | Demand count |
| --- | ---: |
| SQL | 7,291 |
| Excel | 4,611 |
| Python | 4,330 |
| Tableau | 3,745 |
| Power BI | 2,609 |

**Insight:** SQL and Excel lead the supplied result snapshot, with Python and visualization tools Tableau and Power BI also appearing prominently. This suggests a mix of querying, spreadsheet, programming, and reporting capabilities is frequently requested.

### 4. Skills associated with higher salaries

This query calculates the average reported annual salary for each skill, among work-from-home Data Analyst postings that have a non-null annual salary. It returns the 25 skills with the highest averages.

**SQL file:** [04_top_paying_skills.sql](./04_top_paying_skills.sql)

```sql
SELECT
    skills,
    ROUND(AVG(salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim
    ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim
    ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst'
    AND salary_year_avg IS NOT NULL
    AND job_work_from_home = TRUE
GROUP BY skills
ORDER BY avg_salary DESC
LIMIT 25;
```

The ten highest average salaries shown in the supplied result snapshot are:

| Skill | Average annual salary |
| --- | ---: |
| PySpark | $208,172 |
| Bitbucket | $189,155 |
| Couchbase | $160,515 |
| Watson | $160,515 |
| DataRobot | $155,486 |
| GitLab | $154,500 |
| Swift | $153,750 |
| Jupyter | $152,777 |
| Pandas | $151,821 |
| Elasticsearch | $145,000 |

**Insight:** Several high averages are associated with specialized data, machine-learning, and engineering tools. However, this query does not impose a minimum number of postings per skill, so a high average may be based on a small sample. These associations do not establish that a skill causes a higher salary.

### 5. Skills combining demand and salary

This query combines the number of job-skill associations and the average annual salary for work-from-home Data Analyst jobs with reported annual salaries. It keeps skills appearing in more than ten such associations, then sorts by average salary and demand. The file also includes a CTE version of this analysis before the equivalent concise query below.

**SQL file:** [05_optimal_skills.sql](./05_optimal_skills.sql)

The first version uses CTEs to calculate demand and average salary separately, then joins those results:

```sql
WITH skills_demand AS (
    SELECT
        skills_dim.skill_id,
        skills_dim.skills,
        COUNT(skills_job_dim.job_id) AS demand_count
    FROM job_postings_fact
    INNER JOIN skills_job_dim
        ON job_postings_fact.job_id = skills_job_dim.job_id
    INNER JOIN skills_dim
        ON skills_job_dim.skill_id = skills_dim.skill_id
    WHERE
        job_title_short = 'Data Analyst'
        AND salary_year_avg IS NOT NULL
        AND job_work_from_home = TRUE
    GROUP BY skills_dim.skill_id
),
average_salary AS (
    SELECT
        skills_job_dim.skill_id,
        ROUND(AVG(job_postings_fact.salary_year_avg), 0) AS avg_salary
    FROM job_postings_fact
    INNER JOIN skills_job_dim
        ON job_postings_fact.job_id = skills_job_dim.job_id
    INNER JOIN skills_dim
        ON skills_job_dim.skill_id = skills_dim.skill_id
    WHERE
        job_title_short = 'Data Analyst'
        AND salary_year_avg IS NOT NULL
        AND job_work_from_home = TRUE
    GROUP BY skills_job_dim.skill_id
)
SELECT
    skills_demand.skill_id,
    skills_demand.skills,
    demand_count,
    avg_salary
FROM skills_demand
INNER JOIN average_salary
    ON skills_demand.skill_id = average_salary.skill_id
WHERE demand_count > 10
ORDER BY avg_salary DESC, demand_count DESC
LIMIT 25;
```

The same file also contains a shorter equivalent query using `GROUP BY` and `HAVING`:

```sql
SELECT
    skills_dim.skill_id,
    skills_dim.skills,
    COUNT(skills_job_dim.job_id) AS demand_count,
    ROUND(AVG(job_postings_fact.salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim
    ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim
    ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst'
    AND salary_year_avg IS NOT NULL
    AND job_work_from_home = TRUE
GROUP BY skills_dim.skill_id
HAVING COUNT(skills_job_dim.job_id) > 10
ORDER BY avg_salary DESC, demand_count DESC
LIMIT 25;
```

The ten leading results shown in the supplied snapshot are:

| Skill | Demand count | Average annual salary |
| --- | ---: | ---: |
| Go | 27 | $115,320 |
| Confluence | 11 | $114,210 |
| Hadoop | 22 | $113,193 |
| Snowflake | 37 | $112,948 |
| Azure | 34 | $111,225 |
| BigQuery | 13 | $109,654 |
| AWS | 32 | $108,317 |
| Java | 17 | $106,906 |
| SSIS | 12 | $106,683 |
| Jira | 20 | $104,918 |

**Insight:** Cloud and data-platform skills such as Snowflake, Azure, BigQuery, and AWS appear in these higher-paying results while meeting the query's demand threshold. The query labels these skills “optimal,” but that is a practical shortlist—not proof that they are best for every candidate or that they guarantee higher pay.

## Key takeaways

1. **SQL is a strong foundation:** it is the most frequently associated skill in the supplied remote-job demand results and appears often in the top-paying job sample.
2. **Combine core analysis with specialization:** Python, Excel, BI tools, cloud platforms, and data-processing technologies complement SQL, but their relevance depends on the role.
3. **Check both demand and sample size:** the salary-only ranking can elevate skills with few associated postings. The combined query sets a minimum count, although a threshold of 10 is still a relatively small sample.
4. **Read the filters carefully:** Query 1 uses `job_location = 'Anywhere'`; Queries 3–5 use `job_work_from_home = TRUE`. These are distinct definitions of remote work.
5. **Treat salary as association, not causation:** postings list skills alongside salaries; these queries do not control for seniority, industry, geography, or other factors that affect pay.

The numeric tables above reflect the supplied result snapshot. Rerun the SQL against the included CSV data to reproduce or refresh the results, especially if the dataset is replaced or updated.

## What I learned

- Joining fact, dimension, and bridge tables to answer practical questions.
- Using CTEs to structure multi-step analysis.
- Applying `COUNT`, `AVG`, `ROUND`, `GROUP BY`, and `HAVING` to summarize job postings.
- Comparing how filters and minimum sample-size thresholds change the meaning of a result.

## Conclusion

This project turns job postings into a structured view of salary and skill patterns for Data Analyst roles. The findings point to a valuable foundation in SQL alongside programming and visualization, while specialized cloud and data tools appear in some of the higher-paying results. Because the analysis is based on posted associations and reported salaries, it is best used as a guide for further research—not as a guarantee of job availability or compensation.
