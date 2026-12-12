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

| Notebook | What it does |
|---|---|
| `01_cleaning.ipynb` | Loads the 11 tables, cleans them, joins them and saves `clean/postings_clean.parquet` |
| `02_analytics.ipynb` | A1, A2, A3 |
| `03_clustering.ipynb` | M2: KMeans vs Bisecting KMeans |
| `04_classification.ipynb` | M1: logistic regression vs random forest, against a baseline |
| `05_performance.ipynb` | Spark choices: CSV vs Parquet, shuffle partitions, caching |

Results are saved in `MyDrive/LinkedIn_DDAM/clean/` and `MyDrive/LinkedIn_DDAM/results/`.

## How to run

**In Google Colab (recommended)**
1. Download the dataset from Kaggle (link above).
2. In Google Drive, create the folder `MyDrive/LinkedIn_DDAM/` and put the Kaggle files there, keeping the layout shown above.
3. Open the notebooks in Colab and run them in order: `01` → `02` → `03` → `04` → `05`.
   Notebook `01` must run first, because it creates the clean data used by the others.
   Each notebook installs `pyspark==4.0.4` and mounts Google Drive in its first cells.

**On a local machine**
1. Install Python and Java, then `pip install pyspark==4.0.4 pandas matplotlib scikit-learn`.
2. In each notebook, remove the `drive.mount(...)` cell and set `DATA_DIR` to the folder that contains the Kaggle files.
3. Run the notebooks in the same order.

Random forest and KMeans results can change slightly from one machine to another.

## Technologies

Python · PySpark 4.0.4 · Spark MLlib · Spark DataFrames · pandas · Matplotlib · scikit-learn (ARI, NMI only) · Google Colab

## Results

- **A1:** only 29.1% of ads show a salary. About half of the ads do in California, Washington, New York and Colorado, against about 10% in Louisiana and West Virginia.
- **A2:** 12.3% of ads are labelled remote, mostly in E-Learning and Computer and Network Security. Remote ads advertise a higher median yearly salary ($120,000 vs $100,000), and the gap holds within every experience level with enough data.
- **A3:** small companies post many more contract jobs, while large companies post more entry-level and part-time jobs.
- **M1:** the best model is a random forest with title words and skills (F1 = 0.55), against 0 for a baseline that always predicts no salary and 0.45 for one that always predicts a salary. The state is the most important feature.
- **M2:** KMeans with 8 clusters (silhouette 0.30) groups ads into job functions, like nursing, sales or accounting, rather than industries (ARI 0.07 with industry groups).
- **Spark:** Parquet was about 13× faster to read than CSV, and 16 shuffle partitions were about 4× faster than the default 200.

## Report & Presentation

- Report: `DDAM.pdf`
- Slides: `LinkedIn_Job_Postings.pdf`
