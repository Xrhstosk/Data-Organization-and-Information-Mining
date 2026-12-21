This repository contains a complete Data Mining pipeline in Python aimed at analyzing and predicting sleep disorders (Insomnia, Sleep Apnea) based on daily lifestyle habits and biometric indicators (374 samples).

What is implemented in the code:

Data Preprocessing: Handling missing values, splitting blood pressure into systolic and diastolic values, feature scaling (StandardScaler), and balancing classes using the SMOTE technique.
Classification: Training and comparing five supervised learning algorithms (Decision Tree, kNN, Naive Bayes, Random Forest, AdaBoost), with AdaBoost achieving the highest prediction accuracy (>90%).
Clustering: Unsupervised grouping of participants into distinct health profiles using the k-Means algorithm (determining clusters via the Elbow method) and Hierarchical Clustering (Ward Dendrogram), as well as outlier detection using DBSCAN.
Association Rules: Discretizing numerical variables and applying the Apriori algorithm to extract hidden associations (e.g., the impact of BMI and occupation on sleep disorders), evaluated using Support, Confidence, and Lift metrics.

Technologies & Libraries: Python, pandas, numpy, scikit-learn, imbalanced-learn, scipy, mlxtend, matplotlib, seaborn.
