# BIA Assignment 9 – Unsupervised Learning: Customer Segmentation

**Course:** Introduction to AI – Diploma in Business Intelligence Analyst, Willis College

**Author:** Meryulis Zambrano

## Project Overview
This project uses **unsupervised machine learning** to group mall customers into segments with similar age, income and spending behaviour. Two clustering techniques (**K-Means** and **Hierarchical clustering**) are compared, and **PCA** is used to visualize the data in two dimensions. The goal is to help a marketing team design a different strategy for each customer segment.

## Dataset
- **Source:** [Mall Customer Segmentation Data – Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
- **Size:** 200 customers, 5 columns: `CustomerID`, `Gender`, `Age`, `Annual Income (k$)`, `Spending Score (1-100)`
- No missing values or duplicates

## Steps
1. **Preprocessing** – checked missing values, EDA, one-hot encoding for `Gender`, feature selection and standardization with `StandardScaler`.
2. **Dimensionality Reduction** – PCA with 2 components (about 78% of the variance explained).
3. **Clustering** – K-Means and Hierarchical clustering (Ward linkage). The optimal number of clusters was chosen with the Elbow method, the Silhouette score and a dendrogram.
4. **Evaluation** – Silhouette score and a comparison of both models.
5. **Deployment and Monitoring** – hypothetical scenario for using the model in a CRM system.

## Results
| Model | Clusters | Silhouette Score |
|---|---|---|
| K-Means | 6 | 0.427 |
| Hierarchical (Ward) | 6 | 0.420 |

- Both models found **6 customer segments** and agree on 95% of the customers.
- Segments include **Premium customers** (high income, high spending), **Careful high earners** (high income, low spending), **Young impulsive spenders**, **Budget customers**, and young and mature **average customers**.
- **K-Means** is the recommended model because it scores slightly higher and can assign new customers to a segment.

## How to Run the Notebook
1. Open `Assignment9_Mall_Customers_Meryulis.ipynb` in **Google Colab**.
2. Upload `Mall_Customers.csv` with the **Files** panel on the left side of Colab.
3. Click **Runtime → Run all**.

## Files
- `Assignment9_Mall_Customers_Meryulis.ipynb` – Google Colab notebook
- `Mall_Customers.csv` – dataset
- Report (PDF) – summary of the findings

## Tools
Python, Google Colab, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, SciPy
