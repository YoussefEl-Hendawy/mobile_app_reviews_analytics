#  Multilingual Mobile App Reviews — Data Analytics Project

An end-to-end data analytics project on a multilingual mobile app reviews dataset: data cleaning, exploratory data analysis (EDA), and a two-page interactive dashboard.



## 📌 Overview

This project analyzes **2,514 user reviews** of **50+ mobile applications** across **18 categories**, **40+ countries**, and **15 languages**. The workflow covers the full analytics lifecycle:

1. **Data Quality Audit & Preprocessing** — cleaning, type conversion, missing-value imputation
2. **Exploratory Data Analysis (EDA)** — univariate, categorical, and correlation analysis
3. **Interactive Dashboard** — a two-page dashboard for dynamic, self-service exploration *(already built — see [Dashboard](#-dashboard))*
4. **Analytics Report** — a polished PDF summarizing methodology and findings (`Mobile_App_Reviews_Analytics_Report.pdf`)

---

## 🗂️ Repository Structure

```
.
├── preprocessing.ipynb                          # Data cleaning & preprocessing pipeline
├── EDA.ipynb                                     # Exploratory data analysis
├── cleaned_data.csv                              # Cleaned, analysis-ready dataset (2,514 x 16)
├── Mobile_App_Reviews_Analytics_Report.pdf       # Full written report (methodology + findings)
├── Mobile Apps Data Analysis.pbix/               # Two-page interactive dashboard (see below)
└── README.md
```



---

## 📊 Dataset

| | |
|---|---|
| **Rows (cleaned)** | 2,514 |
| **Columns** | 16 |
| **Date range** | Aug 2023 – Jul 2025 |
| **Apps** | 50+ |
| **Categories** | 18 |
| **Countries** | 40+ |
| **Languages** | 15 |

**Key columns:** `app_name`, `app_category`, `review_text`, `review_language`, `rating`, `review_date`, `verified_purchase`, `device_type`, `num_helpful_votes`, `user_age`, `user_country`, `user_gender`, `is_beta`, `app_version`.

---

## 🧹 Data Preprocessing (`preprocessing.ipynb`)

The raw dataset required moderate cleaning before analysis. Steps included:

- **Type conversion** 
- **App version normalization** 
- **Missing value treatment**
- **Duplicates** 
- **Output** — cleaned dataset exported to `cleaned_data.csv`; a secondary section additionally prepares categorical encodings for potential future ML use

---

## 🔍 Exploratory Data Analysis (`EDA.ipynb`)

Analysis performed on the cleaned dataset, including:

- Univariate distributions (rating, helpful votes, user age, app version)
- Categorical breakdowns (app category, device type, gender, country, language)
- Rating drivers: app category, device type, country, verified purchase, beta status
- Time-based analysis (quarterly/monthly rating and volume trends)
- Correlation analysis across numeric fields

### Highlights

- **Overall average rating:** 
- **Best-rated category:** 
- **Most-reviewed apps:** 
- **Stable vs. beta releases:** 
- **Verified purchases** 
- **No meaningful linear correlation** 

Full methodology, charts, and discussion are in [`Mobile_App_Reviews_Analytics_Report.pdf`](./Mobile_App_Reviews_Analytics_Report.pdf).

---

## 📈 Dashboard

A **two-page interactive dashboard** has already been built on top of `cleaned_data.csv`, allowing filtering and time period. It serves as the primary tool for ongoing, self-service exploration of the review data, complementing the static report.


---

## 🛠️ Tech Stack

- **Python** — `pandas`, `numpy`, `matplotlib`, `re`
- **Jupyter Notebook** — preprocessing & EDA
- **Dashboard tool** — *( Power BI )*

---


## 📄 Report

The full analytics report — covering methodology, all charts, and key insights & recommendations — is available at [`Mobile_App_Reviews_Analytics_Report.pdf`](./Mobile_App_Reviews_Analytics_Report.pdf).

---
