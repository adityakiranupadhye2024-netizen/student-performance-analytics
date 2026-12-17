# Student Performance Analytics

An end-to-end data science project that builds an ETL pipeline, normalized SQLite database, exploratory data analysis, statistical hypothesis testing, and machine learning models with SHAP interpretability to predict students' final math grades (`G3`).

## Overview

This project analyzes the **`student-mat.csv`** dataset (395 student records, 33 features covering demographics, family background, lifestyle habits, and prior term grades `G1` and `G2`) to understand what drives academic performance and predict final grades (`G3`, scored 0–20).

## Repository Structure

```text
student-performance-analytics/
├── DS_mini_project.ipynb    # Full Colab/Jupyter notebook (ETL, SQLite, EDA, ML, SHAP)
├── student-mat.csv          # Raw dataset (semicolon-separated)
└── README.md                # Project documentation
