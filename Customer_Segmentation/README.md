Customer Segmentation – OIBSIP Internship
Objective
Segment customers into groups using K-Means clustering to inform targeted marketing.

Dataset
ifood_df.csv (marketing analytics dataset provided in internship PDF)

Steps performed
Loaded data and removed irrelevant columns (Z_CostContact, Z_Revenue).
Performed basic cleaning and no-missing check.
Selected behavioral and demographic numeric features (Income, Age, MntTotal, NumWebPurchases, etc.).
Scaled features with StandardScaler.
Determined optimal k using Elbow and Silhouette methods.
Applied K-Means and visualized clusters using PCA.
Analyzed cluster profiles and business metrics (Response, AcceptedCmpOverall, Complain).
Saved segmented dataset: segmented_customers.csv.
Files
customer_segmentation.ipynb
raw_customers.csv
segmented_customers.csv
cluster_summary.csv
