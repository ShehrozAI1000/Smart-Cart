# -> Smart Cart Customer Segmentation

This is my machine learning project where I grouped customers into different segments based on their income, spending, and family details.

## -> Dataset
I used the smartcart_customers.csv dataset which has 2,240 rows and 22 columns.

## --> What I Did in This Project

1. Data Cleaning
- Filled missing values in the Income column using the median.
- Removed outliers where Age was greater than 90 and Income was greater than 600,000.

2. Feature Engineering
- Created new columns like Age, Customer_Tenure_Days, Total_Spending, and Total_Children.
- Grouped Education into simple categories and made a Living_With column (Partner or Alone).
- Dropped extra columns like ID and Year_Birth.

3. Encoding and Scaling
- Used OneHotEncoder for text columns.
- Used StandardScaler to scale the numbers.

4. PCA and Clustering
- Used PCA to reduce the data to 3 components so I could plot it in 3D.
- Used the Elbow Method and Silhouette Score to find the best number of clusters, which was 4.
- Trained K-Means and Agglomerative Clustering models to divide the customers into 4 groups.

## ---> Results (4 Customer Groups)
- Cluster 0: Low income (around 39,680), low spending (around 222), living with a partner, more children.
- Cluster 1: High income (around 72,808), highest spending (around 1,236), living with a partner, fewer children.
- Cluster 2: Low income (around 36,960), lowest spending (around 165), living alone, more children.
- Cluster 3: High income (around 70,722), high spending (around 1,190), living alone, fewer children.

## --> Tools Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

## --> Files
- Smart_Cart.ipynb (Main code file)
- smartcart_customers.csv (Dataset)
