# Task 3 – Exploratory Data Analysis on Iris Dataset

##  Objective
The goal of this task is to perform Exploratory Data Analysis (EDA) on the Iris dataset to understand data patterns, feature behavior, relationships, and identify important predictors before applying machine learning models.

## Dataset Used
- Iris Dataset (150 samples)

## Features:
- SepalLengthCm
- SepalWidthCm
- PetalLengthCm
- PetalWidthCm
- Species

## Tools & Libraries
- Python
- Pandas
- Matplotlib
- Seaborn
- VS Code (Jupyter Notebook)

## EDA Steps Performed
- Data Loading and Structure Check
- Statistical Summary
- Histograms for Numerical Features
- Count Plot for Species Distribution
- Boxplots for Outlier Detection
- Correlation Heatmap
- Feature Importance Identification

## Key Insights
- Dataset contains 150 samples with no missing values.
- Species classes are perfectly balanced.
- Petal features show higher variability than sepal features.
- Petal length and width clearly separate different species.
- Strong positive correlation exists between PetalLengthCm and PetalWidthCm.
- Sepal features have weaker correlation with species.
- Petal measurements are the most important predictors for classification.

## Final Outcome
EDA helped in understanding the dataset structure and revealed that petal-based features are dominant in distinguishing Iris flower species, making them crucial for predictive modeling.

## Repository Contents
Task3_EDA.ipynb – Full EDA notebook
iris.csv – Dataset used
Task Report.pdf