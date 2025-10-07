# Customer Segmentation Using K-means Clustering

## Project Overview
This project implements customer segmentation analysis using K-means clustering algorithm on an online retail dataset. The analysis helps identify distinct customer groups based on their purchasing behavior.

## Dataset
The analysis uses the 'online_retail.csv' dataset which contains transactional data including:
- InvoiceNo
- Description
- Quantity
- UnitPrice
- CustomerID
- InvoiceDate

## Data Preprocessing Steps
1. Handled missing values
   - Removed records with missing CustomerID
   - Analyzed missing data percentages

2. Data Cleaning
   - Removed negative quantities (likely returns)
   - Removed zero or negative unit prices
   - Limited data to before December 2011

3. Feature Engineering
   - Created total sales column (Quantity * UnitPrice)
   - Generated customer-level metrics:
     - Total Sales
     - Order Count
     - Average Order Value

4. Data Normalization
   - Normalized features using ranking and standardization

## Clustering Analysis
1. Determined optimal number of clusters using:
   - Silhouette Score analysis (tested k=2 to 8)
   - Elbow Method using:
     - Distortion scores
     - Inertia scores

2. Implemented K-means clustering with:
   - 4 clusters (optimal number based on analysis)
   - 400 maximum iterations
   - 20 different initial centroids

## Visualization
Created multiple visualizations to understand cluster characteristics:
1. Unit price distribution
2. Cluster plots for:
   - Total Sales vs Order Count
   - Average Order Value vs Order Count
   - Average Order Value vs Total Sales

## Results
The analysis identified distinct customer segments based on purchasing behavior:
- High-value customers
- Regular customers
- Occasional buyers
- Low-value customers

## Dependencies
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Usage
1. Ensure all dependencies are installed
2. Load the online_retail.csv dataset
3. Run the Jupyter notebook to perform the analysis

## Future Improvements
- Include RFM (Recency, Frequency, Monetary) analysis
- Add more features for clustering
- Implement other clustering algorithms for comparison