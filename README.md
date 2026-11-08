# LinkedIn Job Postings . DDAM Project

**Course:** Distributed Data Analysis and Mining (Prof. Valentina Pansanella)  
**University:** Università di Pisa . M.Sc. Data Science & Business Informatics  
**Academic Year:** 2026/27  
**Author:** Ivane Maeva Nague  

## Overview

You work as a labour market analyst for a public employment agency.
The agency wants to understand how companies advertise jobs: where pay
and remote work are disclosed, and how job offers differ across companies.
The project is built with PySpark.

## Dataset

**Source:** [Kaggle — LinkedIn Job Postings (2023–2024)](https://www.kaggle.com/datasets/arshkon/linkedin-job-postings) by arshkon  
**Scope:** 123,849 job postings, 24,473 companies, listed 24 March – 20 April 2024 (US)  
**Tables (11):** postings, companies, company_industries, company_specialities,
employee_counts, benefits, job_industries, job_skills, salaries,
industries, skills  

**Used (7):** postings, companies, employee_counts, job_industries, industries, job_skills, skills.
The other 4 are not needed for the questions, and leaving them out removes no ads.

The data is not stored in this repo. Download it from Kaggle and put it in Google Drive,
keeping the Kaggle folder layout:

    MyDrive/LinkedIn_DDAM/
    ├── postings.csv
    ├── companies/   companies, company_industries, company_specialities, employee_counts
    ├── jobs/        benefits, job_industries, job_skills, salaries
    └── mappings/    industries, skills

## Questions

**Analytical**
- **A1:** Which industries and states are more likely to include salary information in their job ads?
- **A2:** Which companies and industries advertise remote work, and how does their pay compare with jobs that have no remote label?
- **A3:** Do large and small companies offer different kinds of jobs?

**Learning**
- **M1 (Supervised):** Can we predict whether a job ad includes salary information?
- **M2 (Unsupervised):** Can we group similar job ads using skill categories and job titles?

## Notebooks

Run them in Google Colab, in this order:

| Notebook | What it does |
|---|---|
| `01_cleaning.ipynb` | Loads the 11 tables, cleans them, joins them and saves `clean/postings_clean.parquet` |
| `02_analytics.ipynb` | A1, A2, A3 |
| `03_clustering.ipynb` | M2: KMeans vs Bisecting KMeans |
| `04_classification.ipynb` | M1: logistic regression vs random forest, against a baseline |
| `05_performance.ipynb` | Spark choices: CSV vs Parquet, shuffle partitions, caching |

Results are saved in `MyDrive/LinkedIn_DDAM/clean/` and `MyDrive/LinkedIn_DDAM/results/`.

## Technologies

Python · PySpark 4.0.4 · Spark MLlib · Spark SQL · pandas · Matplotlib · scikit-learn (ARI, NMI only) · Google Colab

## Results

*to be added*

## Report & Presentation

- Report: `DDAM.pdf`
- Slides: `LinkedIn_Job_Postings.pdf`
