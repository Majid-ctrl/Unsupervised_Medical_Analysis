# Unsupervised_Medical_Analysis
Unsupervised learning analysis of 1980s German healthcare data. Demonstrates the limitations advantages and disadvantages of rigid K-means on continuous demographics and validates the necessity of Gaussian Mixture Models (EM).

## Overview
This repository contains an unsupervised machine learning analysis of the RWM5YR dataset, focusing on predicting and grouping demographic and economic drivers of healthcare utilization (doctor visits) in Germany between 1984 and 1988. 

The primary challenge of this project lies in the inherent noise and weak correlation of socio-economic health data. The analysis serves as a case study in applying dimensionality reduction and clustering techniques to datasets that lack clear, discrete boundaries.

## Methodologies Applied
* **Data Preprocessing:** Handled severe skewness and outlier presence using IQR imputation methods. 
* **Dimensionality Reduction:** * **Principal Component Analysis (PCA):** Extracted two primary components explaining socio-economic status and healthcare utilization needs.
  * **Factor Analysis (FA):** Evaluated hidden patterns, concluding that a common-factor structure is exceptionally weak within this population subset.
* **Clustering Models:**
  * **K-Means & Hierarchical Clustering:** Demonstrated that rigid clustering algorithms fail to accurately partition the continuous spectrum of this dataset (validated via weak silhouette scores and ambiguous WSS elbow plots).
  * **Gaussian Mixture Models (EM):** Applied probabilistic clustering, successfully identifying 6 statistically significant population subgroups using the BIC criterion.

## Key Findings
* Age and Employment Status are the most significant drivers of doctor visits.
* The dataset does not conform to discrete groupings. Standard algorithms like K-Means (k=3) oversimplify the data into "High Socio-Economic," "Low Socio-Economic," and "Older/High-Need" buckets, which is statistically suboptimal.
* Probabilistic models (EM) are strictly necessary when dealing with highly overlapping human behavioral data.

## Technologies Used
* R
* Machine Learning (PCA, FA, GMM/EM, K-Means)
* Statistical Analysis & Imputation

## Final Summary
Ultimately, this analysis serves as a practical demonstration of the limitations of hard-partitioning algorithms on socio-economic data. While baseline linear models and K-means clustering offered superficial, intuitive labels, they statistically failed to capture the nuances of human healthcare utilization. The successful application of a Gaussian Mixture Model (identifying 6 overlapping clusters) underscores the necessity of probabilistic approaches when dealing with continuous, real-world demographic spectrums. The core takeaway of this project is not just identifying *who* visits the doctor, but establishing the methodological rigor required to model ambiguous, highly overlapping human data without forcing artificial boundaries.
