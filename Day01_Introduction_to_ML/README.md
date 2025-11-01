# 🧠 Day 01 – Introduction to Machine Learning (Iris EDA)

## 🎯 Overview
This notebook explores the Iris dataset as part of a 30-Day ML Engineer plan.  
It covers data loading, exploratory data analysis, and core visualizations (histograms, pairplot).

## 🧩 What I Learned
- The ML workflow: Data → Preprocessing → Modeling → Evaluation  
- Loading structured datasets with **scikit-learn** and analyzing with **pandas**  
- Visualizing distributions and pairwise relationships to build intuition  

## 🧰 Libraries Used
- **numpy** – numerical ops  
- **pandas** – data handling  
- **matplotlib** – plotting  
- **seaborn** – advanced plots (pairplot, heatmap)  
- **scikit-learn** – datasets & feature scoring (ANOVA F)

## 🔍 Two Key Insights from EDA
1. Petal features (length, width) have the highest F-scores → they separate species far better than sepal features.
2. Setosa is clearly distinct with very small petal length/width; Versicolor & Virginica overlap more in petal size.

## 📊 Visuals
- `histograms.png` – distributions for each feature  
- `pairplot_by_species.png` – pairwise relationships by species  
- `correlation_heatmap.png` – correlations among features  

## 📁 Files
Day01_Introduction_to_ML/
├── Day01_Introduction_to_ML.ipynb  
├── histograms.png  
├── pairplot_by_species.png  
├── correlation_heatmap.png  
└── README.md  

## 🚀 Next Step
Proceed to **Day 02 – Data Cleaning & Feature Encoding**.
