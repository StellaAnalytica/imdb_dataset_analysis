# IMDb Movie Data Analysis & Statistical Testing

This repository contains an end-to-end **data analysis project** using Python and Jupyter Notebooks, which I created using my skills in data cleaning, exploratory data analysis, and statistical hypothesis testing. 

---

## Project Overview

The objective of this project was to analyse an extract of the publically available IMDb dataset to uncover trends in ratings and genres, while applying rigorous data preparation and statistical methods.

The dataset can be downloaded independently here: https://datasets.imdbws.com/, however this repo also includes a CSV with the specific iteration of the dataset used in this project.

Key goals included:

- Cleaning and preparing the raw data
- Applying filtering criteria to improve data reliability
- Performing exploratory data analysis (EDA) to identify patterns and trends
- Conducting hypothesis testing to answer a specific analytical question to inform hypothetical business decisions

The final analysis works with a cleaned dataset of **1,128 movies** that:

- Contain no missing values
- Were released in **2007 or later** (designed to align with the rise of streaming platforms)
- Have **at least 100 user reviews**, ensuring more statistically reliable IMDb scores

---

## Skills Demonstrated

This project demonstrates the following technical and analytical skills:

- **Data Cleaning & Wrangling**: handling missing data, duplicates, and filtering criteria
- **Exploratory Data Analysis (EDA)**: descriptive statistics and visual analysis
- **Statistical Analysis**: one-tailed two-sample *t-test* and hypothesis formulation
- **Python for Data Analysis**: effective use of core data science libraries
- **Analytical Communication**: clear documentation of assumptions and findings

---

## Notebook Structure

The notebook is organised into logical sections:

### 1. Initial Data Exploration
- Dataset inspection and feature understanding
- Early assessment of data quality issues

### 2. Data Cleaning
- Removal of missing values
- Detection and elimination of duplicate records

### 3. Data Wrangling & Filtering
- Exclusion of movies with fewer than 100 user reviews
- Removal of movies released before 2007
- Creation of a clean, analysis-ready dataset

### 4. Exploratory Data Analysis (EDA)
- Identification of top-rated movies
- Analysis of genre frequency and distribution
- Exploration of dominant genres within the dataset

### 5. Statistical Hypothesis Testing
- Formulation of null and alternative hypotheses
- One-tailed two-sample *t-test* comparing IMDb scores of **Romance** and **Horror** movies
- Interpretation of tests conducted at a **0.1% significance level**

---

## Key Insights

- **Drama, Thriller, Comedy, Action, and Adventure** are the most prevalent genres in the filtered dataset
- Genre-based rating distributions vary noticeably, motivating statistical comparison
- Hypothesis testing was used to formally assess whether Romance films receive higher average IMDb ratings than Horror films

---

## Tools & Technologies

- **Language**: Python 3
- **Environment**: Jupyter Notebook
- **Libraries**:
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scipy

---

## Notes for Reviewers

- The CSV dataset used in the analysis **is included in this repository** for full reproducibility
- The notebook can be run end-to-end without modification once dependencies are installed
- All methodological decisions and interpretations are documented within Markdown cells
- This project emphasises **clarity, reproducibility, and analytical reasoning** over model complexity

---

## Author

**Stella Butler**  
Data science portfolio project

---

## License

This repository is intended for personal portfolio purposes. 

