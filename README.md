# SmartCart Customer Segmentation System

An end-to-end data analysis and machine learning project that segments e-commerce customers based on their demographics, purchasing behaviour, website activity, and engagement indicators.

## Project Overview

SmartCart is an e-commerce platform with customer data containing **2,240 records and 22 attributes**. The goal of this project is to discover meaningful customer groups using unsupervised machine learning.

The analysis explores customer characteristics and purchasing patterns, then applies dimensionality reduction and clustering techniques to identify groups that can support more targeted marketing and customer-retention strategies.

## Objectives

- Explore customer demographics and purchasing behaviour.
- Clean and prepare the customer dataset for analysis.
- Create useful features from existing customer attributes.
- Visualize relationships and patterns in the data.
- Reduce dimensionality using Principal Component Analysis (PCA).
- Compare clustering approaches and characterize the resulting customer groups.

## Dataset

The notebook expects a CSV file named `smartcart_customers.csv`.

The original dataset contains **2,240 customer records and 22 attributes**, including:

| Category | Example attributes |
|---|---|
| Customer demographics | `Year_Birth`, `Education`, `Marital_Status`, `Income` |
| Household information | `Kidhome`, `Teenhome` |
| Spending behaviour | `MntWines`, `MntFruits`, `MntMeatProducts`, `MntFishProducts`, `MntSweetProducts`, `MntGoldProds` |
| Purchase frequency | `NumDealsPurchases`, `NumWebPurchases`, `NumCatalogPurchases`, `NumStorePurchases` |
| Engagement and feedback | `NumWebVisitsMonth`, `Recency`, `Complain`, `Response` |
| Customer information | `ID`, `Dt_Customer` |

**Note:** The dataset CSV is not included in this repository by default. Add the dataset to the project folder before running the notebook, subject to its usage and sharing permissions.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Kneed

## Project Workflow

### 1. Data Loading and Exploration
- Load the customer dataset using Pandas.
- Inspect sample records, dataset dimensions, and missing values.

### 2. Data Preprocessing and Feature Engineering
- Fill missing `Income` values using the median.
- Create `Age` from `Year_Birth`.
- Convert `Dt_Customer` to datetime and calculate `Customer_Tenure_Days`.
- Create `Total_Spending` from the six product spending columns.
- Create `Total_Children` from `Kidhome` and `Teenhome`.
- Group education levels and marital-status categories.
- Remove identifier, original date, household count, and individual spending columns that are replaced by engineered features.
- Filter records with `Age` of 90 or above and `Income` of 600,000 or above.

### 3. Exploratory Data Analysis
- Use pair plots to inspect selected feature relationships.
- Create a correlation heatmap to examine numeric relationships.

### 4. Encoding and Scaling
- Apply One-Hot Encoding to `Education` and `Living_With`.
- Standardize the features using `StandardScaler`.

### 5. Dimensionality Reduction
- Apply PCA and retain three principal components for 3D visualization and clustering.
- The first three components explain approximately **44.95%** of the variance in the scaled data.

### 6. Cluster Selection
- Use the Elbow Method with within-cluster sum of squares (WCSS).
- Use the Silhouette Score to examine clustering quality.
- The notebook's KneeLocator step identifies **4 clusters**.

### 7. Clustering
The notebook explores two clustering algorithms:
- **K-Means**
- **Agglomerative Clustering** with Ward linkage

Both are applied with four clusters. Agglomerative Clustering labels are used for the final cluster characterization in the notebook.

### 8. Cluster Characterization
- Compare the number of customers in each cluster.
- Examine income and total-spending patterns.
- Calculate average feature values for each cluster.

## Observations from the Notebook

The final Agglomerative Clustering summary shows four groups with different average income and spending patterns:

- Clusters 1 and 3 have higher average income and total spending than clusters 0 and 2.
- Clusters 1 and 3 also show higher average web, catalog, and store purchase counts.
- Clusters 0 and 2 have lower average total spending and more website visits per month.
- Cluster 3 has the highest average response value among the four groups in the displayed cluster summary.

These are descriptive observations from the notebook's cluster averages, not proof of customer behaviour outside this dataset.

## Repository Structure

```text
SmartCart-Customer-Segmentation/
│
├── SmartCart.ipynb
├── SmartCart Clustering System.pdf
├── smartcart_customers.csv
└── README.md
```

Update the filenames in this structure if your actual repository uses different names. The CSV must be placed where the notebook can find it, or the read path in the notebook must be updated.

## How to Run

1. Clone or download this repository.
2. Make sure Python and Jupyter Notebook are installed.
3. Place `smartcart_customers.csv` in the expected project directory.
4. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn kneed jupyter
```

5. Open Jupyter Notebook:

```bash
jupyter notebook
```

6. Open the SmartCart notebook and run the cells in order.

## Future Improvements

- Compare clustering quality using additional evaluation metrics.
- Profile and give business-oriented names to each customer segment.
- Investigate alternative clustering algorithms and parameter settings.
- Build a simple dashboard to explore customer segments interactively.
- Develop segment-specific marketing recommendations and evaluate their impact.

## Project Focus

**Domain:** Data Analytics and Machine Learning  
**Learning areas:** EDA, Data Preprocessing, Feature Engineering, Dimensionality Reduction, Unsupervised Learning, and Customer Segmentation.
