# Spotify Track Data Mining Project

**Module:** CS4168 Data Mining  
**Academic year:** 2025/2026  
**Project type:** College group project

## Overview

This project explores a Spotify-style tracks dataset using exploratory data analysis, unsupervised learning and supervised machine learning. The notebook investigates audio characteristics and track popularity.

## Project workflow

1. **Exploratory data analysis (EDA)** — inspect dataset structure, missing values, genre distribution, popularity distribution, feature distributions and correlations.
2. **Clustering** — compare K-means clustering with different values of *k* and DBSCAN. Use feature scaling, silhouette scores and PCA visualisations to explore cluster structure.
3. **Classification** — create a binary popularity target (above or below the median) and compare Logistic Regression, Random Forest and Gradient Boosting.
4. **Regression** — predict the original popularity score and compare Linear Regression, Ridge, Random Forest and Gradient Boosting.
5. **Evaluation** — use metrics including accuracy, macro F1, ROC-AUC, RMSE, MAE and R² where applicable.

## Tools and libraries

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Run the notebook

Open `CS4168_Data_Mining_Project.ipynb` in Jupyter Notebook or Google Colab.

The notebook currently loads a file named `tracks2026.csv`:

```python
df = pd.read_csv("tracks2026.csv")
```

Place the dataset in the notebook's working directory before running the analysis. The CSV is not included in this repository at present.

## Notes

This was completed as a group project for the CS4168 Data Mining module. The notebook contains the analysis workflow and model comparison code; numerical results and conclusions should be read directly from the executed notebook output.
